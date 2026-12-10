# PR 제목을 커밋과 같은 소문자 형식으로

- 날짜: 2026-12-10
- 적용 범위: `/pr` (Individual PR, Release PR), README, README.ko
- 상태: 확정

## 배경

`/pr`은 PR 제목의 type을 대문자로 시작하게 했다(`Feat:`, `Fix:`, `Release:`). 커밋 메시지는 소문자(`feat:`)라서 같은 변경의 커밋과 PR 제목이 서로 다른 모양이었다.

이 형식은 표준이 아니다. Conventional Commits 1.0은 type의 대소문자를 구분하지 말라고 하고, 실제로 쓰이는 도구와 저장소(commitlint의 `config-conventional`, semantic-release 계열)는 소문자가 기본이다. 외부 저장소에 PR을 낼 때는 그 저장소가 `fix(scope): ...` 같은 소문자 제목을 요구하는 경우가 많고, `/pr`의 대문자 규칙과 이를 검사하는 하네스 훅 때문에 PR 생성이 막혔다.

## 결정

- PR 제목은 커밋과 같은 형식으로 쓴다: `{type}: {description}` 또는 `{type}({scope}): {description}`, type은 소문자.
- Release PR 제목도 `release: {default-base} → {release-base} 통합 (vX.Y.Z)`로 쓴다.
- 라벨은 소문자 type에 연결한다(`fix` → `bug` 등). 라벨 이름과 색은 그대로다.
- 대상 저장소가 PR 제목 형식을 문서로 정해 두었으면(CONTRIBUTING.md, AGENTS.md, PR 템플릿) 그 형식과 언어를 따른다.

## 검토한 대안

- 대문자 유지, 외부 저장소만 예외: 예외 조건을 스킬과 훅 양쪽에서 판단해야 하고, 커밋과 PR 제목이 다른 문제는 남는다.
- 대소문자 모두 허용, 스킬 출력은 대문자 유지: 표준이 아닌 형식을 계속 만들어 낸다.

## 결과

- 이미 만든 PR 제목은 바꾸지 않는다. semver 판단은 예전 제목(`Feat:`)도 새 기능으로 읽는다.
- 하네스의 `enforce-git-claw` 훅은 type을 대소문자 구분 없이 검사하도록 바꾼다(chanmuzi-agent-harness). 그래야 플러그인 캐시가 아직 옛 스킬일 때 만든 `Fix:` 제목도 막히지 않는다.
