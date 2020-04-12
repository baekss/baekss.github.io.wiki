### 소개
백엔드와 프론트엔드가 결합된 Circuit Breaker 기능을 개발

### 개요
ApiGate를 통해 api서버에 데이터를 요청할 때 예외 상황(ex. api서버 address 오기입)으로 인해 Hystrix의 fallbackMethod를 호출하였으나 이 역시 문제가 있을시 프론트엔드에서 직접 api서버로 데이터 요청을 진행 
***
ApiGate -> 문제발생 -> fallbackMethod 가동(Hystrix) -> 문제발생 -> 프론트엔드 -> api서버(CORS적용)로 직접 요청 진행