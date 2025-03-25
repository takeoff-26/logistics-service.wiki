Postgres Lock Timeout
---

## 문제 인식
성능 테스트 중 DB에 부하가 많아 처리가 지연될 때 timeOut 에외가 발생하지 않는 점에서 인식

---
## 문제 테스트
타임아웃 제한 - 1000ms
트랜잭션 내 의도적으로 3000ms으로 설정해 확인

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
	@QueryHints({
		@QueryHint(name = "jakarta.persistence.lock.timeout", value = "1000"),
		@QueryHint(name = "org.hibernate.dialect.lock.timeout", value = "1000")
	})
	@Query("SELECT s FROM Stock s WHERE s.id = :id AND s.deletedAt is null")
	Optional<Stock> findByIdWithLock(@Param("id") StockId id);
	@Override
	@Transactional
	public void prepareStock(PrepareStockRequestDto requestDto) {
		try {
			getSortedStocks(requestDto.stocks())
				.forEach(stockItem ->
					getStockWithLock(stockItem.stockId()).decreaseStock(stockItem.quantity()));
			sleep(3000);
		} catch (InterruptedException e) {
			throw new RuntimeException(e);
		}
	}
```

```
Caused by: org.hibernate.PessimisticLockException: JDBC exception executing SQL [select s1_0.hub_id,s1_0.product_id,s1_0.created_at,s1_0.created_by,s1_0.deleted_at,s1_0.deleted_by,s1_0.quantity,s1_0.updated_at,s1_0.updated_by from p_stock s1_0 where (s1_0.hub_id,s1_0.product_id)=(?,?) and s1_0.deleted_at is null for update] [Timeout trying to lock table "P_STOCK"; SQL statement:
select s1_0.hub_id,s1_0.product_id,s1_0.created_at,s1_0.created_by,s1_0.deleted_at,s1_0.deleted_by,s1_0.quantity,s1_0.updated_at,s1_0.updated_by from p_stock s1_0 where (s1_0.hub_id,s1_0.product_id)=(?,?) and s1_0.deleted_at is null for update [50200-232]] [n/a]
	at org.hibernate.dialect.H2Dialect.lambda$buildSQLExceptionConversionDelegate$3(H2Dialect.java:771) ~[hibernate-core-6.6.8.Final.jar:6.6.8.Final]
	at org.hibernate.exception.internal.StandardSQLExceptionConverter.convert(StandardSQLExceptionConverter.java:58) ~[hibernate-core-6.6.8.Final.jar:6.6.8.Final]
```

![image](https://github.com/user-attachments/assets/63d6a06c-9cba-4a0f-9b99-61849ed8ebe0)

타임 아웃 예외사 발생하지 않았고 테스트 시간이 30초가 걸린 것을 확인.

---

## 문제 해결을 위한 접근
(https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html#locking-jpa-query-hints)

javax.persistence.lock.timeout이나 jakarta.persistence.lock.timeout 설정을 했더라도, 사용 중인 데이터베이스의 JDBC 드라이버가 이 기능을 지원하지 않으면 설정이 적용되지 않을 수 있다.  
예를 들어, MySQL, Oracle 등의 드라이버는 이 기능을 지원하지만, 일부 다른 드라이버는 지원하지 않을 수 있다.  

---

## 해결 방안
네이티브 쿼리를 aop로 적용해 해결

```java
@Inherited
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface LockTimeout {
	int timeout() default 3000;
}
```

## 1. 어노테이션 정의 후 acvice 정의

```java
public interface LockManager {

	void setLockTimeout(int timeout);
}
```

## 2.테스트 환경인 h2와 실제 db인 postgresql은 문법이 달라 interface로 정의

```java
h2 구현체
@Slf4j
@Profile("Test")
@Component
@RequiredArgsConstructor
public class H2LockManager implements LockManager {

	@Override
	public void setLockTimeout(int timeout) {
		log.info("테스트 환경에서는 락 타임아웃 설정이 무시됩니다: {}ms", timeout);
	}
}
postgres 구현체
@Profile("!Test")
@Component
@RequiredArgsConstructor
public class PostgresLockManager implements LockManager {

	private final EntityManager em;

	public void setLockTimeout(int timeout) {
		Query query = em.createNativeQuery("SET LOCAL lock_timeout = '" + timeout + "ms'");
		query.executeUpdate();
	}

}

```

## 3.Aspect 정의

```java
@Aspect 
@Component
@RequiredArgsConstructor
public class LockTimeoutAspect {

	private final LockManager lockManager;

	@Before("@annotation(takeoff.logistics_service.msa.product.stock.infrastructure.persistence"
		+ ".aspect.LockTimeout)")
	public void beforeLockTimeout(JoinPoint joinPoint) {
		MethodSignature signature = (MethodSignature) joinPoint.getSignature();
		LockTimeout annotation = signature.getMethod().getAnnotation(LockTimeout.class);
		lockManager.setLockTimeout(annotation.timeout());
	}
}
```

## 4.실행할 메서드에 어노테이션 추가

```java
	@LockTimeout(timeout = 1000)
	@Lock(LockModeType.PESSIMISTIC_WRITE)
	@Query("SELECT s FROM Stock s WHERE s.id = :id AND s.deletedAt is null")
	Optional<Stock> findByIdWithLock(@Param("id") StockId id);
```

## 5. 해결 결과

findByIdWithLock 메서드가 호출되면, @LockTimeout 어노테이션 때문에 AOP가 동작함  
AOP는 LockTimeoutAspect의 beforeLockTimeout 메서드를 실행함  
이 메서드는 LockManager.setLockTimeout()을 호출함  
PostgreSQL 환경에서는 PostgresLockManager의 구현이 사용되고,  
 이 구현은 em.createNativeQuery("SET LOCAL lock_timeout = '1000ms'")를 실행함  
그 후에 실제 쿼리(@Query("SELECT s FROM Stock s WHERE s.id = :id AND s.deletedAt is null"))가 실행되는데, 이 쿼리는 @Lock(LockModeType.PESSIMISTIC_WRITE) 때문에 for update 또는 for no key update 구문이 추가됨
