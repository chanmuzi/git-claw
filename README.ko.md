<p align="right">
  <a href="README.md">English</a>, <a href="README.ko.md">한국어</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img src="assets/banner-light.svg" alt="git-claw" width="700">
  </picture>
</p>

<h1 align="center">git-claw</h1>
<p align="center">일관된 Git 워크플로우를 위한 Agent Skill</p>

<p align="center">
  <img src="https://img.shields.io/badge/skills-10-8B5CF6?logo=git&logoColor=white" alt="Skills" />
  <a href="https://agentskills.io"><img src="https://img.shields.io/badge/Agent_Skills-compatible-0EA5E9?logo=robotframework&logoColor=white" alt="Agent Skills" /></a>
  <img src="https://img.shields.io/github/license/chanmuzi/git-claw?color=blue" alt="License" />
  <img src="https://img.shields.io/github/last-commit/chanmuzi/git-claw?color=orange" alt="Last Commit" />
</p>

---

사람에게도, 에이전트에게도 읽기 좋은 Git 히스토리.

git-claw는 커밋, PR, 이슈, 코드 리뷰의 포맷을 하나로 통일하는 [Agent Skill](https://agentskills.io)입니다. 한 번 설치하면 모든 협업 산출물이 같은 컨벤션을 따릅니다: 혼자 작업할 때도, 팀으로 협업할 때도.

- **읽기 좋은 히스토리**: 구조화된 커밋, PR, 이슈로 누구든 (어떤 에이전트든) 한눈에 맥락을 파악
- **멀티 모델 코드 리뷰**: 도메인 전문 에이전트에 선택적으로 Codex adversarial 분석을 더해 교차 검증하고 severity 기반으로 정렬
- **세션 연속성**: `/handoff`로 작업 컨텍스트를 캡처해 다음 세션에서 바로 이어 작업

---

### 스킬

| | Skill | 설명 |
|:---:|---|---|
| 📝 | `/commit` | diff 기반 conventional commit 생성 |
| 🔀 | `/pr` | 구조화된 PR 생성 및 자동 labeling |
| 📋 | `/issue` | 템플릿 기반 이슈 생성 및 우선순위 labeling |
| 💬 | `/review-reply` | 리뷰 코멘트 분석 및 답글 |
| 🔍 | `/code-review` | 멀티 에이전트 severity 기반 코드 리뷰 |
| 🤝 | `/handoff` | 세션 이관 프롬프트 생성 |
| 📖 | `/explain-diff` | diff 이해용 인터랙티브 HTML 설명 문서 생성 |
| 🧪 | `/micro-world` | 동작을 만져볼 수 있는 일회성 인터랙티브 시뮬 생성 |
| 📄 | `/visual-doc` | 조사와 분석 내용을 온-브랜드 인터랙티브 문서로 생성 |
| 🖼️ | `/eli5` | 도메인 밖 사람을 위한 그림 위주 설명 자료 생성 |

## 설치

### Claude Code Plugin (권장)

```bash
# marketplace 추가
/plugin marketplace add chanmuzi/git-claw

# plugin 설치
/plugin install git-claw@git-claw
```

### Skills CLI

```bash
npx skills add chanmuzi/git-claw
```

대화형 installer에서 스킬, 대상 agent, 범위(project/global), 설치 방식을 선택할 수 있습니다.

<details>
<summary>프롬프트 없이 한번에 설치</summary>

```bash
npx skills add chanmuzi/git-claw --skill commit --skill pr --skill issue --skill review-reply --skill code-review --skill handoff --skill explain-diff --skill micro-world --skill visual-doc --skill eli5 -g
```

</details>

### 업데이트

**Claude Code Plugin:**

```bash
/plugin update git-claw@git-claw
```

또는 auto-update 활성화: `/plugin` → **Marketplaces** 탭 → marketplace 선택 → **Enable auto-update**

**Skills CLI:**

```bash
npx skills check    # 업데이트 확인
npx skills update   # 전체 업데이트
```

> Symlink(권장)으로 설치한 경우 한 번의 업데이트로 모든 agent에 즉시 반영됩니다. Copy로 설치한 경우 각 복사본을 개별 업데이트해야 합니다.

> **Skill rename은 자동으로 추적되지 않습니다.** upstream에서 skill이 rename되면 Skills CLI는 옛 디렉터리를 그대로 남겨둡니다. 동일한 description을 가진 skill이 두 개로 보이거나, 옛 이름으로 노출될 수 있습니다. 옛 폴더를 수동으로 제거하세요: **설치한 scope과 동일한 scope으로 제거해야 합니다**:
> ```bash
> # Global 설치 (npx skills add ... -g)  →  ~/.codex/skills/{old-name}
> npx skills remove {old-name} -g     # 또는
> rm -rf ~/.codex/skills/{old-name}
>
> # Project 설치 (-g 없이 설치)  →  ./.codex/skills/{old-name}
> npx skills remove {old-name}        # 또는
> rm -rf ./.codex/skills/{old-name}
> ```
> 이후 Codex CLI 세션을 재시작해야 skill 목록이 갱신됩니다.

## 스킬

> **Agent별 호출 prefix:** Claude Code는 `/` (예: `/commit`), Codex CLI는 `$` (예: `$commit`)를 사용합니다.

### `/commit`: Git 커밋 생성

staged/unstaged 변경 사항을 분석하고 conventional commit 메시지를 제안합니다. staging 전에 변경 파일을 의도(intent)별로 그룹핑합니다. 의도는 인프라, agent 설정, 앱 코드, 빌드 도구, 문서, 테스트로 나뉩니다. 여러 의도가 섞인 변경은 자동으로 별도 commit으로 분리되며, 강하게 의존하는 변경(스키마+코드, 시그니처+호출처, 코드+검증 테스트)은 same-intent exception으로 같은 commit에 유지됩니다. 메시지에는 em-dash, en-dash, 가운뎃점을 쓰지 않습니다.

```
/commit              # 분석 후 커밋
/commit --amend      # 직전 커밋에 변경사항 합치기
```

타입: `feat`, `fix`, `refactor`, `style`, `docs`, `test`, `perf`, `chore`, `hotfix`

### `/pr`: Pull Request 생성

구조화된 템플릿으로 PR을 생성합니다. Individual PR과 Release PR 모드를 자동으로 구분합니다. 제목과 본문에는 em-dash, en-dash, 가운뎃점을 쓰지 않아 AI가 쓴 흔적을 남기지 않습니다. 모든 스킬이 같은 규칙을 따릅니다.

```
/pr              # Individual PR (Feat, Fix, Refactor 등)
/pr -g           # Mermaid 변경 흐름 그래프 포함
/pr release      # Release PR (dev → main 통합)
```

### `/issue`: GitHub 이슈 생성

구조화된 템플릿으로 이슈를 생성하고, type/priority label을 자동으로 부여합니다.

```
/issue             # 일반 이슈 (컨텍스트에서 유형 추론)
/issue bug         # Bug Report
/issue feature     # Feature Request
```

### `/review-reply`: PR 리뷰 분석 및 답글

PR의 리뷰 코멘트(CodeRabbit, Copilot, 팀원 등)를 수집하고, 실제 코드 대비 유효성을 분석한 뒤 결과를 논의합니다. 각 항목은 근거가 되는 원문을 그대로 인용하고 수정안을 diff로 보여주므로, 파일을 직접 열지 않고도 수용/기각을 판단할 수 있습니다. 기각 항목도 리뷰어의 주장을 반박하는 코드를 인용합니다.

```
/review-reply          # 현재 브랜치의 PR 리뷰
/review-reply 42       # PR #42 리뷰
```

### `/code-review`: Context-Aware 코드 리뷰

PR 또는 로컬 코드 변경사항을 도메인별 전문 agent(Security, Performance, Architecture, Domain Logic)로 병렬 분석합니다. PR 모드에서는 PR의 목적을 리뷰의 핵심 렌즈로 활용하여 불완전한 구현, 일관성 누락, 목적 불일치를 감지합니다. diff 외부 finding에 대해 인과관계 필터를 적용하여 PR과 무관한 기존 이슈를 자동 제외합니다. 이어서 **Reporting Bar**가 "참인 finding"과 "보고할 finding"을 분리합니다. 살아남은 각 finding에 severity와 독립된 판정을 부여하여, `ship-blocker`와 `in-scope-gap`만 전문 보고하고, 선행 이슈는 `밖으로 미룸`에 한 줄로만 남기며 인라인 코멘트로 달지 않고, 취향 수준의 관측은 건수로만 집계합니다. 잘라낸 것은 `기각 {n}건` 한 줄로 드러나므로, 짧은 리뷰가 누락이 아니라 판단으로 읽힙니다. severity 기반 구조화된 리뷰를 생성합니다 (🔴 Critical, 🟡 Warning, 🟢 Info). 모든 finding은 문제가 되는 코드를 그대로 인용하고 수정안을 diff로 제시하므로, 파일을 열어 무엇이 문제였는지 되짚지 않아도 리포트만으로 판단할 수 있습니다. 변경사항이 없으면 자동으로 현재 작업 디렉토리 리뷰로 전환하며, 대화 맥락을 반영하여 최적의 리뷰 범위를 결정합니다.

```
/code-review           # PR 자동 감지 → 변경사항 리뷰 → 현재 디렉토리 리뷰 (대화 맥락 반영)
/code-review 42        # PR #42 코드 리뷰
/code-review src/auth/ # 특정 경로 코드 리뷰
```

PR 모드에서 findings는 GitHub Review API를 통해 diff의 특정 라인에 inline comment로 게시됩니다.

<details>
<summary>플래그</summary>

- `--wd`: PR 자동 감지를 건너뛰고 working directory 모드 강제
- `--domain security,perf`: 자동 감지 대신 도메인 수동 지정
- `-y` / `-f`: 승인 없이 즉시 게시
- `-g`: Mermaid 변경 흐름 그래프 생성 (PR 모드 전용)
- `-q` / `--quick`: Quick 모드: 단일 패스, 도메인 최대 2개, Critical/Warning 우선
- `--full-scan`: diff 외부 pre-existing issue도 General Findings에 포함 (PR 모드 전용)
- `-a` / `--all`: Reporting Bar를 건너뛰고 confirmed finding 전체 보고 (기각분 포함, 감사 목적)
- `--codex`: Codex adversarial 리뷰 opt-in (기본값 off)
- `--codex-general`: Codex 일반 리뷰만 opt-in
- `--codex-both`: Codex 일반 리뷰 + adversarial 동시 실행
- `--no-codex`: 자연어 Codex 요청이 있어도 Codex 강제 비활성화

</details>

<details>
<summary>Codex 통합 (선택 사항)</summary>

Codex는 기본적으로 꺼져 있습니다. `--codex`(또는 `--codex-general` / `--codex-both`)를 붙이면 도메인 에이전트와 병렬로 Codex가 실행되고, findings는 교차 검증 후 출처 태그와 함께 통합됩니다. 실행 전에 companion의 `setup --json`으로 [Codex 플러그인](https://github.com/openai/codex) 설치, Codex CLI 존재, 로그인 여부를 확인하며, 하나라도 빠져 있으면 Codex 없이 조용히 리뷰하지 않고 리뷰를 중단한 뒤 상황에 맞는 설정 안내(`claude plugin add codex`, `npm install -g @openai/codex`, `codex login`, `/codex:setup`)를 출력합니다.

</details>

### `/handoff`: 세션 Handoff 프롬프트

현재 세션의 작업 컨텍스트를 다음 세션으로 이관하기 위한 copy-ready handoff 프롬프트를 생성합니다. 단 하나의 원칙 위에 서 있습니다: **다음 세션이 저장소를 읽어서 알아낼 수 있는 것은 쓰지 않는다.** 다음 세션은 코드를 스스로 탐색하는 에이전트이므로, handoff에는 저장소에 남지 않는 것만 담습니다: 내린 결정과 그 이유, 시도했다 버린 접근, 사용자가 정한 제약, 그리고 첫 행동. 나머지는 경로로만 참조합니다.

```
/handoff                   # 자동 감지 후 handoff 프롬프트 생성
/handoff -y                # 확인 없이 즉시 출력
/handoff auth 리팩토링      # 특정 주제에 집중한 handoff 생성
```

<details>
<summary>상세</summary>

**브리핑이 아니라 지시:** 붙여넣는 순간 다음 에이전트가 바로 작업을 시작하는 프롬프트이며, 사용자가 평소 말하는 구어체로 작성됩니다. 읽고 나서 다시 "그럼 이거 해줘"라고 시켜야 하는 상태 요약이 아닙니다. 모든 handoff는 행동으로 끝납니다: 방향이 미정이어도 "먼저 X 훑어보고 어떻게 갈지 알려줘"라는 지시가 됩니다.

**구조:** directive(어느 브랜치에서 무엇부터 할지) + 맥락 불릿 최대 4개 + 참고 경로. 전체 15줄 상한. 쓸 내용이 없는 섹션은 통째로 생략합니다: 맥락이 비는 것도 정상적인 결과입니다.

**Git:** 브랜치 이름과 커밋되지 않은 변경의 유무만. commit log, diff stat, 파일 목록은 넣지 않습니다. 다음 세션이 `git status` 한 번이면 확인할 수 있기 때문입니다.

**스킬 이름 미언급:** 명시적으로 요청하지 않는 한 slash command나 플러그인 스킬을 추천하지 않습니다. 다음 세션은 다른 에이전트에서, 다른 플러그인 구성으로 실행될 수 있으므로 도구는 스스로 고릅니다.

**출력:** `/copy`에 최적화된 터미널 텍스트. 파일 내용을 반복하지 않고 경로만 참조합니다.

</details>

### `/explain-diff`: Diff 이해하기

diff, 커밋, 브랜치, PR을 위한 self-contained 인터랙티브 HTML 설명 문서를 생성합니다: 공유하거나 머지하기 전에 변경을 진짜로 이해할 수 있도록. Geoffrey Litt의 explain-diff에서 영감을 받았습니다: 에이전트가 짠 코드의 병목은 정확성이 아니라 사람의 이해입니다. 문서는 변경을 literate diff(산문 + 원문 그대로의 코드 발췌)로 풀어내고, 건드린 모든 경로를 주석 달린 디렉토리 트리로 보여주며, 5문항 퀴즈로 끝납니다. 오답이면 정답 대신 관련 섹션을 가리키는 힌트가 나오며, 이 힌트는 해당 섹션으로 바로 가는 링크입니다 (돌아올 때는 "퀴즈로 돌아가기" 칩). 완료 게이트는 5/5에서만 열립니다.

```
/explain-diff          # working diff 설명 문서 생성
/explain-diff 42       # PR #42 설명 문서 생성
/explain-diff src/     # 특정 경로로 diff 범위 제한
```

<details>
<summary>상세</summary>

**조사 우선:** 문서를 쓰기 전에 모든 hunk와 그걸 감싸는 함수를 읽고, 커밋/PR 본문에서 명시된 의도를 추출하고, 호출자와 테스트를 탐색한 뒤 hunk를 서사적 테마로 묶습니다: 문서는 라인이 아니라 동작을 설명합니다.

**3파트 구조:** 개요(배경 + 디렉토리 트리 + 선택적 인터랙티브 피규어), 변경 사항(테마별 카드: 설명, 호출 순서나 횟수가 바뀌는 테마에는 변경 전/후 흐름 그림, 원문 그대로의 diff, 핵심 정리), 이해 점검(리스크 포인터 + 퀴즈).

**정직한 설계:** 의심은 확정된 버그가 아닌 주의 포인터로만 제시하고, 코드 인용은 원문 그대로만 하며, 완료 버튼은 이해 상태만 표현합니다: 실제로 수행하지 않는 액션을 흉내 내지 않습니다.

**자연스러운 한국어:** 제목은 문장형이 아니라 명사형/개조식으로 짧게 쓰고(한글 `word-break: keep-all`로 어절 단위 개행), 대시와 가운뎃점, 억지 한자어, 번역투를 피합니다. AI가 쓴 티를 남기는 표현을 걷어냅니다.

**출력:** 외부 의존성 없는(CDN, 웹폰트 금지) 단일 HTML 파일을 저장소 루트에 `explain-diff-<slug>.html`로 저장하고 절대경로를 안내합니다. 자동으로 열거나 커밋하지 않습니다. 라이트와 다크 모두 지원합니다: 기본은 시스템 설정을 따르고, 우측 상단 버튼으로 전환할 수 있습니다. 인쇄하거나 PDF로 저장하면 A4, 라이트 테마, 배경색 유지, 접힌 구간이 펼쳐진 상태로 나옵니다.

</details>

### `/micro-world`: 동작 안에 들어가 보기

특정 동작(상태 머신, 알고리즘, 데이터 변환, 프로토콜 흐름)을 직접 조작하며 체감할 수 있는 일회성 인터랙티브 HTML 시뮬레이션을 만듭니다 (Seymour Papert의 "Mathland" 개념). `/explain-diff`의 형제 스킬입니다: 그쪽이 일관된 구조의 문서를 만든다면, 이쪽은 시각 언어만 공유하는 주문제작 시뮬을 만듭니다. 적용성 게이트가 있어 시뮬로 얻는 게 없는 변경(설정, rename, 의존성 범프)에는 정직하게 거절하고 `/explain-diff`를 권합니다. 시뮬은 실제 코드 로직을 모델링하며, 단순화한 지점은 각주로 고지됩니다. 각 월드는 가이드 시나리오 하나로 돌아갑니다: 미션 바의 목표 칩, 매 순간 권장 액션 하나만 활성화, 그리고 스냅샷 기반 재생 컨트롤(→ 키만 연타해도 전체 스토리를 완주, ←로 되감기, R로 재시작). 라이트와 다크 모두 지원합니다: 기본은 시스템 설정을 따르고, 우측 상단 버튼으로 전환할 수 있습니다. 인쇄하거나 PDF로 저장하면 A4, 라이트 테마, 배경색 유지, 접힌 구간이 펼쳐진 상태로 나옵니다. 터미널 패널은 두 테마 모두에서 어둡게 유지됩니다.

```
/micro-world                          # 현재 변경에서 동작을 골라 시뮬 생성
/micro-world "api.ts의 재시도 로직"     # 설명한 동작을 시뮬로 생성
```

### `/visual-doc`: 내용을 온-브랜드 문서로

조사와 분석한 내용을 self-contained 인터랙티브 HTML 문서로 만듭니다: 리서치 보고서, 레포와 코드 분석, 개념 설명, 비교/평가, 디자인 정리 등. `/explain-diff`, `/micro-world`의 형제 스킬입니다 (디자인 토큰은 공유, 구조는 공유하지 않음). `/explain-diff`와 달리 **퀴즈도 이해 게이트도 없습니다**: 전달이 목적이지 검증이 아닙니다. 두 층 구조로 만듭니다: 잠금층(토큰, primitive, 말투)이 모든 문서를 한 가족으로 묶고, 생성층은 콘텐츠 유형과 규모에 맞춰 컴포넌트 팔레트(`components.html`)에서 골라 골격을 조립합니다. 팔레트에 없는 블록이 필요하면 **같은 토큰으로 새로 만듭니다** (팔레트는 완결된 목록이 아니라 예시집). 모든 문서가 지금 어디를 읽는지 보여줍니다. 옆에 떠 있는 목차 없이, 상단의 얇은 진행바, 머리 바로 아래 차례 하나, 상위 섹션마다 가로선과 번호 줄(`01 / 07`), 하위 섹션마다 왼쪽 막대와 `01.1`로 표시합니다 (번호는 제목 글자에 넣지 않습니다). 긴 문서는 분량에 맞게 슬림 챕터 페이저나 접이식 섹션을 더합니다. 라이트와 다크 모두 지원합니다: 기본은 시스템 설정을 따르고, 우측 상단 버튼으로 전환할 수 있습니다. 인쇄하거나 PDF로 저장하면 A4, 라이트 테마, 배경색 유지, 접힌 구간이 펼쳐진 상태로 나옵니다.

```
/visual-doc              # 현재 대화의 내용을 문서로
/visual-doc src/         # 특정 경로를 분석해 문서로
/visual-doc 42           # PR #42를 분석해 문서로
```

**다이어그램:** 흐름, 순서, 구조 그림은 문서 토큰을 그대로 쓰는 손으로 쓴 인라인 SVG로 그립니다. 라이트/다크 전환을 따르고 파일을 어디서 열어도 그려집니다. mermaid는 손으로 배치하기 어려운 큰 다이어그램용 대체 수단으로만 남습니다.

**출력:** 외부 의존성 없는(CDN, 웹폰트 금지) 단일 HTML 파일을 저장소 루트에 `visual-doc-<slug>.html`로 저장하고 절대경로를 안내합니다. 자동으로 열거나 커밋하지 않습니다.

### `/eli5`: 아무것도 모르는 사람에게 설명하기

**직접 그린 큰 SVG 그림이 설명을 맡고, 글은 그림 하나당 사실 위주의 짧은 문단**인 self-contained HTML 페이지를 만듭니다. `/explain-diff`, `/micro-world`, `/visual-doc`의 네 번째 형제 스킬입니다 (디자인 토큰은 공유, 구조는 공유하지 않음). 나머지와 갈리는 기준은 **독자**입니다: 이 스킬의 독자는 해당 도메인 밖에 있는 사람이고, **그림만 봐도 요지가 전달될 때만** 성공입니다. HTML을 쓰기 전에 페이지를 beat의 연속으로 스토리보드부터 짭니다: 문제 → 순진한 해법 → **함정** → 진짜 해법 → 대가 → 규칙. 이 중 함정 beat가 페이지의 핵심이며, 원자료에서 표 한 줄에 묻혀 있는 경우가 많아 일부러 파고들도록 되어 있습니다. 단순화는 **빼서** 하지 틀린 말로 하지 않으며, 이야기를 깔끔하게 끝내려고 대가 beat를 생략하지 않습니다. 그림은 기본적으로 구체적입니다: 상자는 실제 테이블, 엔드포인트, 플래그를 실제 이름으로 그리고, 부제는 데이터(단위 붙은 숫자, 식별자, 값 그대로)일 때만 붙이며, 설명과 조건과 파일 경로와 줄 번호는 그림 밖 해설로 내립니다. 세팅 여러 개를 비교한 주제는 대가 beat 앞에 결과 표 beat(세팅 표와 숫자만 든 결과 표, 행마다 최고 굵게, 둘째 밑줄, 없는 값은 빈칸)를 두어 모든 조합을 한 자리에서 비교할 수 있게 합니다. 모든 라벨은 그리기 전에 산술로 크기를 맞춥니다(글자당 폭 추정, 라벨에서 상자 크기 계산, 행 예산, SVG 첫 줄의 레이아웃 계획 주석). 그래서 렌더하지 않아도 글자가 겹치거나 테두리를 넘지 않습니다. 제목과 beat 소제목은 주제의 실제 이름이 들어간 사실 진술로 쓰고(개조식 가능), 비유, 번역투, 틀이 되는 표현(질문형 제목, `N축`, `~하는 법`, 단독 `A vs B`)은 제목에 넣지 않으며, 스토리보드를 처음부터 산출물 언어로 짜서 영어 제목을 옮기는 단계가 없습니다. 섹션마다 가로선으로 열고 번호를 제목과 한 줄에 그리며(`1. 제목`, 섹션 안의 beat는 `1-1. 제목`), 머리 끝에는 beat 전체의 차례가 있으며, 상단의 얇은 진행바가 스크롤에 따라 채워집니다. 페이지에는 푸터가 없고, 출처와 시점은 제목 위 한 줄로만 표시하며, 근거가 된 파일 경로는 터미널 보고로 전달합니다.

```
/eli5 DNS는 어떻게 동작하나   # 주제 설명
/eli5 42                     # PR #42를 비전공자 기준으로 설명
/eli5 src/auth/              # 특정 경로가 하는 일 설명
/eli5                        # 현재 대화의 주제를 설명
/eli5 42 --code              # 배지가 붙은 상자가 가리키는 호출이나 조건 한 줄도 카드로 인용
/eli5 42 --no-code           # 근거 카드 없이 해설만
```

**조작 요소는 필요할 때만:** 값을 움직여야 요점이 보이는 주제(결과가 여러 값에 걸쳐 달라지거나, 동작이 뒤집히는 경계가 요점)에 한해 슬라이더나 스위치가 달린 그림을 페이지당 하나 넣습니다. 단순한 전/후 비교는 두 줄짜리 정적 그림으로 그립니다.

**구조:** 비트마다 번호 배지가 붙은 그림 한 장, 배지마다 한 줄인 해설 목록, 배지로 시작하는 마무리 한 줄로 이루어집니다. 형광 배지는 맨 끝 정리 문장이 다시 말하는 줄에만 붙고 나머지는 테두리 배지입니다. 모든 그림은 같은 선 한 벌로 그리고, 그림 안에는 그린 것만 둡니다(읽는 데 필요한 조건은 패널 아래에 접어 둡니다). 배지는 해설이 상자 라벨로는 말할 수 없는 사실을 보탤 때만 붙이고, 해설 하나가 같은 모양의 상자 여럿을 말하면 점선 묶음 테두리 하나에 배지 하나를 붙이며, 그림 자체가 목록이면 배지를 두지 않습니다. 배지는 색을 싣지 않습니다(깨지는 것의 빨강은 그림 안의 칸과 선이 맡습니다). 번호는 자리를, 모양은 종류를 말합니다: 회색 사각은 해설만, 작은 터미널 창 모양은 아래에 코드 근거 카드가 있다는 뜻이고, 한 그림의 번호열은 하나입니다. 행 이름을 말하는 캡션 칩이 있는 행은 배지 없이 해설이 같은 칩으로 시작합니다. 제목은 명사로 끝나는 명사구이고 주장은 해설과 "그래서" 줄이 맡으며, 차례와 섹션 번호는 `1`, `1-1` 형식입니다. 근거 카드는 세 경우(있어야 할 줄이 없음, 문구 자체가 변경점, 상자가 가리키는 호출 한 줄)에만 넣고 머리에 그 상자의 배지를 다시 달아 번호가 그림 밖으로 늘어나지 않으며, 같은 자리의 변경은 전후 카드 두 장이 아니라 diff 카드 하나(빨강 `-`, 초록 `+`)로 보여줍니다. beat가 5개 이상이고 묶음이 있으면 차례가 두 단(묶음, 그 아래 beat)이 됩니다. 요청이 여러 시스템을 오가는 흐름은 시퀀스 그림(레인, 점선 반환, 홉마다 상태 코드)으로, 한 서버 안의 단계는 그 시스템 상자 안에 그립니다. 근거 카드와 전/후 비교는 좌우가 아니라 행으로 쌓아 각 줄이 컬럼 폭을 온전히 쓰고, 좌우 배치가 맞는지는 렌더된 페이지에서 측정해 정하며, 상태를 비교하는 그림은 행 앞에 짧은 상태 캡션을 붙일 수 있습니다.

**출력:** 외부 의존성 없는(CDN, 웹폰트 금지) 단일 HTML 파일을 저장소 루트에 `eli5-<slug>.html`로 저장하고 절대경로를 안내합니다. 자동으로 열거나 커밋하지 않습니다. 라이트와 다크 모두 지원합니다: 기본은 시스템 설정을 따르고, 우측 상단 버튼으로 전환할 수 있습니다. 인쇄하거나 PDF로 저장하면 A4, 라이트 테마, 배경색 유지, 접힌 구간이 펼쳐진 상태로 나옵니다.

## 언어 동작

모든 커맨드의 출력(커밋 메시지, PR 제목/본문, 이슈 제목/본문)은 프로젝트의 `AGENTS.md`(없으면 `CLAUDE.md`)에 설정된 언어로 작성됩니다. 설정이 없으면 사용자의 대화 언어를 따릅니다. 기술 용어는 원어 그대로 유지합니다.

## Convention 요약

| 항목 | 형식 | 예시 |
|------|------|------|
| Commit | `{type}: {설명}` (소문자) | `feat: 멀티턴 컨텍스트 유지 기능 추가` |
| Branch | `{type}/{kebab-case}` (영어) | `feat/multiturn-context-persistence` |
| PR 제목 | `{type}: {설명}` (소문자, 커밋과 같음) | `feat: 멀티턴 컨텍스트 유지 기능 추가` |
| Issue 제목 | `{설명}` (type prefix 없음) | `E2E 실험에서 non-default retrieval index snapshot 지원` |
| Release PR | `release: dev → main 통합 (vX.Y.Z)` | `release: dev → main 통합 (v0.4.1)` |

## CLAUDE.md 연동

글로벌 `~/.claude/CLAUDE.md`에 아래 내용을 추가하면 convention을 참조할 수 있습니다:

```markdown
## Git Conventions
- Commit: `{type}: {description}` (소문자 prefix: feat, fix, refactor, style, docs, test, perf, chore, hotfix)
- Branch: `{type}/{english-kebab-case}` (feat/, fix/, refactor/, docs/, hotfix/)
- PR title: `{type}: {description}` (커밋과 같은 소문자 prefix. 저장소에 자체 PR 제목 규칙이 있으면 그것을 따름)
- Release PR: `release: dev → main 통합 (vX.Y.Z)`
- `/commit`, `/pr`, `/pr release`, `/issue`, `/review-reply`, `/code-review`, `/handoff`, `/explain-diff`, `/micro-world`, `/visual-doc`, `/eli5` 커맨드로 전체 워크플로우 실행
```

## Label 시스템

`/pr`과 `/issue`는 통일된 label 체계를 공유합니다. Label은 최초 사용 시 자동 생성되며, 이미 존재하면 그대로 유지됩니다.

<details>
<summary>Label 목록</summary>

| Label | Color | 출처 |
|-------|-------|------|
| `bug` | 🔴 `d73a4a` | GitHub 기본 |
| `feature` | 🔵 `0075ca` | GitHub 기본 |
| `enhancement` | 🩵 `a2eeef` | GitHub 기본 |
| `docs` | 🟣 `5319e7` | GitHub 기본 |
| `chore` | 🟡 `e4e669` | 표준 |
| `refactor` | 🟪 `d4c5f9` | 표준 |
| `style` | 🩵 `c5def5` | 표준 |
| `test` | 🟢 `bfd4f2` | 표준 |
| `perf` | 🟠 `f9d0c4` | 표준 |
| `hotfix` | 🔴 `b60205` | 표준 |
| `release` | 🔵 `1d76db` | 표준 |
| `critical` | 🔴 `b60205` | 우선순위 |
| `high` | 🟠 `d93f0b` | 우선순위 |
| `medium` | 🟡 `fbca04` | 우선순위 |
| `low` | 🟢 `0e8a16` | 우선순위 |

- **Namespace 접두사 없음**: 깔끔하고 간결한 이름 (`type: bug` 대신 `bug`)
- **GitHub 표준 색상**: GitHub 기본 palette과 동일한 색상 사용
- **충돌 안전**: `gh label create ... 2>/dev/null || true` (없으면 생성, 있으면 스킵)

</details>

## 라이선스

MIT
