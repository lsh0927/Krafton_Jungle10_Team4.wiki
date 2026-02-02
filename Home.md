## SnapAgent Backend Wiki

본 Wiki는 SnapAgent 백엔드 시스템의 아키텍처, 인프라, 운영 방식과  
그 과정에서 내려진 주요 기술적 의사결정을 정리한 문서 공간이다.

### 프로젝트 개요
SnapAgent는 RAG 기반 AI 플랫폼 백엔드로,  
안정적인 트래픽 처리와 비용 효율적인 운영을 목표로 설계되었다.

ECS Fargate 기반의 컨테이너 아키텍처와  
비동기 이벤트 파이프라인을 통해 확장성, 신뢰성, 운영 편의성을 확보했다.

---

## 문서 구성 안내

### 🏗 Architecture
- [Architecture Overview](Architecture-Overview)
- [AWS Infrastructure](AWS-Infrastructure)
- [Data Flow & Async Processing](Data-Flow-and-Async)
- [Caching & Cost Optimization](Caching-and-Cost-Optimization)

### Operations
- [Deployment & Operations](Deployment-and-Operations)

### Design Decisions
- [Decision Log](Decision-Log)

---

## 이 문서의 목적
- 아키텍처 선택 배경의 명확한 기록
- 운영 및 장애 대응 기준 공유
- “왜 이렇게 설계했는가?”에 대한 근거 기록
