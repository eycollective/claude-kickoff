# kickoff

Claude Code로 새 프로젝트를 시작할 때 쓰는 개인 스킬입니다. `/kickoff` 뒤에 만들 것을 적으면 Claude가 아래 일을 이어서 진행합니다.

- 환경 확인
- 실제로 작동하는 최소 기능 구현
- 작업 목록(`TASKS.md`) 작성
- 짧은 지침(`CLAUDE.md`)과 인계 기록 작성
- 직접 검증
- 프로젝트에 맞는 스킬·플러그인을 GitHub에서 찾아 점검한 뒤 필요한 것만 사용
- 끝났다고 하기 전에 처음 적은 요구사항(스펙)과 실제 결과를 하나씩 대조
- 화면이 있으면 서로 다른 시안 2~3개를 보여 주고 고르게 함
- 프로젝트마다 "확인해 줘" 한마디로 핵심 동선을 다시 눌러 보는 검증 스킬을 만듦

비개발자가 쓰는 것을 전제로 합니다. 그래서 모든 설명을 쉬운 한국어로 하고, 기술 결정은 Claude가 내립니다. push와 배포는 테스트·빌드를 통과하면 묻지 않고 진행하고(GitHub은 `eycollective` 계정), 결제·실제 사용자에게 보내는 메시지·운영 데이터 삭제처럼 되돌리기 어려운 일은 먼저 묻습니다.

## 설치와 업데이트

필요한 것: Git, Claude Code 2.1.239 이상.

아래 명령 하나로 설치와 업데이트를 모두 합니다. 스킬 폴더가 없으면 새로 설치하고, 있으면 최신 내용을 받습니다. 몇 번을 실행해도 안전합니다.

PowerShell:

```powershell
if (Test-Path "$HOME\.claude\skills\kickoff") { git -C "$HOME\.claude\skills\kickoff" pull } else { git clone https://github.com/eycollective/claude-kickoff "$HOME\.claude\skills\kickoff" }
```

Git Bash:

```bash
if [ -d ~/.claude/skills/kickoff ]; then git -C ~/.claude/skills/kickoff pull; else git clone https://github.com/eycollective/claude-kickoff ~/.claude/skills/kickoff; fi
```

### Claude Code에게 한 번에 말하기 (설치·업데이트 + 시작)

새 프로젝트 폴더에서 Claude Code를 열고, 아래 문장의 `만들 것:` 뒤만 바꿔서 그대로 보내면 됩니다. 그러면 Claude가 다음 일을 차례로 합니다.

1. 스킬을 설치합니다(이미 있으면 업데이트).
2. 스킬 파일을 직접 읽습니다.
3. 바로 새 프로젝트를 시작합니다.

```
https://github.com/eycollective/claude-kickoff 를 ~/.claude/skills/kickoff 에 설치해 줘(이미 있으면 git pull로 업데이트). 그다음 그 폴더의 SKILL.md를 읽고 그대로 따라서 이 폴더에서 새 프로젝트를 시작해 줘. 만들 것: 동네 빵집 예약 페이지. 손님이 날짜와 빵을 고르면 사장님이 목록으로 확인한다.
```

이미 설치된 PC에서 업데이트가 필요 없으면 `/kickoff 만들 것 설명`이 더 간단합니다.

설치한 뒤에는 Claude Code 세션을 새로 열어야 명령 목록에 `/kickoff`가 나타납니다. 업데이트한 내용은 다음에 `/kickoff`를 실행할 때부터 적용됩니다.

## 사용

1. 새 프로젝트 폴더에서 Claude Code를 열고 입력합니다.

   ```
   /kickoff 동네 빵집 예약 페이지. 손님이 날짜와 빵을 고르면 사장님이 목록으로 확인한다.
   ```

   설명 없이 `/kickoff`만 입력하면 Claude가 무엇을 만들지 먼저 묻습니다.
2. 첫 보고 때 Claude가 `/goal ...`로 시작하는 한 줄을 보여 줍니다. 그 줄을 그대로 복사해 입력하면 남은 작업을 멈추지 않고 이어 갑니다.
3. 이미 진행 중인 프로젝트에도 똑같이 씁니다. 그 프로젝트 폴더에서 `/kickoff 다음 목표 설명`을 입력하면 됩니다. Claude가 기존 프로젝트인지 알아서 판단합니다. 기존 프로젝트라면 다음처럼 진행합니다.
   - 기존 파일과 아직 저장하지 않은 변경은 건드리지 않습니다.
   - 바꾸기 전에 지금 상태(어떤 검사가 원래 통과하고 실패하는지)부터 기록합니다.
   - 빠진 문서만 더하고, 별도 작업 브랜치에서 진행합니다.
4. 그만하고 싶을 때는 "마무리하자"라고 말하거나 `/handoff`를 입력합니다. 그러면 Claude가 정리하고 다음에 이어 갈 기록을 남깁니다.

## 들어 있는 파일

