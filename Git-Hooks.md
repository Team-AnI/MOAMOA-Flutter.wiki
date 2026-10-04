# Git Hooks (`.githooks/`)

커밋하거나 push 할 때 **자동으로 실행되는 검사**입니다. 한 번 설치하면 따로 신경 쓸 필요가 없습니다.

← [[개발 자동화 도구]] 로 돌아가기

---

## 설치

```bash
make hooks     # 또는 make setup
```

설치 확인:

```bash
git config core.hooksPath
# .githooks  ← 이렇게 나오면 설치된 상태
```

> 이 저장소에만 적용됩니다. 다른 프로젝트에는 영향이 없습니다.

---

## 1. `commit-msg` - 커밋 메시지 자동 완성 + 검사

`git commit` 할 때마다 실행됩니다.

### ① 이슈 번호 자동 추가

브랜치 이름이 `feature/#12-login-ui` 처럼 이슈 번호를 갖고 있으면, 커밋 제목 끝에 **`(#12)` 를 자동으로 붙여줍니다.**

```bash
git commit -m "feat: 로그인 화면 UI 구현"
```
```
✓ 커밋 제목에 이슈 번호를 붙였습니다: feat: 로그인 화면 UI 구현 (#12)
```

이미 `(#번호)` 를 적었다면 그대로 둡니다.

### ② 형식 검사

커밋 제목이 `<type>: <subject> (#이슈번호)` 형식이 아니면 **커밋을 막습니다.**

| 커밋 메시지 (브랜치 `feature/#12-...`) | 결과 |
| --- | --- |
| `feat: 로그인 화면 구현` | ✅ → `feat: 로그인 화면 구현 (#12)` |
| `feat: 로그인 화면 구현 (#12)` | ✅ 그대로 |
| `로그인 화면 구현` | ❌ type 이 없음 |
| `Feat: 로그인 화면 구현` | ❌ type 은 소문자 |
| `feat:로그인 화면 구현` | ❌ `:` 뒤에 공백 필요 |
| `Merge branch 'main' ...` | ✅ git 이 만든 메시지는 검사하지 않음 |
| `Revert "..."` | ✅ 검사하지 않음 |

사용할 수 있는 type: `feat` `fix` `refactor` `style` `design` `test` `docs` `chore` `ci` `rename` `remove`
(각 type 의 의미는 README 의 **커밋 메시지 컨벤션** 참고)

막혔을 때는 이렇게 나옵니다.

```
✗ 커밋 메시지가 컨벤션과 다릅니다.

  입력: 로그인 화면 구현

  형식: <type>: <subject> (#이슈번호)
  예시: feat: 로그인 화면 UI 구현 (#12)
  ...
```

→ 메시지를 고쳐서 다시 커밋하면 됩니다. 방금 쓴 메시지를 이어서 고치려면:

```bash
git commit -e -F .git/COMMIT_EDITMSG
```

> 💡 **본문(두 번째 줄부터)** 은 검사하지 않습니다. 제목 한 줄만 형식을 맞추면 됩니다.

---

## 2. `pre-push` - push 전 검사

`git push` (또는 `make pr`) 할 때 실행됩니다. **CI 에서 떨어질 것을 미리 잡아줍니다.**

| 검사 | 실패하면 |
| --- | --- |
| main 브랜치로 직접 push | 바로 차단. 작업 브랜치에서 PR 을 올려주세요. |
| `dart format` (포맷) | `make format` 으로 자동 수정 → 커밋 → 다시 push |
| `flutter analyze` (정적 분석) | 출력된 경고 / 에러 수정 → 커밋 → 다시 push |

```
==> push 전 검사: dart format
==> push 전 검사: flutter analyze
No issues found!
✓ push 전 검사 통과
```

### 테스트까지 돌리고 싶다면

테스트는 시간이 걸려서 기본으로는 실행하지 않습니다. (CI 에서 실행됩니다)

```bash
PRE_PUSH_TEST=1 git push
```

---

## 검사 건너뛰기

급하게 올려야 할 때만 사용해주세요. **CI 와 브랜치 보호 규칙은 그대로 적용됩니다.**

```bash
git commit --no-verify -m "..."    # 이번 커밋만
git push --no-verify               # 이번 push 만
SKIP_HOOKS=1 git push              # 위와 같음
```

## hooks 끄기 / 다시 켜기

```bash
git config --unset core.hooksPath   # 끄기
make hooks                          # 다시 켜기
```

---

## 이런 경우엔

| 상황 | 해결 |
| --- | --- |
| 커밋했는데 이슈 번호가 안 붙어요 | ① `git config core.hooksPath` 가 `.githooks` 인지 확인 (`make hooks`) ② 브랜치 이름이 `type/#번호-설명` 형식인지 확인 |
| `permission denied: .githooks/...` | `make hooks` 를 다시 실행하세요. (실행 권한을 다시 줍니다) |
| `flutter 명령어가 없어 push 전 검사를 건너뜁니다` | 터미널에서 `flutter` 가 실행되는지 확인하세요. IDE 의 Git 기능으로 push 할 때 PATH 가 달라 생길 수 있습니다. |
| SourceTree / IDE 에서 커밋이 막혀요 | 정상입니다. 커밋 메시지 형식을 맞춰주세요. 오류 내용은 IDE 의 Git 로그 창에 나옵니다. |
