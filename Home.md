## SnapAgent Backend Wiki

이 공간은 SnapAgent 백엔드 시스템을 개발하면서  
**우리 팀이 어떤 문제를 마주했고,  
어떤 고민을 거쳐 지금의 구조에 도달했는지**를 정리한 Wiki입니다.

단순한 기술 스택 정리가 아니라,  
설계와 운영 과정에서의 판단과 선택을 기록하는 것을 목표로 합니다.

---

## 우리가 만들고자 한 것

SnapAgent는 RAG 기반 AI 플랫폼 백엔드로,  
**실제 서비스 환경에서 안정적으로 운영될 수 있는 구조**를 목표로 설계되었습니다.

개발 과정에서 우리 팀은 다음 질문을 계속해서 던졌습니다.

- 트래픽이 늘어나도 운영 부담이 급격히 증가하지 않는가?
- 장애가 발생했을 때, 영향 범위를 최소화할 수 있는가?
- 비용이 예측 불가능하게 튀지 않는 구조인가?
- 지금 팀 규모로 감당 가능한 복잡도인가?

이 질문들에 대한 답을 하나씩 찾아가며  
현재의 아키텍처와 운영 방식이 만들어졌습니다.

---

## 문서 구성과 읽는 순서

이 Wiki는 **“무엇을 썼는지”보다 “왜 그렇게 했는지”를 이해할 수 있도록** 구성되어 있습니다.  
아래 순서로 읽는 것을 권장합니다.

### 1️⃣ Architecture Overview
서비스 전체 구조와 주요 컴포넌트의 역할을 설명합니다.  
SnapAgent 백엔드가 어떤 흐름으로 동작하는지 한 눈에 볼 수 있습니다.

- [Architecture Overview](Architecture-Overview)

---

### 2️⃣ Infrastructure & Runtime
왜 ECS Fargate를 선택했고,  
어떤 기준으로 네트워크와 보안을 구성했는지를 다룹니다.

- [AWS Infrastructure](AWS-Infrastructure)

---

### 3️⃣ Request & Data Flow
사용자 요청이 들어와서 처리되고,  
비동기 작업이 어떻게 분리되어 동작하는지를 설명합니다.

- [Data Flow & Async Processing](Data-Flow-and-Async)

---

### 4️⃣ Cost & Performance Optimization
운영 과정에서 가장 큰 고민이었던  
**비용과 성능을 어떻게 균형 있게 가져갔는지**를 정리합니다.

- [Caching & Cost Optimization](Caching-and-Cost-Optimization)

---

### 5️⃣ Deployment & Operations
실제 배포와 운영 과정에서  
어떤 기준으로 무중단 배포와 장애 대응을 진행했는지를 다룹니다.

- [Deployment & Operations](Deployment-and-Operations)

---

### 6️⃣ Design Decisions (Decision Log)
위의 모든 선택이 **어떤 고민과 판단 끝에 내려졌는지**를  
스토리 형태로 정리한 문서입니다.

이 Wiki의 핵심 문서이며,  
SnapAgent 백엔드 설계의 맥락을 가장 잘 설명합니다.

- [Decision Log](Decision-Log)

---

## 이 Wiki를 통해 전달하고 싶은 것

이 문서들은  
“정답 아키텍처”를 설명하기 위한 것이 아닙니다.

당시의 제약 조건과 팀 상황 속에서  
**왜 이 선택이 최선이라고 판단했는지**,  
그리고 그 선택이 어떤 결과를 가져왔는지를 공유하기 위한 기록입니다.

이 Wiki는:
- 신규 팀원이 빠르게 맥락을 이해하기 위한 자료이고
- 설계 변경 시 다시 돌아와 기준을 점검하는 기준점이며
- 우리 팀이 어떤 방식으로 문제를 해결했는지를 보여주는 기록입니다.
