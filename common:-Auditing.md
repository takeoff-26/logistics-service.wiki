data 추적/감사를 위한 auditing 정책
---
모든 Entity에 적용될 추적이나 감사를 위해 생성, 수정, 삭제 일시나 행위자를 저장하는 요구사항에 따라 기존 모놀리틱에서는 global 패키지를 구성해 진행했더라면 이번 MSA에서는 공통 모듈에 설정 해야 했다.


---------
```java
@Getter
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class BaseEntity {

	@CreatedBy
	@Column(updatable = false)
	private Long createdBy;

	@CreatedDate
	@Column(updatable = false)
	private LocalDateTime createdAt;

	@LastModifiedBy
	private Long updatedBy;

	@LastModifiedDate
	private LocalDateTime updatedAt;

	private Long deletedBy;

	private LocalDateTime deletedAt;

	public void delete(Long deletedBy) {
		this.deletedAt = LocalDateTime.now();
		this.deletedBy = deletedBy;
	}
}
```
---

위와 같이 구성했으며, 이전 모놀리틱에서와 같은 구조를 가졌다.  
하지만 이전 모놀리틱에선 하나의 프로젝트에서 시큐리티가 전체적으로 적용이 되었다면 이번엔 시큐리티에 대한 의존성을 받지 않는다.  
그렇다면 시큐리티에서 제공해주던 SecurityContextHolder를 사용하지 못하게 되는 것이고 이를 대신 해줄 구현체가 필요하다. 

--- 
```java
package takeoff.logistics_service.msa.common.domain;

import java.util.Optional;
import org.springframework.data.domain.AuditorAware;
import org.springframework.stereotype.Component;
import org.springframework.web.context.request.RequestContextHolder;
import org.springframework.web.context.request.ServletRequestAttributes;

@Component
public class AuditorAwareImpl implements AuditorAware<Long> {

	private static final String USER_ID_HEADER = "X-User-Id";

	@Override
	public Optional<Long> getCurrentAuditor() {

		return Optional.ofNullable(RequestContextHolder.getRequestAttributes())
			.filter(ServletRequestAttributes.class::isInstance)
			.map(ServletRequestAttributes.class::cast)
			.map(ServletRequestAttributes::getRequest)
			.map(request -> request.getHeader(USER_ID_HEADER))
			.filter(userId -> !userId.isEmpty())
			.flatMap(this::parseUserId);
	}

	private Optional<Long> parseUserId(String userId) {
		try {
			return Optional.of(Long.parseLong(userId));
		} catch (NumberFormatException e) {
			return Optional.empty();
		}
	}
}
```
---
AuditorAware를 구현해서 RequestContextHolder를 통해 값을 가져오고 그 안에 Request와 헤더를 꺼내 검증하고 검증된 값이라면 각 필드에서 어노테이션을 통해 생성시, 수정시에 저장이 되게끔 구성했으며, 삭제는 별도의 내부 메서드를 구성해 진행하도록 했다.




