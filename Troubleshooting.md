# Troubleshooting

개발 및 실행 과정에서 자주 발생하는 문제와 해결 방법을 정리합니다. 기본 설치 과정은 [[Getting Started]]를 참고하세요.

## ❓ 자주 발생하는 문제 및 해결 방법

### 1. 패키지 또는 의존성 오류 (`ModuleNotFoundError` / `npm ERR!`)
- **원인:** 필요한 라이브러리가 설치되지 않았거나 잘못된 환경에서 실행한 경우
- **해결:** 가상환경을 활성화하거나 의존성 목록을 다시 설치한 뒤 실행합니다.
  ```bash
  # Python 예시
  pip install -r requirements.txt

  # Node.js 예시
  npm install