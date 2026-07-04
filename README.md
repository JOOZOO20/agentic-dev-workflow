# Agentic Dev Workflow — 1인 개발을 팀 규모 산출로 확장하는 운영 체계

> **In English (summary):** This repository is a case study of how a single developer can operate a
> team-sized delivery pipeline using Claude Code as an agentic AI development platform. It documents a
> reusable methodology — layered context engineering, parallel git-worktree agent tracks,
> commit-time quality gates (runtime verification + multi-angle code review), and diagnosis-to-DoD
> planning documents — extracted from building a real, commercial-grade application solo
> (backend + mobile app + admin + CI/CD). No product code is included; only the workflow structure and
> the templates needed to reproduce it.

---

## 이 레포는 무엇인가

혼자서 상용 수준의 서비스 하나를 백엔드·앱·어드민·CI/CD까지 단독으로 만들 때, "손이 부족해서 못 한다"는 말은 대개 사실이 아니다. 부족한 것은 손이 아니라 **여러 갈래의 작업을 동시에·일관된 품질로 굴리는 운영 체계**다.

이 레포는 실제 상용 프로젝트에 적용 중인 **Claude Code 기반 Agentic AI 개발 워크플로우**를 일반화한 케이스 스터디다. 특정 서비스의 코드나 도메인 지식은 담지 않는다. 대신, 1인 개발자가 스스로를 "감독(오케스트레이터)"의 자리에 두고 AI 에이전트를 병렬로 운영해 **팀 규모의 산출**을 내는 방법을 구조와 템플릿으로 정리했다.

핵심 주장은 하나다. **AI 에이전트를 "도구"가 아니라 "운영 대상"으로 다룰 때 비로소 규모가 나온다.** 그 운영을 가능케 하는 4개의 축을 문서로 나눴다.

## 4개의 축

| # | 축 | 한 줄 요약 |
|---|---|---|
| 01 | [컨텍스트 엔지니어링](docs/01-context-engineering.md) | 레포 루트 컨텍스트 → 도메인 규칙 위임 → 장기 메모리로 이어지는 3계층 설계 |
| 02 | [병렬 워크트리](docs/02-parallel-worktrees.md) | git worktree로 기능 트랙마다 독립 에이전트를 붙여 동시에 굴리는 패턴과 실전 함정 |
| 03 | [품질 게이트](docs/03-quality-gates.md) | 커밋 전 "실동작 검증 + 다각도 코드리뷰"를 피드백 0까지 반복하는 게이트, 이슈→PR→커밋 구조 |
| 04 | [계획 문서](docs/04-planning-docs.md) | 진단 요약표 → Work Package/DoD → 핸드오프로 이어지는 문서 양식 |

## 재사용 템플릿

곧바로 자기 프로젝트에 복사해 쓸 수 있는 형태로 제공한다.

- [`templates/CLAUDE.md.template`](templates/CLAUDE.md.template) — 레포 루트 컨텍스트 파일 골격
- [`templates/plan-doc.template.md`](templates/plan-doc.template.md) — 진단표→WP→DoD 계획 문서 양식
- [`templates/handoff-doc.template.md`](templates/handoff-doc.template.md) — 다른 세션/사람에게 넘기는 핸드오프 문서 양식

## 운영 원칙 (요약)

이 체계 전체를 관통하는 세 가지 원칙:

1. **설계는 사람이, 산출은 에이전트가.** 아키텍처·방향 결정은 오케스트레이터(사람)가 직접 진다. 에이전트에는 장문 문서화·UI 제작 같은 **산출물 작업**을 위임하되, 위임 시 최상위 모델로 최대 엄밀도를 요구한다.
2. **커밋 전 품질 게이트를 통과하지 못한 코드는 나가지 않는다.** "테스트가 통과했다"가 아니라 "실제로 동작하는 것을 관찰했다"가 기준이다.
3. **큰 범위는 이슈로 먼저 선언하고, 그 아래에서 PR·커밋이 참조한다.** 이력 자체가 포트폴리오가 되도록 서술한다.

## 적용 규모 (익명화)

이 워크플로우는 실 상용 프로젝트 1개를 단독 구축하는 데 적용 중이다. 하나의 서비스를 **백엔드 + 모바일 앱 + 어드민 + CI/CD**까지 혼자 완성하는 과정에서, 기능 트랙 여러 개를 워크트리로 병렬 운영하고 각 트랙을 독립 에이전트가 진행하는 방식으로 운영했다. 구체적 서비스명·수치·코드는 이 공개 레포의 범위 밖이며, 여기 담긴 것은 **재현 가능한 방법론**뿐이다.

## 라이선스

[MIT](LICENSE).
