# AI 에이전트 회사 사례 조사

- 작성일: 2026-12-14
- 목적: 업무를 받으면 팀별로 나눠 처리하는 범용 "AI 에이전트 회사"를 만들기 전에 기존 사례와 구현 패턴을 비교한다.
- 범위: 사례 조사와 방향 추천까지. 아키텍처 청사진과 로컬 하네스(`goal.md` 등)는 아직 만들지 않았다.
- 사용자 결정: 구현 형태보다 사례 조사를 먼저 한다. 회사 업무는 범용(CEO가 업무를 받아 팀에 분배)으로 한다.

## 1. 회사 시뮬레이션형: ChatDev, MetaGPT

- 에이전트에 CEO, CTO, CPO, 프로그래머, 리뷰어, 테스터, 디자이너 같은 직함을 주고, 정해진 단계(기획 → 설계 → 코딩 → 테스트)에서 서로 대화하며 결과물을 만든다.
- ChatDev 2.0(DevAll, 2026-01 공개)은 소프트웨어 개발 전용에서 벗어나 설정만으로 멀티 에이전트 시스템을 구성하는 범용 플랫폼으로 바뀌었다. v1.x는 `chatdev1.0` 브랜치로 옮겨졌다.
- MetaGPT는 사람의 업무 절차(SOP)를 구조화된 멀티 에이전트 협업으로 형식화한다. AgileCoder 같은 변형은 스크럼/스프린트 구조를 쓴다.
- 장점: 역할과 흐름이 직관적이라 이해하기 쉽다.
- 한계: 단계가 고정돼 있어 범용 업무를 상황에 맞게 나누는 데는 약하다.
- 주의: 3자 요약에 나오는 ChatDev와 MetaGPT 성능 비교 수치는 사본마다 달라 확인하지 못했다.

## 2. 회사 운영 플랫폼형: Paperclip

- Node.js 서버와 React UI로 에이전트를 조직도, 보고 라인, 예산, 목표, 거버넌스, 티켓이 있는 "회사"로 운영한다.
- 에이전트는 정해진 주기(heartbeat)나 이벤트(업무 배정, @멘션)가 있을 때 깨어나 일한다. 비용은 월 예산으로 통제한다.
- Claude, Codex, Cursor 같은 기존 도구를 어댑터로 직원처럼 붙인다. MIT 라이선스이고 자체 호스팅한다.
- 범용 업무 분배라는 목표에 가장 가깝다.
- 주의: 공식 저장소는 `github.com/paperclipai/paperclip`으로 보이며, 검색에 나온 다른 저장소는 포크나 미러다. 설치 전에 공식 경로를 확인해야 한다.

## 3. 직접 구현 패턴형: 오케스트레이터-워커(계층형 팀)

- 총괄 에이전트가 일을 쪼개 전문 에이전트에게 맡기고 결과를 합친다. 여러 단으로 쌓으면 CEO → 팀장 → 팀원 구조가 된다.
- 프레임워크 비교(2차 자료 기준이라 공식 문서로 다시 확인해야 함):
  - Claude Agent SDK: 서브에이전트가 각자 독립된 컨텍스트에서 일하고 최종 메시지만 부모에게 돌려준다. 감독자/팬아웃(한 단계 위임)에 강하고, 토론이나 스웜 패턴은 직접 구현해야 한다. Claude 모델에 묶인다.
  - LangGraph: 다섯 가지 조정 패턴을 모두 지원하며 흐름을 세밀하게 통제할 수 있다.
  - CrewAI: `Process.hierarchical`과 `manager_llm`으로 매니저가 이끄는 역할 기반 팀을 빠르게 만들 수 있다. 오래 유지되는 체크포인트가 약하다는 지적이 있다.

## 비교 요약

| 구분 | 대표 사례 | 범용 업무 분배 | 학습 가치 | 바로 쓰기 |
| --- | --- | --- | --- | --- |
| 회사 시뮬레이션형 | ChatDev, MetaGPT | 약함(고정 흐름) | 중간 | 쉬움 |
| 회사 운영 플랫폼형 | Paperclip | 강함 | 낮음(내부 구조는 가려짐) | 쉬움 |
| 직접 구현 패턴형 | Agent SDK, LangGraph, CrewAI | 직접 설계 | 높음 | 구현 필요 |

## 추천 방향

1. 먼저 Paperclip을 설치해 돌려 보고 "AI 회사" 운영 감각(조직도, 티켓, 예산)을 익힌다.
2. 직접 만드는 버전은 Claude Agent SDK로 오케스트레이터-워커 구조를 작게 시작한다.
   - CEO 에이전트: 들어온 업무를 분류해 담당 팀을 고른다.
   - 팀장 에이전트 2~3개(예: 리서치팀, 개발팀, 콘텐츠팀): 업무를 쪼개 팀원에게 맡긴다.
   - CEO가 결과를 검수하고 합쳐서 보고한다.
   - 처음부터 업무 기록(티켓 로그)과 비용 한도를 넣는다. Paperclip의 좋은 부분을 가져오는 것이다.
3. 이 저장소에는 이미 `product-planner`, `backend-developer`, `frontend-developer`, `reviewer`, `product-tester` 같은 역할 에이전트가 있어서, 팀원 역할 정의의 참고 자료로 쓸 수 있다.

## 다음 단계

- `project-rules.md`에 따라 아키텍처 청사진(팀 구성, 기술 스택, 실행 환경, 데이터 저장, 검증 방법)을 먼저 정하고, 그 뒤에 `local/ai-company/` 로컬 하네스를 만든다.
- 청사진 전에 정할 것: 구현 형태(Agent SDK 독립 앱 / Claude Code 안에서 구성), 첫 팀 구성, 실행 방식(CLI / 웹 UI / 스케줄), 비용 한도.

## 출처

- [ChatDev GitHub](https://github.com/OpenBMB/ChatDev)
- [ChatDev 2.0 README](https://raw.githubusercontent.com/OpenBMB/ChatDev/HEAD/README.md)
- [ChatDev 논문 (arXiv 2307.07924)](https://arxiv.org/pdf/2307.07924)
- [IBM: What is ChatDev](https://www.ibm.com/topics/chatdev)
- [Paperclip GitHub 조직](https://github.com/paperclipai/)
- [Better Stack: Paperclip 멀티 에이전트 가이드](https://betterstack.com/community/guides/ai/paperclip-multi-agent/)
- [Claude: Multi-agent coordination patterns](https://claude.com/blog/multi-agent-coordination-patterns)
- [Arize: Orchestrator-Worker 프레임워크 비교](https://arize.com/blog/orchestrator-worker-agents-a-practical-comparison-of-common-agent-frameworks/)
- [Claude Code subagents vs LangGraph vs CrewAI vs AutoGen 2026](https://dev.to/dibi8/claude-code-subagents-vs-langgraph-vs-crewai-vs-autogen-2026-when-to-graduate-to-a-standalone-3ia2)
