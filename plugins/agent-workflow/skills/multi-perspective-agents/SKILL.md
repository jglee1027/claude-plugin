---
name: multi-perspective-agents
description: Use when the user asks for multi-perspective / team-agent analysis of one topic — runs each perspective as its own Claude, either as named teammates in the session's Agent Team (Agent + name, then SendMessage; tmux split panes when teammateMode is tmux/auto) or, inside Herdr (HERDR_ENV=1), as Claude agents in Herdr panes driven by the herdr CLI. Asks which one when both tmux and Herdr are present. Triggers — "다양한 관점", "팀 에이전트", "multi pane", "dev/QA/perf 분리".
---

# 🤝 Multi-Perspective Agents (Agent Team)

> 한 주제를 여러 렌즈로 **동시에** 분석할 때 — 세션의 Agent Team에 팀원을 `name`으로 spawn하고 `SendMessage`로 작업을 분배합니다. 분할 창은 Claude Code가 자동으로 관리하므로 `tail -F`를 직접 다룰 필요가 없습니다.
>
> 🐑 **herdr 지원 (1.2.0):** Claude Code의 분할 창 팀원은 tmux만 지원합니다. herdr 안에서는 **herdr가 pane을 나누고 pane마다 독립 Claude 세션을 띄우는 herdr 백엔드**로 같은 흐름을 실행합니다 — [Step 0](#-step-0--백엔드-선택) · [herdr 백엔드](#-herdr-백엔드-h1h7).
>
> ℹ️ **버전 메모 (Claude Code 2.1.x 이후):** `TeamCreate`/`TeamDelete` 도구는 없습니다. 팀은 **세션마다 하나씩 암묵적으로** 생기고, `Agent`의 `team_name` 인자는 무시됩니다. 팀원이 **tmux 분할 창**으로 뜰지 **메인 터미널 안(in-process)** 에서 돌지는 `teammateMode` 설정이 정합니다. 기본값은 `in-process`라서 설정하지 않으면 분할 창이 생기지 않습니다.

---

## 🎯 언제 쓰나

| 상황 | 도구 |
|:---|:---|
| ✅ PR/이슈/문서 한 건을 dev·QA·perf·arch 같은 **여러 렌즈로 교차 검토** | **이 스킬** |
| ✅ 사용자가 "팀 에이전트", "다양한 관점", "multi pane" 같은 용어를 직접 언급 | **이 스킬** |
| ❌ 단일 관점·단순 조사 | 단일 `Agent` 호출 |
| ❌ 순차적 작업(앞 단계 결과를 다음 단계가 이어받음) | 단일 세션 또는 `Agent` 직렬 호출 |
| ❌ 동일 파일을 동시에 편집해야 함 | 단일 세션 |
| ❌ 토큰 예산이 빠듯할 때 | 단일 `Agent` (teammate마다 별도 컨텍스트) |

---

## 🧭 Step 0 — 백엔드 선택

가장 먼저 세 가지 신호를 확인합니다:

```bash
# ① 이 Claude가 herdr pane 안인가  ② 이 Claude 프로세스 자체가 tmux 안인가
echo "HERDR_ENV=${HERDR_ENV:-} SELF_TMUX=${TMUX:+yes}"
# ③ herdr 화면(클라이언트)이 tmux 안에서 떠 있는가 — pane에는 $TMUX가 물려지지 않으므로 따로 확인
herdr_in_tmux=no
for p in $(pgrep -x herdr); do
  ps -o args= -p "$p" | grep -q ' server' && continue        # 서버(데몬)는 제외, 클라이언트만
  if [ -r "/proc/$p/environ" ]; then tr '\0' '\n' < "/proc/$p/environ" | grep -q '^TMUX=' && herdr_in_tmux=yes
  else ps eww -o command= -p "$p" 2>/dev/null | grep -q ' TMUX=' && herdr_in_tmux=yes; fi   # macOS
done; echo "HERDR_CLIENT_IN_TMUX=$herdr_in_tmux"
```

> 왜 ③이 따로 필요한가: herdr pane의 셸은 tmux 밖에서 떠 있는 **herdr 서버(데몬)** 가 만듭니다. 그래서 tmux 안에서 herdr를 실행해도 pane 안의 Claude에는 `$TMUX` 가 없습니다(②=no). tmux 안이라는 사실은 herdr **클라이언트** 프로세스의 환경에만 남습니다(2026-12-03 확인).

| ① herdr | ② SELF_TMUX | ③ 클라이언트가 tmux 안 | 백엔드 |
|:-:|:-:|:-:|:---|
| ✅ | no | no | **herdr** → [herdr 백엔드](#-herdr-백엔드-h1h7) (묻지 않음) |
| ✅ | ②·③ 중 하나라도 yes || **사용자에게 묻기** ↓ |
| ❌ | yes | — | **Agent Team** — tmux 분할 창 (아래 사전 점검 → Step 1~7) |
| ❌ | no | — | **Agent Team** — 아래 사전 점검의 판정 규칙대로 |

**herdr와 tmux가 함께 감지되면 반드시 `AskUserQuestion` 으로 묻고, 사용자가 고른 쪽으로만 진행합니다.** tmux 선택지의 설명은 상황에 맞는 문구 하나를 고릅니다 — Agent Team이 어디에 팀원을 띄우는지가 다르기 때문입니다:

| 상황 | tmux 선택지를 골랐을 때 실제로 일어나는 일 |
|:---|:---|
| ②=yes (이 Claude가 tmux pane 안) | Claude Code가 **이 Claude가 속한 tmux 창**을 나눕니다. herdr 화면 밖입니다. |
| ②=no, ③=yes (herdr를 tmux 안에서 실행 — 흔한 경우) + `teammateMode` tmux/auto | Claude Code가 **별도의 숨은 tmux 서버**(`-L claude-swarm-<claude PID>`, 세션 `claude-swarm`, attach 안 됨)를 만들어 그 안에 팀원을 띄웁니다. 사용자의 tmux에도 herdr 화면에도 보이지 않고, 보려면 `tmux -L claude-swarm-<PID> attach` 를 따로 실행해야 합니다(2026-12-03 확인). |
| ②=no, ③=yes + `teammateMode` 미설정/`in-process` | 메인 터미널 안 in-process 팀원. 분할 창 없음. |

```text
질문: tmux 안에서 herdr를 쓰고 있습니다. 팀원을 어디에 띄울까요?
헤더: 실행 위치
옵션 (multiSelect = false):
  ▸ herdr pane (권장) — 지금 보고 있는 herdr 화면을 나눠 팀원마다 Claude를 띄웁니다. 팀원 pane에서 직접 대화할 수 있습니다.
    Agent Team (tmux) — <위 표에서 상황에 맞는 한 줄>
```

- herdr를 고르면 아래 사전 점검(Agent Teams·teammateMode)은 건너뜁니다 — herdr 백엔드는 Agent Team을 쓰지 않습니다.
- 숨은 `claude-swarm` 세션 경로를 골랐다면, 팀원 spawn 직후 attach 명령을 사용자에게 알려 줍니다: `ls -t "${TMUX_TMPDIR:-/tmp}/tmux-$(id -u)" | grep -m1 claude-swarm` 로 소켓 이름을 찾아 `tmux -L <그 이름> attach`.

---

## 📋 사전 점검 (Agent Team 백엔드)

| □ | 항목 | 명령 |
|:-:|:---|:---|
| ⬜ | Agent Teams 기능 활성화 | 환경변수 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` |
| ⬜ | 분할 창 표시 모드 | `~/.claude/settings.json` 의 `"teammateMode"` 가 `"tmux"` 또는 `"auto"` (미설정 = `in-process`) |
| ⬜ | 현재 세션이 tmux 안에 있음 (분할 창을 쓸 때) | `echo $TMUX` (비어 있지 않아야 함) |
| ⬜ | 세션 팀의 실제 백엔드 | `~/.claude/teams/session-<id앞8자리>/config.json` 의 `backendType` (`in-process`면 이번 세션은 분할 창 없음) |

판정 규칙:

- **`teammateMode` 미설정 또는 `in-process`** → 팀 기능은 정상 동작하지만 **분할 창은 생기지 않습니다.** 그대로 진행하되 사용자에게 한 줄로 알립니다:
  ```text
  ℹ️ 팀원은 메인 터미널 안(in-process)에서 실행됩니다. 분할 창을 원하면 settings.json에 "teammateMode": "tmux"를 넣고 세션을 다시 시작하세요(또는 `claude --teammate-mode tmux`).
  ```
- **설정은 `tmux`/`auto`인데 `backendType`이 `in-process`** → 설정이 세션 시작 뒤에 바뀐 경우입니다. 표시 모드는 시작할 때 정해지므로 **세션 재시작**을 안내합니다.
- **분할 창 미지원 터미널** — VS Code 통합 터미널, Windows Terminal, Ghostty는 자체 분할을 지원하지 않습니다. 그 안에서 tmux를 실행해야 합니다.
- **`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` 꺼짐** → 일반 `Agent` 병렬 호출로 폴백하고 사유를 한 줄로 알립니다.
- `settings.json` 은 사용자가 직접 바꾸게 안내합니다(스킬이 임의로 수정하지 않음).
- **tmux 밖에서 `teammateMode` 가 `tmux`** (herdr pane 안 포함) — Agent Team은 in-process로 떨어지지 않고 **숨은 tmux 서버 `claude-swarm-<claude PID>`** 에 팀원을 띄웁니다(attach 안 됨). 사용자에게는 분할 창이 보이지 않으므로, 팀원을 보려면 `tmux -L claude-swarm-<PID> attach` 를 안내합니다. herdr 안이라면 Step 0에서 herdr 백엔드를 권합니다.

---

## 🚦 전체 흐름

```text
[0] 백엔드 선택 (herdr / Agent Team, 둘 다면 사용자에게 묻기)
     ↓
[1] 주제 파악
     ↓
[2] 팀원 후보 추천 → AskUserQuestion (사용자가 명시 안 했을 때만)
     ↓
[3] 산출물 디렉터리 준비 (팀은 세션에 이미 있음 — 생성 단계 없음)
     ↓
[4] 팀원 spawn (Agent + name) — 모두 한 메시지에서 병렬 (teammateMode=tmux면 분할 창 자동)
     ↓
[5] SendMessage로 각자에게 렌즈/지시 전달
     ↓
[6] 팀원이 idle 알림으로 결과 보고 (자동 전달)
     ↓
[7] 결과 합성 → REPORT.md
     ↓
[8] 팀원마다 shutdown_request
```

> 🐑 herdr 백엔드는 [2]~[6]과 [8]이 다릅니다: pane 분할 + `herdr agent start` → 지시 파일 + `herdr agent prompt --wait` → 산출물 파일 읽기 → 만든 pane만 `herdr pane close`. 자세한 절차는 [herdr 백엔드](#-herdr-백엔드-h1h7).

---

## 🧑‍🤝‍🧑 Step 1 — 팀원 추천 & 선택

**사용자가 페르소나를 명시하지 않았다면**, 주제를 분류한 뒤 후보를 추천합니다.

### 페르소나 카탈로그 (참고용)

| 페르소나 | 렌즈 | 대표 산출물 |
|:---|:---|:---|
| 🔧 **developer** | 코드 품질·정확성·방어 코딩 | APPROVE/REQUEST_CHANGES + concerns |
| 🧪 **tester** | 테스트 커버리지·엣지 케이스·회귀 위험 | 누락 케이스 목록 |
| ⚡ **performance** | 성능·동시성·자원 누수 | 핫스팟·리스크 표 |
| 🏛 **architecture** | 예외 설계·API 계약·일관성·문서화 | 비대칭/장기 유지보수 이슈 |
| 🔐 **security** | 인증·검증·CORS·취약점 | OWASP/PoC |
| 🎨 **ux** | UX·메시지·접근성·로케일 | 문구·플로우 코멘트 |
| 📚 **docs** | 문서·CHANGELOG·README 일관성 | 누락/모순 문서 |
| 🧭 **product** | 사용자 시나리오·범위·우선순위 | scope creep / 누락 시나리오 |
| 🌐 **i18n** | 메시지 외부화·다국어 | 하드코딩 문자열 |
| 📦 **release** | 호환성·deprecation·배포 영향 | 마이그레이션 노트 |

### 주제별 기본 추천 (제안만, 사용자가 수정 가능)

| 주제 유형 | 기본 4인 |
|:---|:---|
| **PR/코드 리뷰** | developer · tester · performance · architecture |
| **버그·장애 가설** | developer · performance · tester · ops |
| **신규 기능 설계** | product · architecture · security · ux |
| **문서/README 리뷰** | docs · developer · product |
| **릴리스 점검** | release · tester · security · docs |

### AskUserQuestion 형식

후보가 정해지면 **반드시** `AskUserQuestion` 으로 확인합니다. (자유 추가/변경 가능)

```text
질문: 어떤 관점으로 팀을 구성할까요?
헤더: 팀 구성
옵션 (multiSelect = true, 최대 4명 추천):
  ▸ developer (코드 품질·정확성)
    tester (테스트·엣지 케이스)
    performance (성능·동시성)
    architecture (예외 설계·일관성)
    security (취약점)
    ux (문구·접근성)
    docs (문서 일관성)
```

> ✋ 사용자가 페르소나를 **이미 명시**했다면 이 단계는 건너뜁니다.
> 👥 **최대 4명까지** — 그 이상은 토큰 비용 대비 효용이 빠르게 떨어집니다.

---

## 🏗️ Step 2 — 팀 (생성 단계 없음)

- 팀은 세션 시작 때 `~/.claude/teams/session-<id>/` 로 **자동 생성**됩니다. 리더는 현재 세션(`team-lead`)입니다.
- 이번 작업의 이름(**`<topic-kebab>`**, 예: `pr527-review`)은 산출물 디렉터리 이름으로만 씁니다. 충돌 시 `-2`, `-3` 접미사.
- **구버전 호환:** `ToolSearch("select:TeamCreate")` 로 `TeamCreate` 가 발견되는 구버전이면, 예전처럼 `TeamCreate(team_name=..., agent_type="lead-reviewer", description=...)` 로 팀을 만든 뒤 진행하고 Step 7에서 `TeamDelete()` 를 호출합니다. 발견되지 않으면 이 단계를 건너뜁니다.

---

## 👥 Step 3 — 팀원 spawn (한 메시지에서 병렬)

선택된 페르소나 N명을 **단일 어시스턴트 메시지** 안에서 `Agent(...)` N번 호출. **반드시 병렬**.

각 호출에 들어가야 할 파라미터:

| 파라미터 | 값 | 비고 |
|:---|:---|:---|
| `subagent_type` | `Explore` (읽기 전용) 또는 `general-purpose` (편집 필요) | 페르소나에 맞춰 |
| `name` | 페르소나 슬러그 (예: `developer`) | **필수.** 이름이 있어야 팀원으로 합류하고 SendMessage로 호출 가능 |
| `description` | 5단어 이내 | UI 표시 |
| `prompt` | "팀 합류 후 leader의 지시를 기다리라"는 한 줄 안내 | 본 지시는 SendMessage로 |
| `team_name` | **넣지 않음** | 현재 버전에서는 무시됨 (구버전에서만 Step 2의 팀명) |
| `run_in_background` | **넣지 않음** | 팀원은 자동으로 idle/wake |

> 💡 spawn 단계에서는 "팀에 합류하고 대기"라는 짧은 부트스트랩 프롬프트만 줍니다. 실제 작업 지시는 SendMessage로 — 그래야 분할 창에서 사용자가 각 팀원과 직접 대화할 여지가 남습니다.

---

## 📬 Step 4 — 작업 지시 (SendMessage)

팀원이 합류하면 각자에게 `SendMessage`로 렌즈와 지시를 전달합니다.

각 메시지에 포함할 항목:

1. **주제 + 렌즈** — 무엇을 어떤 시각으로 볼지
2. **읽어야 할 파일/PR 번호** — 구체 경로
3. **반드시 피할 행위** — 예: "코드는 수정하지 마", "다른 팀원 결과를 미리 보지 마"
4. **산출물 형식** — 섹션 헤더 고정 (Verdict · Strengths · Concerns · Risk level)
5. **결과 보고 방법** — "끝나면 leader에게 SendMessage로 150자 요약 + 풀 리포트는 `<artifact-dir>/<name>.md`에 저장"

> 📁 **산출물 디렉터리(`<artifact-dir>`) 선택 규칙** — 팀 spawn 전에 결정해 모든 팀원에게 일관되게 전달.
> 1. **기본: `<project>/.claude/agent-team/<team-name>/`** — 프로젝트 곁에 두어 찾기 쉽고, `/tmp` 처럼 휘발되지 않아 PR 근거 등 산출물 보존에 적합. git 추적은 `.gitignore` 가 아니라 `.git/info/exclude` 로 차단한다(아래 참조).
> 2. 프로젝트 메모리 / CLAUDE.md 가 별도 위치를 지정하면 → 그 위치
> 3. 사용자가 산출물을 **git에 함께 커밋**하겠다고 명시하면 → 저장소 안 추적 경로 (예: `docs/analysis/<team-name>/`)
> 4. 그 외 폴백 → `/tmp/<team-name>/` (휘발성 임시)
>
> ⚙️ **디렉터리 준비 (기본 경로 선택 시 필수)** — 팀원에게 경로를 알리기 전에 leader가 직접 처리:
> 1. `mkdir -p <project>/.claude/agent-team/<team-name>` 한 줄이면 충분 (상위 `.claude/`·`agent-team/` 도 함께 생성됨). 이미 있으면 그대로 사용.
> 2. **git 저장소가 아니면 이 단계를 건너뛴다** (`git rev-parse --git-dir` 실패 시).
> 3. **git 비추적 보장 — `.gitignore` 는 절대 건드리지 않는다.** `.gitignore` 는 저장소에 커밋되어 다른 개발자에게도 퍼지므로, 개인 산출물 규칙을 넣으면 오염이다. 대신 커밋되지 않는 로컬 전용 파일 `.git/info/exclude` 를 쓴다:
>    ```bash
>    git check-ignore -q .claude/agent-team/.gitkeep \
>      || echo '.claude/agent-team/' >> "$(git rev-parse --git-dir)/info/exclude"
>    ```
>    이미 무시되고 있으면(예: `.claude/` 전체가 ignore) 아무것도 하지 않는다. 중복 추가를 막기 위해 반드시 `git check-ignore` 로 먼저 확인할 것.
>
> 어떤 경로를 골랐는지 사용자에게 한 줄로 알려주세요 — "산출물: `.claude/agent-team/<team-name>/`".

예시 (developer):

```text
SendMessage(
  to = "developer",
  summary = "PR#527 코드 품질 리뷰",
  message = "PR opendataloader-pdf#527을 코드 품질·정확성 관점에서 리뷰해주세요. \
  대상: java/.../DocumentProcessor.java:543 근방, CLIMain.processFile. \
  하지 말 것: 코드 수정, 다른 팀원과 직접 의논(이번 라운드는 독립 검토). \
  산출물: .claude/agent-team/pr527-review/developer.md (Verdict / Strengths / Concerns(file:line) / Risk). \
  끝나면 저에게 150자 요약 + 산출물 경로를 SendMessage로 보내주세요."
)
```

---

## 📊 Step 5 — 진행 관찰 (자동, 폴링 금지)

- 팀원은 turn이 끝날 때마다 **자동으로 idle 알림**을 보냅니다 → 어시스턴트 conversation에 새 turn으로 도착.
- ❌ **하지 말 것:** `ls <artifact-dir>`, `tail`, `cat`, `sleep` — 폴링 컨텍스트만 낭비.
- ✅ 사용자가 직접 팀원에게 추가 질문할 수 있도록 표시 모드에 맞춰 안내:
  ```text
  💡 tmux 분할 창: 해당 팀원 pane을 클릭(또는 tmux prefix로 이동)해 직접 질문하세요.
  💡 in-process: 에이전트 패널에서 ↑↓로 팀원 선택 → Enter로 대화 보기·메시지 보내기 → Esc로 닫기.
  ```

---

## 🧩 Step 6 — 결과 합성

모든 팀원으로부터 보고 수신 후:

1. 각 팀원의 `<name>.md` 를 `Read`로 흡수.
2. `<artifact-dir>/REPORT.md` 작성 — 다음 구조:
   - **한 줄 결론**
   - **관점별 요약표** (페르소나 · 판정 · 리스크 · 핵심 지적)
   - **Must-fix (머지/배포 전 필수)** — file:line 인용
   - **Should (후속 이슈로 분리 권장)** — 표
   - **강점 / 약점**
   - **종합 권고**
3. 사용자에게 한 줄 결론 + 표 + 리포트 경로를 응답.

---

## 🧹 Step 7 — 정리

```text
모든 팀원에게:  SendMessage(to = "<name>", message = {"type":"shutdown_request","reason":"complete"})
(구버전에서 TeamCreate를 썼다면) 모두 종료된 뒤: TeamDelete()
```

> 현재 버전에서는 세션 팀이 세션과 함께 끝나므로 `TeamDelete` 가 필요 없습니다. `~/.claude/teams/session-*` 에 지난 세션 폴더가 쌓일 수 있으나, 삭제는 사용자 확인 후에만 합니다.

---

## 🐑 herdr 백엔드 (H1~H7)

Step 0에서 herdr를 골랐을 때의 절차입니다. Step 1(팀원 선택)과 산출물 디렉터리 규칙(Step 4의 📁 · ⚙️)은 그대로 쓰고, **팀원 spawn·지시·회수·정리만 herdr CLI로** 합니다.

> herdr 팀원은 Agent Team 멤버가 아니라 **pane마다 따로 뜬 독립 Claude 세션**입니다. `Agent`·`SendMessage`·idle 알림·`shutdown_request` 는 쓰지 않습니다. 지시와 결과는 **파일**로 주고받고, 상태는 `herdr agent` 명령으로 봅니다.
>
> herdr 명령 문법은 설치된 바이너리가 기준입니다. 막히면 `herdr agent`, `herdr pane` 을 인자 없이 실행해 확인하세요(맨 `herdr` 는 TUI를 띄우므로 실행하지 않습니다).

### H1 — pane 배치

1. 현재 pane 크기를 봅니다: `herdr pane layout --current`
2. **첫 팀원**은 현재 pane 오른쪽에(폭이 좁거나 세로로 긴 pane이면 아래에), **나머지 팀원**은 직전 팀원 pane을 아래로 나눠 한 열에 쌓습니다. 같은 방향으로 계속 나누면 폭이 너무 좁아지기 때문입니다.
   ```bash
   herdr pane split --current --direction right --cwd "$PWD" --no-focus      # 첫 팀원
   herdr pane split <직전 팀원 pane_id> --direction down --cwd "$PWD" --no-focus   # 2번째부터
   ```
   - 새 pane ID는 응답의 `.result.pane.pane_id` 에서 읽습니다. 예시나 순서로 짐작하지 않습니다.
   - `--no-focus` 로 사용자의 포커스를 리더 pane에 둡니다.
3. pane 이름을 페르소나로 붙입니다: `herdr pane rename <pane_id> <name>`
4. 만든 pane ID를 `<artifact-dir>/herdr-panes.txt` 에 `<name> <pane_id>` 형식으로 적어 둡니다. 정리(H7)와 세션 압축 후 복구에 씁니다.

### H2 — 팀원 시작

```bash
herdr agent start <name> --kind claude --pane <pane_id> --timeout 60000
```

- `<name>` 은 `[a-z][a-z0-9_-]{0,31}` 이고, **herdr 서버 전체에서 고유**해야 합니다. 다른 워크스페이스의 에이전트와 겹칠 수 있으므로 먼저 `herdr agent list` 로 확인하고, 겹치면 `-2`, `-3` 을 붙입니다.
- 성공 응답의 `agent_status` 가 `idle` 이면 지시를 받을 준비가 된 것입니다.
- `agent_not_ready`(시작 중 승인 창 등)면 H5처럼 사용자에게 해당 pane을 알립니다.

### H3 — 지시 전달 (파일 + 짧은 프롬프트)

팀원마다 Step 4의 다섯 항목(주제+렌즈, 읽을 파일, 피할 행위, 산출물 형식, 보고 방법)을 **`<artifact-dir>/<name>.brief.md`** 에 씁니다. 보고 방법은 SendMessage 대신 다음으로 바꿉니다:

```text
결과는 <artifact-dir>/<name>.md 에 저장하고, 이 pane에 "DONE <경로>" 한 줄과 150자 요약만 답하세요.
```

긴 지시를 터미널 입력으로 붙여 넣지 않고 파일로 넘기는 이유: 길이 제한·붙여넣기 모드 문제를 피하고, 지시가 기록으로 남습니다.

### H4 — 동시 실행과 완료 대기 (폴링 금지)

모든 팀원에게 프롬프트를 보내고 끝날 때까지 기다리는 일을 **백그라운드 Bash 한 번**으로 합니다 (`run_in_background: true`). `for` 목록은 H2에서 실제로 붙인 이름(접미사 포함)으로 바꿉니다:

```bash
for n in developer tester performance architecture; do
  herdr agent prompt "$n" "Read <artifact-dir>/$n.brief.md and follow it exactly." --wait --timeout 1800000 \
    > "<artifact-dir>/$n.wait.json" 2>&1 &
done
wait
```

- 다 끝나면 Bash 완료 알림이 옵니다. 그 전에 `ls`·`cat`·`sleep` 으로 들여다보지 않습니다.
- ⚠️ **`agent prompt` 후 따로 `agent wait` 를 부르지 않습니다.** 프롬프트 직후 팀원은 아직 `idle` 이라 `agent wait` 가 작업 시작 전에 곧바로 돌아옵니다(2026-12-03 확인). `prompt --wait` 는 작업 시작(`working`)을 확인한 뒤 기다리므로 이것만 씁니다.

### H5 — 승인 요청(`blocked`)과 실패

- 각 `<name>.wait.json` 에서 상태를 봅니다. `blocked` 면 팀원이 권한 승인이나 질문 창에서 멈춘 것입니다.
- **리더가 대신 답하지 않습니다.** 사용자에게 "`<name>` pane(`<pane_id>`)에서 승인이 필요합니다"라고 알리고, 사용자가 처리한 뒤 `herdr agent prompt <name> "Continue." --wait` 로 이어갑니다.
- `timeout`·`agent_prompt_stalled` 는 지시가 안 갔다는 증거가 아닙니다. 같은 지시를 다시 보내기 전에 `herdr agent get <name>`, `herdr agent read <name> --source recent-unwrapped --lines 80` 로 화면을 먼저 확인합니다.

### H6 — 결과 회수와 추가 질문

- 각 `<artifact-dir>/<name>.md` 를 `Read` 로 읽고, Step 6과 같은 구조로 `REPORT.md` 를 씁니다.
- 파일이 없으면 `herdr agent read <name> --source recent-unwrapped --lines 120` 으로 팀원 화면을 확인합니다.
- 추가 질문: `herdr agent prompt <name> "<질문> — 답은 <artifact-dir>/<name>-2.md 에" --wait --timeout 600000`
- 사용자에게는 팀원 pane을 직접 클릭해 대화할 수 있다고 안내합니다. 리더 쪽에서 특정 팀원을 보여 주려면 `herdr agent focus <name>` 를 씁니다.

### H7 — 정리

`REPORT.md` 를 쓴 **뒤에** 정리합니다. 지우기 전에 사용자가 팀원과 더 대화할지 한 줄로 묻고, 원하지 않으면:

```bash
herdr pane close <pane_id>      # herdr-panes.txt 에 적은, 이 스킬이 만든 pane만
```

- **이 스킬이 만들지 않은 pane·탭·워크스페이스는 닫지 않습니다.** 사용자나 다른 에이전트의 pane일 수 있습니다.
- `herdr server stop`, herdr 프로세스 종료는 절대 하지 않습니다 — 모든 pane이 함께 죽습니다.

---

## 📺 분할 창 동작 (직접 조작 금지)

- `teammateMode` 가 `tmux`(또는 tmux 안에서 `auto`)면, 팀원을 spawn할 때 Claude Code가 **자동으로 tmux 창을 분할**해 각 팀원 pane을 띄웁니다.
- `in-process`(기본값)면 분할 창 없이 메인 터미널의 에이전트 패널에 팀원이 표시됩니다.
- ❌ `tmux split-window`, `tail -F`, `tmux send-keys` — **이 스킬에서는 직접 호출하지 않습니다.** 자동 관리되는 레이아웃을 깨트립니다.
- 🐑 herdr 백엔드에서는 pane을 **herdr CLI로만** 다룹니다(H1~H7). tmux 명령으로 herdr 화면을 건드리지 않습니다.
- ✅ 탐색:
  - tmux 분할 창: 팀원 pane 클릭 또는 tmux prefix 이동
  - in-process: `↑↓` 팀원 선택 · `Enter` 대화 보기/메시지 · `Esc` 닫기 · `x` 팀원 중지
  - `Ctrl+T` — 작업 목록 토글 (tmux prefix 충돌 시 미동작 — 정상)

---

## 🚫 빨간 깃발 (멈춰야 할 신호)

| 생각 | 대신 할 것 |
|:---|:---|
| "tail로 로그를 들여다볼까" | ❌ Agent Team은 메시지 기반. tail 불필요. |
| "팀원을 한 명씩 순서대로 spawn" | ❌ 한 메시지에 모든 Agent 호출 → 진짜 병렬. |
| "팀원이 idle인데 죽은 건가" | ❌ idle은 정상 상태. 메시지 보내면 깨어남. |
| "팀원 결과 파일을 미리 cat" | ❌ idle 알림이 자동 도착. 폴링 금지. |
| "사용자가 팀원을 안 정했으니 그냥 4명 박자" | ❌ 먼저 AskUserQuestion으로 확인. |
| "주제가 단순한데 일단 팀부터" | ❌ 한 관점이면 단일 `Agent` 호출. |
| "TeamCreate가 없으니 팀 기능이 안 된다" | ❌ 현재 버전은 세션 팀이 자동 생성됨. `name`으로 spawn하면 팀원이 됨. |
| "분할 창이 안 뜨니 tmux를 직접 나누자" | ❌ `teammateMode` 설정 문제. 설정 후 세션 재시작을 안내. (herdr 안이면 Step 0에서 herdr 백엔드) |
| "tmux도 herdr도 있으니 아무거나 쓰자" | ❌ 둘 다면 Step 0에서 `AskUserQuestion` 으로 묻고 고른 쪽으로만 진행. |
| "herdr pane에 `$TMUX` 가 없으니 tmux 밖이다" | ❌ pane은 herdr 서버가 만들어 `$TMUX` 가 안 물려짐. Step 0의 ③(클라이언트 환경)으로 확인. |
| "tmux 밖이니 Agent Team은 in-process겠지" | ❌ `teammateMode=tmux` 면 숨은 `claude-swarm` tmux 서버에 뜸. 사용자에게 attach 방법 안내. |
| "herdr 팀원에게 SendMessage 보내자" | ❌ herdr 팀원은 Agent Team이 아님. 지시 파일 + `herdr agent prompt`. |
| "팀원이 승인 창에서 멈췄으니 대신 Enter" | ❌ 사용자에게 pane을 알리고 직접 처리하게 함 (H5). |

---

## ⚠️ 흔한 실수

| 실수 | 처방 |
|:---|:---|
| `tail -F` 패널 만들기 | 자동 분할 창이 있음. tail 제거. |
| 팀원 spawn 시 본 지시를 prompt에 넣기 | 부트스트랩만 — 본 지시는 SendMessage로. |
| 팀원 이름을 UUID로 부르기 | 항상 `name`(developer 등)으로. |
| `Agent` 호출에 `run_in_background: true` | 넣지 않음. 팀원은 자동으로 idle/wake. |
| `Agent` 호출에 `team_name` 지정 | 현재 버전에서는 무시됨. `name`만 지정. |
| `teammateMode` 미설정인 채로 분할 창 기대 | 기본값은 `in-process`. `"teammateMode": "tmux"` 설정 후 재시작. |
| 합성 전에 팀원 종료(shutdown_request) | 후속 질문 기회를 잃음. REPORT.md 작성 후 종료. |
| 5명 이상 추천 | 토큰 비용 폭증. 기본 3–4명. |
| herdr: `agent prompt` 직후 `agent wait` | 작업 시작 전에 곧바로 반환됨. `agent prompt --wait` 만 사용 (H4). |
| herdr: 긴 지시를 프롬프트에 직접 붙여넣기 | `<name>.brief.md` 에 쓰고 "읽고 따르라"만 전달 (H3). |
| herdr: pane을 같은 방향으로 계속 나누기 | 첫 팀원만 오른쪽, 나머지는 그 아래로 (H1). |
| herdr: 내가 만들지 않은 pane 닫기 | `herdr-panes.txt` 에 적은 pane만 닫기 (H7). |

---

## 📚 실전 사례

- **PR opendataloader-pdf#527 (2026-05-21)** — dev/test/perf/arch 4관점 → 약 2분에 동일 원인(파일 핸들 누수) 수렴. 사용자에게 한 줄 결론 + 표 + must-fix 1건 + follow-up 8건으로 종합 보고.
- **텀시트 재검토 (2026-10-01, Claude Code 2.1.286)** — 4관점 팀원은 정상 동작했으나 분할 창이 뜨지 않음. 원인: `TeamCreate` 부재(세션 팀 자동 생성) + `teammateMode` 미설정(기본 `in-process`, 팀 config의 `backendType: in-process`). 이 경험으로 사전 점검·Step 2·탐색 안내를 갱신.

---

- **tmux 안에서 herdr 실행 (2026-12-03)** — herdr 클라이언트는 tmux pane 안(`TMUX` 있음)이지만 pane 안의 Claude에는 `$TMUX` 가 없었음(pane은 tmux 밖 herdr 서버가 생성). 이 상태에서 `teammateMode=tmux` 로 팀원을 띄우자 in-process가 아니라 숨은 tmux 서버 `claude-swarm-<claude PID>`(detached)에 뜸. 이 경험으로 Step 0을 세 신호 기준으로 바꿈.
- **herdr 백엔드 검증 (2026-12-03, herdr 0.9.5)** — herdr pane 안의 리더가 `pane split --no-focus` → `agent start --kind claude` → 지시 파일 + `agent prompt` → 결과 파일 → `pane close` 를 실행해 동작 확인. 프롬프트 직후 `agent wait` 가 작업 시작 전에 `idle` 로 반환되는 것을 발견해 H4를 `prompt --wait` 로 정함. 팀원 Claude는 사용자 설정(auto 모드)을 이어받아 승인 창 없이 진행.

---

## 🔗 관련 메모

- [[feedback_tmux_multi_pane_agents]] — tmux 다중 pane 패턴 메모 (Agent Team 변형 우선, 폴백은 `claude -p`).
