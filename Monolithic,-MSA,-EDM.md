# Monolithic 모놀리식
UI, Business, Data Access 계층을 하나의 프로젝트에 모두 구성하여 구현한 설계

### 장점 
- 소규모 서비스에서 개발, 테스트, 운영, 모니터링이 용이

### 단점  
- 대규모 서비스에서 조그만한 수정에도 전체 빌드가 필요 -> 빌드 시간 증가
- 수정과 무관한 모듈의 재배포 불가피, scale-out 에 불리함
- 특정 컴포넌트의 장애가 전체 시스템의 장애를 불러일으킬 수 있음

# MSA
어플리케이션 전체에서 필요한 기능들을 도메인 단위로 쪼개서 독립적으로 개발/배포가 가능한 서비스 화 한 설계
서비스 간에서는 REST API, 가벼운 protocol 이용하여 통신

도메인들을 각각 빌드하고 서로 필요한 정보들은 API를 통해서 교환하는게 특징

### 장점
- 각 서비스 독립적으로 개발, 테스트, 배포 하기에 scale-out에 용이하고 CI/CD 달성 가능
- 서비스 별로 각기 다른 언어와 DB를 사용할 수 있다.

### 단점
- 개발 복잡도와 통신 오버헤드 증가
- 통합테스트/ 모니터링이 어렵고 트랜잭션 전략에 추가적인 고민이 필요


# EDM
- Event Driven + MSA 
- 분산 시스템에서 비동기 통신 방식으로 이벤트를 발행/구독하는 아키텍쳐

### Event : 시스템의 내부나 외부에서 유발된 시스템 상태의 중요한 변화 또는 의미 있는 사건

### 통신 방식
1. 동기 통신 : (RESTful API를 비롯한) API를 통한 요청-응답 방식 (peer to peer)
2. 비동기 통신 : Event Channel(Message Broker, Kafka)를 통한 pub/sub 방식

### 특징
1. 비동기 통신 사용 - 각 Micro Service 간 느슨한 결합도(Loosely Coupled) 유지 가능
2. EDM에서 발생한 이벤트는 이벤트 스토어에 저장(이벤트 로그)
3. Transaction Management: Retry, Rollback -> Eventual Consistency 