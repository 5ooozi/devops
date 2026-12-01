# 방명록 앱 배포 파이프라인 완주 기록

컴퓨터정보공학과 202544029 유효지 · DevOps (감형렬 교수님)

6주차부터 만든 방명록(guestbook) 앱을 처음부터 다시 쌓으면서, `docker run`으로 직접 띄우던 앱을 **PR을 머지하면 Argo CD가 자동 배포하는 상태**까지 만든 기록입니다.

- 발표자료: [유효지_Devops_project (PDF)](presentation.pdf)
- 저장소: https://github.com/5ooozi/devops

## 만든 순서

```text
앱 → Dockerfile → Docker Compose(Redis, nginx) → Kubernetes → GitHub Actions(GHCR) → Argo CD(GitOps)
```

각 단계는 앞 단계 위에 쌓았고, 중간에 막힌 부분은 그 단계 안에 같이 적었습니다.

## 1. Dockerfile

방명록 앱을 이미지로 만들었습니다.

- 같은 설정이 코드, `ENV`, `docker run -e`에 모두 있으면 `docker run -e`가 가장 우선합니다.
- `requirements.txt`(패키지 목록)를 코드보다 먼저 복사하면, 코드만 고쳐도 `pip install`은 캐시로 건너뛰고 코드를 복사하는 단계부터 다시 빌드합니다.

## 2. Docker Compose

- 방명록을 메모리에 저장하면 컨테이너가 재시작될 때 글이 사라져서, Redis를 따로 띄우고 볼륨으로 데이터를 유지했습니다.
- web을 3개로 scale 하자 모두 같은 포트를 쓰려고 해서 실패했습니다. nginx를 앞에 두고 포트를 하나(`8082:80`)만 열어 요청을 web들에게 나눠 주게 했고, web은 도커 네트워크 안에서만 열었습니다.
- 새로고침할 때마다 요청을 받는 Pod가 바뀌어도 글은 Redis 하나에 저장되어 있습니다.

## 3. Kubernetes

실습용으로 새로 만든 `redo` 클러스터에 배포했습니다.

- Deployment로 띄우고, 이미지를 v1에서 v2로 바꿔 롤링 업데이트로 교체했습니다.
- probe를 확인했습니다. liveness는 경로가 틀리면 404로 컨테이너를 계속 재시작하고, readiness는 Redis가 없으면 503을 반환해 재시작 없이 트래픽만 막습니다.

### 막힌 점 ①: v2로 바꿨는데 화면이 그대로

- 증상: v1 → v2 롤링 업데이트 후에도 화면이 v1 그대로였습니다.
- 확인: `kubectl get pods`에서 새 Pod가 `ImagePullBackOff`였고, `describe pod`의 Events에 401 인증 에러가 있었습니다. 노드 이름도 `minikube`로, 새로 만든 `redo` 클러스터가 아니라 기존 수업 때 쓰던 클러스터였습니다.
- 해결: context를 `redo`로 되돌리고 패키지를 Public으로 바꿨습니다.
- 배운 점: 명령을 치기 전에 `current-context`로 현재 클러스터를 확인하고, 패키지와 레포의 공개 여부와 권한을 확인합니다.

## 4. GitHub Actions

- 검사, 테스트, 빌드를 자동화했습니다. PR에서는 빌드와 테스트까지만 하고, main에 머지되면 이미지를 GHCR에 push합니다.
- 일부러 문법 오류를 넣어 빨간 X를 만든 뒤, 고쳐서 초록 체크가 되고 나서 머지했습니다.
- main 머지 후 push 단계에서 `permission_denied: write_package` 오류가 났습니다. 로컬에서 `docker push`로 먼저 만든 패키지라 Actions의 권한이 없던 것이 원인이었고, 패키지 설정(Manage Actions access)에 이 레포를 Write 권한으로 추가해서 해결했습니다. PR 실행에서는 push를 하지 않아서 머지 후에야 드러난 오류였습니다.
- main에는 브랜치 보호가 있어서, 변경은 항상 브랜치 → PR → squash 머지 → `git pull --ff-only` 순서로 반영했습니다.

## 5. GitOps (Argo CD)

Argo CD Application `guestbook-redo`가 이 저장소의 `project/guestbook/k8s`를 보고, 자동 동기화(prune, selfHeal)합니다. (`argocd-application.yaml`)

실습한 것:

