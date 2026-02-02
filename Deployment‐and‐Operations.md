## Deployment & Operations

### 운영을 대하는 우리의 태도

우리 팀은 배포와 운영을  
“특별한 이벤트”가 아니라  
**일상적인 작업**으로 만들고자 했습니다.

---

### 배포 전략

- Docker Image 기반 배포
- ECS Rolling Update 사용
- 무중단 배포를 기본 원칙으로 유지

---

### 배포 흐름 요약

1. Git Push
2. Docker Build & Push
3. ECS Service Update
4. 헬스 체크 확인
5. 로그 모니터링

---

### 장애 대응 기준

- 로그부터 확인한다
- 영향 범위를 먼저 파악한다
- 필요하면 즉시 이전 버전으로 롤백한다

---

