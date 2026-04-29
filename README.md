# 딥러닝 수업 환경 - Mac (uv 사용)

## 왜 Docker 대신 로컬 설치인가요?

Docker 컨테이너 안에서는 Apple Silicon GPU(MPS)에 접근할 수 없습니다.
로컬에 직접 설치하면 PyTorch(MPS)와 TensorFlow(Metal) GPU 가속을 사용할 수 있습니다.

## 1. uv 설치

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

설치 후 터미널을 재시작하세요.

## 2. 패키지 설치

```bash
# 이 폴더(mac/)로 이동
cd mac

# 의존성 설치 (가상환경 자동 생성)
uv sync
```

이 한 줄이면 Python 가상환경 생성 + 모든 패키지 설치가 끝납니다.

## 3. GPU 확인

check_gpu.ipynb 실행 

Apple Silicon Mac이라면 다음과 같이 나옵니다:
- PyTorch: `Apple Silicon MPS 사용 가능`
- TensorFlow: `GPU: [PhysicalDevice(name='/physical_device:GPU:0', device_type='GPU')]`