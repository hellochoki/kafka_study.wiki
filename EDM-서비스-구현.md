# Polyglot Persistence
* using multiple data storage technologies for varying data storage needs across an application or within smaller components of an application
* 참고 : https://en.wikipedia.org/wiki/Polyglot_persistence


# EDM 트랙잭션 처리
MSA 에서는 서비스 별로 DB를 가지고 있고, 각 Microservice 간 API로만 통신을 하기 떄문에
DBMS 에서 지원하는 ACID를 지원하기가 어려움


# SAGA pattern
- MSA의 각 로컬 트랜젝션을 순차적으로 진행시켜주는 패턴
- 각 서비스들은 자신의 트랜잭션을 성공적으로 마치면, 다음 서비스의 트랜잭션이 트리거 될 수 있도록 이벤트를 이벤트 채널에 Pub
- Eventual Consistency 만족 : 언젠가는 동기화가 되면, 모든 클라이언트가 동일한 데이터를 받아볼 수 있게 됩니다.
- 참고 : https://docs.microsoft.com/en-us/azure/architecture/reference-architectures/saga/saga

### 1. Choreography (코레오그래피) 방식
- 트랜젝션 실패 이벤트(rollback)를 퍼블리시 해서, 트랜젝션을 실행시켰던 역순으로 롤백을 시킨다.
- 서비스 간 이벤트 채널을 통해서 이벤트를 주고, 받는 방식으로 비동기 동작 방식 
- 해당 어플리케이션에서 rollback event 를 발행하지만, orchestrator가 rollback event 발행

### 2. Orchestration 방식
- 커맨드 방식으로 분산 트랜젝션을 관리하기 위한 오케스트레이터가 별도로 존재하고, 이 오케스트레이터가 모든 서비스 트랜젝션을 관리 가능.