- `SKILL.md`: 본문. 핵심 규칙과 어떤 일에 어떤 참조 파일을 읽을지만 담는다(대화가 정리되면 앞의 5,000토큰만 다시 붙으므로 10,000바이트 안팎으로 유지한다. 2026-12-19 측정 4,592토큰)
- `references/working-agreement.md`: 대화 방식, 질문 기준, 허용·승인 범위, 위임 범위의 세부 문장
- `references/environment.md`: 시작할 때 환경과 기존 작업을 확인하는 규칙
- `references/self-update.md`: kickoff를 실행할 때마다 최신본을 받고, 7일마다 새 정보를 조사해 수정안을 내놓는 절차(반영은 승인 뒤)
- `references/review-log.md`: 마지막 점검 날짜, 대기 중인 수정안, 반영·기각 기록
- `references/tasks.md`: 제품 스펙과 작업 원장(`TASKS.md`)의 형식과 규칙
- `references/build.md`: 최소 기반 만들기, 구현·병렬 작업·검증·커밋 규칙, 보고 형식
- `references/plugins.md`: 플러그인을 고를 때 읽는 표와 조건
- `references/design.md`: 화면 디자인 규칙. awesome-design-md를 참고해 프로젝트 전용 `DESIGN.md`를 만들고(한글 글꼴·줄바꿈 포함), ui-ux-pro-max의 업종별 데이터는 설치 없이 참고하며, impeccable은 화면이 핵심인 프로젝트에만 안전 설정으로 씁니다. taste-skill의 규칙도 일부 빌려 왔습니다.
- `references/quality.md`: 품질·보안·배포 점검표. AI가 쓴 코드에서 자주 생기는 빈틈, 화면 확인 때 볼 것, 보안 점검, 배포를 멈추는 조건, 리뷰 지적의 등급을 담았습니다. affaan-m/ECC의 규칙 중 쓸 만한 것만 빌려 왔고 ECC 자체는 설치하지 않습니다.
- `references/ego-browser.md`: 브라우저 설치 확인, 작업 공간, 로그인이 필요한 사이트 처리
- `references/scout.md`: 프로젝트 설명을 보고 그 프로젝트에 맞는 스킬·플러그인을 GitHub에서 찾는 절차. 스타 수와 최근 관리 여부로 후보를 추리고, 실제로 도움이 되는지와 안전한지 점검한 뒤 프로젝트당 3개 이내로만 넣습니다. 조사는 뒤에서 진행되어 구현을 늦추지 않으며, 결과는 `docs/tooling.md`에 남습니다.
- `references/existing-project.md`: 이미 진행 중인 프로젝트에 적용할 때의 규칙(시작 전 기준선 기록, 기존 변경 보존)
- `references/context-files.md`: `CLAUDE.md`의 필수 줄, 인계 기록(`.context.md`), 결정 기록(ADR) 형식
- `references/goal-permissions.md`: 권한 설정 규칙과 `/goal`로 계속 진행시키는 방법
- `references/handoff.md`: 프로젝트에 만드는 작업 종료 스킬(`/handoff`)의 내용
- `references/verify.md`: 프로젝트에 만드는 "확인해 줘" 검증 스킬의 형식과 규칙
- `references/hooks.md`: 훅을 만들 때의 규칙과 `/goal`을 쓸 수 없을 때의 지속 훅 설계

## 함께 쓰면 좋은 것 (선택)

- [ego lite](https://lite.ego.app/): 화면을 직접 눌러 보며 확인할 때 씁니다. 이 앱이 없으면 Claude가 화면 확인을 "미확인"으로 남깁니다.
  - 외부 사이트 작업도 맡길 수 있습니다. 해당 사이트에 ego lite로 **한 번만 직접 로그인**해 두면, 그다음부터는 Claude가 로그인된 상태로 작업합니다. 로그인이 필요해지면 Claude가 "○○ 사이트에 로그인해 주세요"라고 요청합니다.
  - Claude가 직접 로그인하게 하려면 프로젝트의 `.env`에 아이디와 비밀번호만 적어 두면 됩니다.

    ```
    SHOP_ID=내아이디
    SHOP_PW=내비밀번호
    ```

    처음 로그인할 때 Claude가 로그인 주소를 정합니다. 요청에 사이트 주소가 있으면 그것을 쓰고, 없으면 "SHOP 로그인 주소가 `https://...`가 맞나요?"라고 한 번 묻습니다. 확인된 주소는 Claude가 `.env`에 `SHOP_LOGIN_URL`로 적어 두므로 다음부터는 묻지 않습니다. 그 뒤로 Claude는 다음처럼 로그인합니다.
    - 로그인 스크립트가 이 값을 직접 읽어 입력하므로, 값이 대화나 기록에 나오지 않습니다.
    - 주소가 `SHOP_LOGIN_URL`과 다른 도메인인 페이지에는 입력하지 않습니다. 가짜 로그인 페이지를 막기 위해서입니다.
    - 2단계 인증 코드는 사람에게 요청합니다.
    - 로그인이 2번 실패하면 멈춥니다.
  - `.env`는 저장소에 올리지 않습니다. 이 방식에는 위험이 따릅니다. 에이전트가 실제 계정 정보에 접근하고, 가짜 페이지에 속아 입력할 수도 있습니다. 중요한 계정은 ego lite에서 직접 로그인하는 방식을 권합니다.
  - 결제·발송·게시·삭제처럼 되돌리기 어려운 일은 먼저 무엇을 할지 보여 주고 승인을 받습니다.
- `superpowers`, `frontend-design` 플러그인: 필요할 때 Claude가 설치 여부를 확인합니다.