1. **Git으로 replicas 변경**: replicas를 3으로 바꿔 머지하자 Pod가 2개에서 3개로 늘었습니다. (Argo CD는 Git을 약 3분마다 확인하고, Refresh로 바로 가져올 수 있습니다.)
2. **selfHeal**: `kubectl scale`로 손으로 5개로 올리면 Argo CD가 Git 기준인 3개로 되돌렸습니다.
3. **롤백**: replicas를 3으로 바꾼 커밋을 `git revert`로 되돌려 2개로 복구했습니다. 커밋을 지우는 게 아니라 취소하는 새 커밋을 쌓기 때문에 기록이 남습니다.
4. **prune**: Git에서 파일을 지우면 클러스터의 리소스도 함께 삭제됩니다.
5. **이미지 태그 배포**: Git의 `deployment.yaml`에서 이미지 태그를 바꾸면 롤링 업데이트로 배포됩니다. (`ghcr.io/5ooozi/guestbook-redo:ab320b0`)

### 막힌 점 ②: replicas를 바꿨는데 Argo CD에 변화가 없고 Pod가 계속 재시작

- 증상: replicas를 바꿨는데 Argo CD 화면에 변화가 없었고, `kubectl get pods`를 보니 일부 Pod의 RESTARTS가 계속 늘어났습니다.
- 확인: `describe pod`의 Events에 `Liveness probe failed ... statuscode: 404`가 나왔습니다. 404는 앱은 살아 있는데 그 경로가 없다는 뜻이라 `deployment.yaml`의 probe 경로를 확인했습니다.
- 원인: probe 경로가 `/healthz`가 아니라 `/healtyz`로 오타가 나 있었습니다.
- 해결: Git에서 경로를 `/healthz`로 고치고 PR로 머지하자, Argo CD가 `kubectl` 없이 자동으로 다시 배포했습니다.
- 배운 점: 직접 고치지 않고 Git만 고치면 되고, 재시작이 반복되면 `describe`의 Events부터 확인합니다.

## 정리

### Dockerfile

앱을 실행에 필요한 것까지 묶어 **이미지**로 만드는 설계도입니다. 실습에서는 같은 설정을 코드, `ENV`, `docker run -e`에 넣어 보며 어느 값이 적용되는지 확인했고, 패키지 목록(`requirements.txt`)을 코드보다 먼저 복사하면 빌드가 캐시를 쓰는 것을 빌드 로그(`CACHED`)로 확인했습니다.

### Docker Compose

여러 컨테이너(web, Redis, nginx)를 하나의 파일로 정의해 **한 번에 띄우고 서로 연결**하는 도구입니다. 실습에서는 저장소를 메모리에서 Redis로 분리하고 볼륨으로 데이터를 유지했고, web을 여러 개로 scale 하면 포트가 겹쳐 실패하는 것을 겪은 뒤 nginx를 앞에 두는 구조로 바꿨습니다.

### Kubernetes

컨테이너를 **여러 개 띄우고 상태를 관리**해 주는 오케스트레이션 도구입니다. 실습에서는 Deployment로 배포하고, 이미지를 바꿔 롤링 업데이트로 교체했으며, liveness·readiness probe가 어떻게 다르게 동작하는지(재시작 vs 트래픽 차단) 확인했습니다. 또 실습 중 context를 잘못 골라 엉뚱한 클러스터에 명령을 보낸 일을 겪어 `current-context` 확인 습관이 생겼습니다.

### GitHub Actions

코드가 올라오면 검사, 테스트, 빌드를 **자동으로 실행**하는 CI입니다. 실습에서는 일부러 문법 오류를 넣어 빨간 X를 만들고 고쳐서 초록 체크를 확인했고, 이미지를 GHCR에 push하는 단계에서 패키지 쓰기 권한 문제를 직접 해결했습니다. main 브랜치 보호 때문에 브랜치 → PR → 머지 흐름으로 작업했습니다.

### Argo CD (GitOps)

Git에 적어 둔 상태를 기준으로 클러스터를 **자동으로 맞춰 주는** 배포 도구입니다. 실습에서는 replicas 변경이 Git만으로 반영되는 것, 손으로 바꾼 값을 selfHeal이 되돌리는 것, `git revert`로 롤백하는 것, 파일 삭제가 prune으로 이어지는 것, 이미지 태그를 Git에서 바꿔 배포하는 것을 차례로 해 봤습니다. probe 경로 오타 같은 실수도 `kubectl`이 아니라 Git 수정(PR)으로 고쳤습니다.

결국 push 이후의 과정(빌드, 이미지, 배포)은 파이프라인이 처리하고, 사람이 하는 일은 코드 작성과 머지뿐입니다.

## 느낀 점

이 파이프라인 순서대로 처음부터 따라가며 다시 실습해 보니, 수업 시간에 따라가기 급급했을 때보다 이 도구가, 이 명령어가 왜 필요한지 이해하고 쓰고 있다는 게 체감되어 신기하고 뿌듯했습니다!

## 폴더 구성

```text
project/
├── README.md                  # 이 문서
├── presentation.pdf           # 발표자료
├── argocd-application.yaml    # Argo CD Application 정의
└── guestbook/                 # 앱 코드와 k8s 매니페스트
```
