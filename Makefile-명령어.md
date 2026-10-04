# Makefile 명령어

자주 쓰는 긴 명령어를 `make <이름>` 으로 짧게 실행할 수 있습니다.

← [[개발 자동화 도구]] 로 돌아가기

---

## 목록 보기

```bash
make          # 또는 make help
```

명령어가 기억나지 않으면 일단 `make` 만 입력하세요. 전체 목록과 설명이 나옵니다.

---

## 전체 명령어

### 환경 세팅

| 명령어 | 하는 일 | 실제로 실행되는 것 |
| --- | --- | --- |
| `make setup` | 개발 환경 점검 + 의존성 설치 + git hooks 설치 | `./moamoa-flutter-setup.sh` |
| `make hooks` | git hooks 설치 | `git config core.hooksPath .githooks` |
| `make get` | 의존성 설치 | `flutter pub get` |

### 검사 (CI 와 동일)

| 명령어 | 하는 일 | 실제로 실행되는 것 |
| --- | --- | --- |
| `make check` | **CI 와 같은 검사 전체** (PR 올리기 전 추천) | format-check → analyze → test |
| `make format` | 코드 포맷 **자동 수정** | `dart format .` |
| `make format-check` | 포맷 검사만 (수정 안 함) | `dart format --output=none --set-exit-if-changed .` |
| `make analyze` | 정적 분석 | `flutter analyze` |
| `make test` | 테스트 | `flutter test` |

### 실행 / 빌드

| 명령어 | 하는 일 | 실제로 실행되는 것 |
| --- | --- | --- |
| `make run` | 앱 실행 | `flutter run` |
| `make build-apk` | Android debug APK 빌드 | `flutter build apk --debug` |
| `make clean` | 빌드 캐시 삭제 후 의존성 재설치 (**빌드가 이상할 때 먼저 해보세요**) | `flutter clean` + `flutter pub get` |

### 작업 흐름

| 명령어 | 하는 일 | 자세히 |
| --- | --- | --- |
| `make start ISSUE=12 NAME=login-ui` | 이슈 #12 작업 브랜치 생성 + 담당자 지정 | [[작업 시작 스크립트]] |
| `make pr` | 현재 브랜치로 PR 생성 (리뷰어 자동 지정) | [[PR 생성 스크립트]] |
| `make pr REVIEWER=gsmin02` | 메인테이너 외 리뷰어를 추가해서 PR 생성 | [[PR 생성 스크립트]] |
| `make pr-draft` | Draft PR 생성 | [[PR 생성 스크립트]] |

---

## 상황별 추천

| 이럴 때 | 이렇게 |
| --- | --- |
| 처음 프로젝트를 받았을 때 | `make setup` |
| 새 작업을 시작할 때 | `make start ISSUE=번호 NAME=설명` |
| PR 올리기 전 | `make check` |
| CI 에서 포맷 검사가 실패했을 때 | `make format` → 커밋 → push |
| 빌드가 갑자기 안 될 때 | `make clean` |
| 작업을 다 했을 때 | `make pr` |

---

## Windows 에서 `make` 가 없다면

- `make` 없이 실제 명령어를 직접 실행해도 똑같습니다. (위 표의 "실제로 실행되는 것")
- 설치하려면: `choco install make` 또는 `winget install GnuWin32.Make`
- 스크립트(`scripts/*.sh`)는 **Git Bash** 에서 실행해주세요.

## 명령어를 추가하고 싶다면

`Makefile` 에 아래 형식으로 추가하면 `make help` 목록에 자동으로 나옵니다. (`## ` 뒤가 설명)

```makefile
gen: ## 코드 생성 (build_runner)
	dart run build_runner build --delete-conflicting-outputs
```

> ⚠️ 명령어 줄의 들여쓰기는 **반드시 탭(Tab)** 이어야 합니다. 스페이스로 쓰면 `missing separator` 오류가 납니다.
