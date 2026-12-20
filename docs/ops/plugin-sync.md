# main push 후 동기화와 스킬 cleanup

> 이 문서는 `AGENTS.md`의 작업별 문서 표에서 연결된다. main에 push한 뒤, 또는 스킬을 rename하거나 제거할 때 읽는다.

- main push 후 Claude Code 플러그인 동기화 (anthropics/claude-code#42983 해결 시 제거):
  1. `git -C "${CLAUDE_CONFIG_DIR:-$HOME/.claude}/plugins/marketplaces/git-claw" pull`: marketplace 최신화
  2. 이 세션에서 `/reload-plugins` 실행: 최신 cache 생성
  3. `installed_plugins.json`(`${CLAUDE_CONFIG_DIR:-$HOME/.claude}/plugins/installed_plugins.json`)의 git-claw `installPath`를 새 cache 경로로 업데이트. git-claw 항목이 여러 개면(user 범위, project 범위) **전부** 바꾼다. 하나만 바꾸고 4번을 실행하면 나머지 항목이 가리키는 cache가 지워진다 (2026-11-11 실제 사고). `/reload-plugins`는 항목을 바꾸지 않을 수 있다. user 범위 항목만 바꾸고 project 범위 항목은 그대로 둔 경우(2026-11-13)도, 두 항목 모두 그대로 둔 경우(2026-11-26)도 있었다. reload 뒤에 모든 항목을 확인하고, 옛 cache를 가리키는 항목은 직접 바꾼다
     - 새로 시작하는 다른 프로젝트 세션은 수정된 `installPath`를 자동으로 사용
     - 이미 실행 중인 다른 프로젝트 세션은 자동 반영되지 않으므로 `/reload-plugins` 실행 또는 세션 재시작 필요
  ```bash
  # 새 cache 경로 확인 (reload 직후에는 방금 생긴 디렉토리가 mtime 최신이다)
  PLUG=${CLAUDE_CONFIG_DIR:-$HOME/.claude}/plugins
  ls -td "$PLUG"/cache/git-claw/git-claw/*/ | head -1
  # $PLUG/installed_plugins.json 에서 git-claw의 installPath를 모두 위 경로로 수정
  grep -c '"installPath": *"[^"]*/cache/git-claw/' "$PLUG/installed_plugins.json"   # 항목 수 확인
  ```
  4. 오래된 cache 정리: **반드시 installPath 갱신(3번) 후에** 실행한다. `/reload-plugins`마다 새 hash 디렉토리가 생겨 구버전 cache가 누적되며, 다른 도구가 stale 경로를 참조하면 outdated 경고의 원인이 된다. 모든 git-claw 항목의 installPath 디렉토리와 `.in_use/{pid}`에 살아 있는 pid가 있는 디렉토리(다른 세션이 로드 중)는 남긴다:
  ```bash
  PLUG=${CLAUDE_CONFIG_DIR:-$HOME/.claude}/plugins
  # 같은 cache가 ~/.claude/... 와 ~/.claude-upstage/... 처럼 다른 경로로 적힐 수 있어(plugins가 symlink일 때) 글자가 아니라 실제 경로로 비교한다
  # 살아 있는 pid는 kill -0으로 확인한다. macOS에는 /proc이 없어 [ -d /proc/$p ] 검사는 늘 거짓이 되고, 다른 세션이 쓰는 cache까지 지운다 (2026-11-26 발견)
  KEEP=$(grep -o '"installPath": *"[^"]*/cache/git-claw/[^"]*"' "$PLUG/installed_plugins.json" | cut -d'"' -f4 | while read -r p; do (cd "$p" 2>/dev/null && pwd -P); done)   # 항목이 여러 개면(user, project 범위) 전부. 없는 경로는 빠진다
  [ -n "$KEEP" ] && for d in "$PLUG"/cache/git-claw/git-claw/*/; do
    echo "$KEEP" | grep -qxF "$(cd "$d" && pwd -P)" && continue
    live=$(for f in "$d".in_use/*; do p=$(basename "$f"); kill -0 "$p" 2>/dev/null && echo "$p"; done 2>/dev/null)
    [ -n "$live" ] && { echo "skip $d (세션 사용 중: $(echo $live))"; continue; }
    rm -rf "$d"
  done
  ```
- main push 후 Codex 동기화 (**`npx skills update` 사용 금지: 직접 복사**):
  - `npx skills`는 자동 갱신되지 않고, update 계열 명령이 install 형태를 universal(`~/.agents/skills`)로 바꿔놓는 경우가 있다. 그렇게 되면 Claude Code에 plugin install과 symlink가 동시에 잡혀 **동일 skill이 중복 노출된다** (2026-04-25 실제 사고). `docs/ops/skills-cli.md` 참조.
  - harness가 관리하지 않는 환경의 Codex install은 **Codex 전용**(`~/.codex/skills`)이다. 이 형태를 유지하려면 marketplace에서 직접 복사하고 `.installed-ref`를 수동 기록한다.
  - Codex CLI는 세션 시작 시 skill 목록을 캐싱하므로 동기화 후 **세션 재시작** 필요.
  - **사본이 `~/.agents/skills`에 있고 `.harness-repo` 파일이 있는 환경**(`chanmuzi-agent-harness`가 관리, 2026-12부터)에서는 아래 2번의 직접 복사를 하지 않는다. 그 사본은 일반 Codex와 Orca 계정이 같이 읽는 한 곳이라 `~/.codex/skills`에 복사하면 같은 스킬이 두 군데 생긴다. 아래 1번으로 `.installed-ref`가 어디 있는지 먼저 확인하고, `[universal]`로 나오면서 `.harness-repo`가 있으면 harness의 스크립트로 갱신한다 (2026-12-21, 이 문서대로 복사하기 전에 발견):
  ```bash
  H=$CHANMUZI_AGENT_HARNESS_HOME
  ENTRY=$(jq -c '.[] | select(.repo=="chanmuzi/git-claw")' "$H/codex/external-skills.json")
  python3 "$H/codex/scripts/git-claw-skills.py" "$ENTRY" --sha "$(git -C "$MKT" rev-parse HEAD)"   # MKT는 아래 2번의 marketplace 경로. 설치와 보정을 같이 한다
  python3 "$H/codex/scripts/git-claw-skills.py" "$ENTRY" --check                                  # 스킬마다 OK가 나와야 한다
  ```
  `.harness-repo`가 없는 `~/.agents/skills` 사본은 `npx skills`가 만든 universal install이다. `docs/ops/skills-cli.md`의 복구 절차를 따른다.
  - Codex 사본을 고쳐 쓰는 환경(예: `chanmuzi-agent-harness`의 `normalize-git-claw.py`가 서명 문구를 Codex용으로 바꾼다)에서는 복사가 그 수정을 지운다. 아래 2번은 복사한 스킬마다 보정 스크립트를 다시 돌리고, 스크립트가 없는 환경에서는 그 줄을 건너뛴다 (2026-11-13, 2026-11-16에 보정이 지워져 harness `check.sh`가 실패했다).
  ```bash
  # 1. 동기화 상태 확인
  #    Codex 전용 install(~/.codex/skills) + universal install(~/.agents/skills) 모두 탐색
  #    .installed-ref가 있는 디렉터리만 골라내 stale/누락 폴더와 install scope를 함께 노출
  for base in ~/.codex/skills ~/.agents/skills; do
    [ -d "$base" ] || continue
    scope=$([ "$base" = ~/.agents/skills ] && echo "universal" || echo "codex")
    for d in "$base"/*/; do
      [ -f "$d/.installed-ref" ] || continue
      printf "%-15s %s [%s]\n" "$(basename "$d"):" "$(cat "$d/.installed-ref")" "$scope"
    done
  done

  # 2. marketplace를 최신 main으로 pull 후 직접 복사 + .installed-ref 기록
  MKT=${CLAUDE_CONFIG_DIR:-$HOME/.claude}/plugins/marketplaces/git-claw
  git -C "$MKT" pull
  SHA=$(git -C "$MKT" rev-parse HEAD)
  SKILLS=(commit pr issue review-reply code-review handoff explain-diff micro-world visual-doc eli5)   # 배열로 둔다 (zsh는 문자열 변수를 낱말로 나누지 않는다)
  NORM="${CHANMUZI_AGENT_HARNESS_HOME:-}/codex/scripts/normalize-git-claw.py"   # Codex 사본 보정 스크립트. 없으면 건너뛴다
  for s in "${SKILLS[@]}"; do
    rm -rf ~/.codex/skills/$s
    cp -R "$MKT/skills/$s" ~/.codex/skills/$s
    if [ -f "$NORM" ]; then python3 "$NORM" ~/.codex/skills/$s; fi
    echo "$SHA" > ~/.codex/skills/$s/.installed-ref
  done

  # 3. 검증: 파일이 실제로 갱신됐는지(silent no-op 아닌지) + 보정이 남았는지 + universal 오염 없는지
  for s in "${SKILLS[@]}"; do diff -rq -x .installed-ref "$MKT/skills/$s" ~/.codex/skills/$s; done   # 보정이 없으면 아무것도 나오지 않는다. 보정이 있으면 보정된 파일만 나온다
  if [ -f "$NORM" ]; then for s in "${SKILLS[@]}"; do python3 "$NORM" ~/.codex/skills/$s --check || echo "보정 누락: $s"; done; fi
  ls "${CLAUDE_CONFIG_DIR:-$HOME/.claude}/skills/"   # git-claw skill이 보이면 universal install로 오염된 것
  ```
- 스킬 rename / 제거 시 stale 폴더 cleanup:
  - `npx skills` CLI는 rename, 제거를 추적하지 않아 옛 디렉터리(`~/.codex/skills/{old-name}/`)가 잔존한다. 사용자에게 동일 description의 skill이 두 개로 보이거나, 옛 이름으로 노출되는 문제가 발생함.
  - rename/제거 PR의 CHANGELOG 항목에 반드시 다음 cleanup 안내를 포함한다 (install 형태를 바꾸지 않는 직접 삭제를 우선한다):
    ```bash
    rm -rf ~/.codex/skills/{old-name}        # 권장
    npx skills remove {old-name} -g          # 대안. 단, 설치 scope과 일치해야 함
    ```
  - Claude Code plugin 쪽은 cache가 marketplace 트리를 그대로 미러링하므로 rename 시 자동 정리됨 (별도 cleanup 불필요).
