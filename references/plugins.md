# 플러그인 고르기와 설치

kickoff 스킬 6번에서 플러그인을 설치하거나 고르기 전에 읽는다.

## 마켓플레이스와 설치 범위

- 공식 마켓플레이스 `claude-plugins-official`은 보통 처음 실행할 때 자동 등록된다. `claude plugin marketplace list --json`에 그 이름이 없을 때만 `claude plugin marketplace add anthropics/claude-plugins-official`로 등록한다. 명령의 현재 문법은 `claude plugin --help`로 확인한다.
- 이미 켜진 플러그인은 다시 설치하지 않는다. 새로 설치할 때, 이 제품을 만드는 동료에게도 꼭 필요한 것은 `--scope project`(커밋되는 `.claude/settings.json`에 기록)로, 내 작업 습관용은 `--scope local`로 한다. 같은 플러그인을 다른 마켓플레이스에서 또 설치하지 않는다.

## 후보

아래는 어느 프로젝트에서나 먼저 고려하는 기본 후보다. 이 프로젝트에만 맞는 도구는 `references/scout.md` 절차로 GitHub에서 찾는다.

| 필요한 경우 | 후보(제작자) | 확인할 점 |
|---|---|---|
| 복잡한 설계·계획·검증 워크플로 | `superpowers` (Jesse Vincent) | 공식 마켓 버전이 제작자 최신보다 늦을 수 있다. Windows에서는 Git Bash가 있어야 시작 안내가 주입된다 |
| 사용자 화면의 설계·구현 | `frontend-design` (Anthropic) | 스킬 1개, 훅·MCP 없음 |
| 라이브러리의 최신 공식 문서 조회가 반복됨 | `context7` (Upstash) | 질의 내용이 외부로 전송되므로 비밀·사내 코드를 질의에 넣지 않는다. 데스크톱 앱에서는 새 세션이 필요할 수 있다 |
| 해당 언어의 오류 탐지·탐색 | `typescript-lsp`, `pyright-lsp` 등 | 언어 서버 실행 파일이 따로 있어야 한다 |
| 민감 기능의 추가 보안 검토 | `security-guidance` (Anthropic) | 기본 미설치. 아래 조건을 먼저 확인한다 |

설치 형식: `claude plugin install <후보>@claude-plugins-official --scope <project 또는 local>`

설치하지 않는 것: 지속 반복 플러그인(`ralph-loop` 등, 지속 제어기는 `/goal` 하나), 다른 브라우저 조작 플러그인(Playwright MCP 등, 브라우저는 ego-browser 하나), ui-ux-pro-max·taste-skill 플러그인(규칙만 `references/design.md`로 빌린다).

디자인 도구: 화면이 핵심인 프로젝트에 한해 impeccable을 프로젝트 범위로 설치할 수 있다. 조건과 명령은 `references/design.md`를 따른다.

## 점검과 기록

- 서드파티는 설치 전 실제 내려받을 출처·버전, `SKILL.md`, 실행 스크립트, `hooks/hooks.json`, `.mcp.json`, `bin/`을 확인하고, 설치 후 `claude plugin details <이름>`으로 실제 구성 요소를 확인한다. 불필요한 외부 전송·자격증명 접근·난독화·광범위 도구 권한이 있으면 자동 설치하지 않는다. 공식 등록만으로 검토를 생략하지 않는다.
- MCP 서버나 `npx`로 실행하는 도구를 설정에 넣을 때는 `@latest`나 버전 없는 이름 대신 점검한 정확한 버전을 적는다. API 키는 설정 파일에 직접 쓰지 않고 환경변수로 넘긴다. MCP와 플러그인은 이 프로젝트에 실제로 쓰는 것만 켠다(켜 둔 도구가 많을수록 대화에 쓸 수 있는 공간이 줄어든다). 공식 CLI(`gh`, 배포 CLI 등)로 되는 일은 MCP를 더하지 않고 CLI로 한다.
- 프로젝트 설정을 동료에게 전달한 것만으로 플러그인 본체가 설치됐다고 보지 않는다. 각 PC에서 필요한 설치와 실제 활성화를 확인한다.
- LSP나 추가 스킬은 해당 언어의 오류 탐지·탐색에 실제 필요할 때만 설치한다. 모든 후보를 미리 설치하거나 거대한 harness를 중복 설치하지 않는다.
- 후보를 검토·보류한 경우에만 `docs/tooling.md`에 용도·필요 조건·출처·명령을 간단히 남긴다. 빈 후보 목록은 만들지 않는다.

## security-guidance 조건

Stop과 `git commit`·`git push` 때 diff와 관련 파일을 `api.anthropic.com`으로 보내 모델 검토를 한다(사용량·비용 발생, Stop에서 Claude를 최대 3회 다시 깨움). 세션 시작 때 Python 패키지를 내려받으며 Git Bash·Python·git 저장소가 필요하다. 인증·결제·개인정보 같은 민감 기능이 있고 비용과 전송을 사용자가 허용한 경우에만 설치하고, 설치하면 `/goal` 같은 지속 실행 제어와 함께 어떻게 동작하는지 확인한다. 기본 보안 검토는 의미 있는 변경의 독립 리뷰와 프로젝트의 기존 검사로 한다.

## 설치 뒤 반영

- 셸에서 `claude plugin install`로 설치하면 현재 세션에는 `/reload-plugins`를 입력하거나 새 세션을 열어야 반영된다.
- 세션 시작 뒤 `.claude/skills/` 폴더를 새로 만들었다면 `/reload-skills`가 필요할 수 있다.
- 이 slash 명령은 사람만 입력할 수 있다. 실제로 필요한 것만 이유와 함께 사람의 일로 한 번에 묶어 요청하고, 그 답과 무관한 일은 계속한다.
- 설치 후 `claude plugin list`, `claude plugin details <이름>`과 실제 노출된 기능을 확인한다.

## Superpowers와 스킬 사용 규칙

어떤 동료의 PC에도 특정 스킬이 있다고 가정하지 않는다. 현재 도구·플러그인·스킬을 먼저 확인하고 필요한 것만 사용한다. 공식 마켓플레이스 등재와 제작자가 Anthropic이라는 사실을 혼동하지 않는다.

- Superpowers는 복잡한 작업에 우선 고려하되, 설치 때문에 최소 기능 구현을 막지 않는다. 사용자 범위로 이미 켜져 있으면 그것을 쓴다. 중복은 해당 프로젝트의 로컬 비활성화부터 검토하며 전역 삭제를 하지 않는다.
- 스킬을 사용하면 실제 설치판의 내용을 읽고, 컴팩션 뒤에는 다시 읽는다(긴 스킬은 뒷부분이 잘려 다시 붙을 수 있다). 공식 채널 버전과 upstream 최신이 같다고 가정하지 않는다. 사람 확인 지점은 0번의 위임대로 처리하고 허구의 승인을 기록하지 않는다.
- 큰 계획은 `superpowers:writing-plans`, 작성된 계획의 다단계 실행은 `superpowers:subagent-driven-development`, 원인을 아는 서로 독립적인 문제 여러 개는 `superpowers:dispatching-parallel-agents`를 쓴다. 원인을 모르는 탐색형 디버깅에는 병렬 디스패치를 쓰지 않는다. 작은 수정에는 전체 절차를 강제하지 않는다. 이 문장은 사용자 지시로서 스킬의 "가능성이 조금만 있어도 호출" 기본값보다 우선한다. 해당 스킬이 없으면 같은 원칙으로 직접 진행한다.
