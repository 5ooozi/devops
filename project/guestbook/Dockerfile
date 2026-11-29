# 기반 이미지: 파이썬 3.12 가벼운(slim) 버전
FROM python:3.12-slim

# 작업 디렉터리를 /app으로 설정 (없으면 생성함 이후 명령은 여기 기준 = cd와 비슷)
WORKDIR /app

# 라이브러리 목록만 먼저 복사 (내 컴퓨터 → 이미지의 /app)
# 코드보다 덜 바뀌니까 먼저 복사해야 아래 pip install 캐시를 재사용함
COPY requirements.txt .
# requirements.txt에 적힌 라이브러리(Flask, redis) 설치, 다운로드 캐시는 안 남김
# RUN = 이미지를 만들 때 한 번 실행
RUN pip install --no-cache-dir -r requirements.txt

# 나머지 코드 전체를 /app으로 복사
# 코드가 바뀌면 이 줄부터 다시 빌드됨
COPY . .

# 일반 사용자 appuser 생성 (-m: 홈 디렉터리도 생성)
RUN useradd -m appuser
# 이후 실행은 root가 아닌 appuser 권한으로
USER appuser

# 환경 변수 기본값을 이미지에 굽기 (docker run -e로 덮어쓰기 가능, 코드 < ENV < -e)
ENV APP_TITLE="Hyozi의 Devops 방명록" \
    THEME_COLOR="#ffb6c1"

# 이 컨테이너는 5000번을 쓴다는 메모. 실제로 포트를 열진 않아서  접속하려면 -p 8080:5000으로 실행
EXPOSE 5000

# 컨테이너를 시작할 때마다 실행할 명령 (CMD가 여러 개면 마지막 것만 적용)
CMD ["python", "app.py"]
