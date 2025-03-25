```
├── infrastructure  ✅ (인프라 계층: DB, Kafka, Config)
│    ├── config
│    │    ├── KafkaConsumerConfig.java
│    │    ├── KafkaProducerConfig.java
│    │    ├── DatabaseConfig.java
│    ├── messaging
│    │    ├── OrderEventKafkaProducer.java ✅ Kafka Producer  ([DIP](https://github.com/1b2861c68fb180cc9a72d85aaaf2f4ba?pvs=25#1b2861c68fb180288fbaeea14e0717d5))
│    │    ├── OrderEventKafkaListener.java ✅ Kafka Listener
│    ├── persistence
│    │    ├── JpaOrderRepository.java ✅ JPA Repository (DB 연결)
├── application  ✅ (서비스 계층: Use Case, 트랜잭션 관리)
│    ├── service
│    │    ├── OrderService.java ✅ Order 생성, 상태 관리
│    │    ├── OrderEventProducer.java ✅ 이벤트 프로듀서 (interface)
│    ├── dto
│    │    ├── OrderRequestDto.java ✅ 요청 DTO
│    │    ├── OrderResponseDto.java ✅ 응답 DTO
├── domain  ✅ (도메인 계층: 비즈니스 로직, 도메인 모델)
│    ├── model (entity + vo)
│    │    ├── Order.java
│    │    ├── OrderStatus.java
│    ├── repository
│    │    ├── OrderRepository.java ✅ 도메인 레포지토리 (Interface)
├── presentation  ✅ (프리젠테이션 계층: REST API, DTO)
│    ├── controller
│    │    ├── OrderController.java ✅ API 엔드포인트
│    ├── dto
│    │    ├── [필요한 경우 생성, 표현 계층 목적의 DTO가 필요한 경우]
```