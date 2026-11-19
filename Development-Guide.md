# Development Guide

원활한 협업과 코드 품질 유지를 위한 개발 가이드입니다. 처음 환경 세팅이 필요하다면 [[Getting Started]]를 먼저 확인해 주세요.

## 🌿 브랜치 규칙
- `main`: 기준이 되는 메인 브랜치 (직접 푸시 지양, PR을 통해 병합)
- `feat/기능명`: 새 기능 개발용 브랜치 (예: `feat/login`)
- `fix/버그명`: 오류 및 버그 수정용 브랜치 (예: `fix/null-error`)

## 📝 커밋 메시지 규칙
- `feat:` 새로운 기능 추가
- `fix:` 버그 수정
- `docs:` 문서 수정 (README, Wiki 등)
- `refactor:` 코드 리팩토링(기능 변화 없이 구조 개선)

## 🔄 Pull Request(PR) 진행 순서
1. `main`에서 새 작업용 브랜치를 만듭니다.
2. 코드를 수정하고 커밋·푸시합니다.
3. GitHub에서 `main` 대상으로 PR을 생성합니다.
4. 변경 사항을 점검한 뒤 병합(Merge)합니다.

## 🔗 관련 문서
- 시작 및 실행 방법은 [[Getting Started]]를 참고하세요.
- 실행 중 오류가 발생하면 [[Troubleshooting]]에서 해결 방법을 확인하세요.