# IROVEN 데이터베이스 설계 표준

IROVEN 백엔드 팀의 DB 설계, Flyway, JPA Entity, QueryDSL, 트랜잭션 관리 표준입니다.
헥사고날 모듈 구조에서 **각 요소가 어느 모듈에 위치하는지** 가 중요합니다.

## 모듈별 위치

| 요소 | 모듈 | 경로 |
|------|------|------|
| JPA Entity | `{svc}-domain` | `domain/{aggregate}/entity/` |
| Repository **인터페이스** | `{svc}-domain` | `domain/{aggregate}/repository/` |
| Repository **Custom 인터페이스** | `{svc}-domain` | 같은 위치 (`*RepositoryCustom.java`) |
| RepositoryImpl (QueryDSL) | `{svc}-infra` | `domain/{aggregate}/repository/` |
| Flyway Migration | `{svc}-core` | `src/main/resources/db/migration/` |
| BaseTimeEntity | `{svc}-domain` | `domain/common/entity/` |
| JpaConfig (Auditing, QueryDSL) | `{svc}-infra` | `config/` |

**원칙:**
- 엔티티/레포 인터페이스는 **도메인 모델**이므로 `-domain` 모듈
- QueryDSL 구현체는 `JPAQueryFactory` 의존이 있어 인프라 관심사 → `-infra` 모듈
- Migration SQL은 Flyway 런타임이 core 에 있는 yml 을 보므로 `-core` 에 위치

## Flyway 마이그레이션

### 파일 네이밍

```
V{YYYYMMDD}_{순번}__{설명}.sql
```

예시:
```
V20260302_1__create_file_info_table.sql
V20260302_2__add_audit_columns_to_file_info.sql
V20260415_1__add_pg_type_for_multi_pg.sql
```

**금지**: 이미 배포된 마이그레이션 파일 수정. 컬럼 변경이 필요하면 새 파일로 ALTER.

### SQL 작성 규칙

```sql
CREATE TABLE file_info (
    id            BIGINT        NOT NULL AUTO_INCREMENT COMMENT '파일 ID',
    file_name     VARCHAR(255)  NOT NULL                COMMENT '원본 파일명',
    file_path     VARCHAR(500)  NOT NULL                COMMENT '저장 경로',
    file_size     BIGINT        NOT NULL DEFAULT 0      COMMENT '파일 크기(bytes)',
    version       BIGINT        NOT NULL DEFAULT 0      COMMENT '낙관적 락 버전',
    created_date  DATETIME(6)   NOT NULL DEFAULT CURRENT_TIMESTAMP(6) COMMENT '생성일시',
    modified_date DATETIME(6)   NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6) COMMENT '수정일시',
    PRIMARY KEY (id),
    INDEX idx_file_info_file_path (file_path)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci COMMENT='파일 정보';
```

**핵심:**
- **모든 컬럼/테이블에 MySQL COMMENT 필수**
- audit 컬럼: `created_date`, `modified_date` (NOT NULL)
- `modified_date`에 `ON UPDATE CURRENT_TIMESTAMP(6)` 추가
- `DATETIME(6)` — 마이크로초 정밀도
- `utf8mb4` 캐릭터셋, `utf8mb4_0900_ai_ci` 콜레이션
- 동시 쓰기 충돌 가능 테이블은 `version BIGINT` 추가 후 Entity 에 `@Version`

## JPA Entity 설계 (domain 모듈)

### BaseTimeEntity (공통 audit)

위치: `{svc}-domain/.../domain/common/entity/BaseTimeEntity.java`

```java
@Getter
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class BaseTimeEntity {
    @CreatedDate
    @Column(updatable = false)
    private LocalDateTime createdDate;

    @LastModifiedDate
    private LocalDateTime modifiedDate;
}
```

`@EnableJpaAuditing`은 `{svc}-infra/config/JpaConfig.java` 에서 선언.

### Entity 작성 패턴

```java
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Entity
@Table(name = "file_info")
public class FileInfo extends BaseTimeEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "file_name", nullable = false, length = 255)
    private String fileName;

    @Enumerated(EnumType.STRING)
    @Column(name = "status", nullable = false, length = 20)
    private FileStatus status;

    @Version
    @Column(name = "version")
    private Long version;

    @Builder(access = AccessLevel.PRIVATE)
    private FileInfo(String fileName, Long fileSize, String filePath) {
        this.fileName = fileName;
        this.fileSize = fileSize;
        this.filePath = filePath;
        this.status = FileStatus.ACTIVE;
    }

    /** 외부에서 유일하게 허용되는 생성 경로 */
    public static FileInfo of(MultipartFile file, String filePath) {
        return FileInfo.builder()
                .fileName(file.getOriginalFilename())
                .fileSize(file.getSize())
                .filePath(filePath)
                .build();
    }

    /** 상태 변경은 반드시 비즈니스 메서드로 */
    public void markDeleted() {
        this.status = FileStatus.DELETED;
    }
}
```

**핵심:**
- `@NoArgsConstructor(access = PROTECTED)` — JPA 프록시용
- `@Builder(access = PRIVATE)` — 외부 직접 빌더 금지
- 정적 팩토리 `of()` / `create()` / `from()` 로만 생성
- `@Getter` only, **`@Setter` 금지**
- `BaseTimeEntity` 상속
- 상태 변경은 비즈니스 메서드로만 (`markDeleted()`, `activate()`, `reject(reason)` 등)
- enum 은 `@Enumerated(EnumType.STRING)` — ORDINAL 금지
- 동시성 필요 시 `@Version`

### 연관관계 매핑

```java
// ManyToOne — 지연 로딩 필수
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "user_id", nullable = false)
private Users user;

// OneToMany — 지연 로딩 + cascade + orphanRemoval
@OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
private List<OrderItem> items = new ArrayList<>();
```

**규칙:** 모든 연관관계는 **LAZY 로딩** 기본. 동일 Aggregate 밖의 엔티티는 **ID 참조** (FK 컬럼만) 권장.

## Repository 설계

### 인터페이스 (domain 모듈)

```java
// domain 모듈: 인터페이스 선언
@Repository
public interface OrderRepository extends JpaRepository<Order, Long>, OrderRepositoryCustom {
    Optional<Order> findByOrderId(String orderId);
}

public interface OrderRepositoryCustom {
    Page<Order> searchOrders(OrderSearchCondition condition, Pageable pageable);
}
```

### Custom 구현체 (infra 모듈)

```java
// infra 모듈: QueryDSL 구현체
@RequiredArgsConstructor
public class OrderRepositoryImpl implements OrderRepositoryCustom {

    private final JPAQueryFactory queryFactory;

    @Override
    public Page<Order> searchOrders(OrderSearchCondition condition, Pageable pageable) {
        List<Order> content = queryFactory
                .selectFrom(order)
                .where(
                        merchantIdEq(condition.merchantId()),
                        statusEq(condition.status()),
                        createdDateBetween(condition.from(), condition.to()))
                .orderBy(order.createdDate.desc())
                .offset(pageable.getOffset())
                .limit(pageable.getPageSize())
                .fetch();

        Long total = queryFactory.select(order.count()).from(order)
                .where(
                        merchantIdEq(condition.merchantId()),
                        statusEq(condition.status()),
                        createdDateBetween(condition.from(), condition.to()))
                .fetchOne();

        return new PageImpl<>(content, pageable, total == null ? 0 : total);
    }

    private BooleanExpression merchantIdEq(String merchantId) {
        return merchantId == null ? null : order.merchantId.eq(merchantId);
    }
    // ...
}
```

**핵심:**
- Custom 인터페이스명: `{Entity}RepositoryCustom`
- 구현체명: `{Entity}RepositoryImpl`
- `BooleanExpression` 헬퍼 — null 반환 시 조건 자동 무시
- `@EntityGraph` 또는 `fetch join` 으로 N+1 방지
- RepositoryCustom 직접 주입 금지 (JPA Repository 를 주입)
- Spring 이 이름 규칙으로 자동 매핑 → `@Component` 불필요

## @Transactional 규칙

- **클래스 레벨 기본**: `@Transactional(readOnly = true)`
- **변경 메서드 오버라이드**: `@Transactional`
- 외부 API 호출(HTTP/Kafka publish) 은 트랜잭션 커밋 후로 분리 (Outbox 패턴)
  - 커밋 전 발행 시 트랜잭션 롤백되어도 이벤트만 전파되는 이중 발행 위험

```java
@UseCase
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class OrderCreateUseCase {

    private final OrderRepository orderRepository;
    private final OutboxEventRepository outboxRepository;

    @Transactional  // 쓰기 오버라이드
    public String create(OrderCreateCommand command) {
        Order order = orderRepository.save(Order.of(command));
        outboxRepository.save(OutboxEvent.of("order.created.v1", order));
        return order.getOrderId();
    }
}
```

## 체크리스트

- [ ] Entity/Repository 인터페이스가 `-domain` 모듈에 있는가?
- [ ] RepositoryImpl(QueryDSL) 이 `-infra` 모듈에 있는가?
- [ ] Flyway 파일이 `-core/src/main/resources/db/migration/` 에 있는가?
- [ ] Flyway 파일명이 `V{YYYYMMDD}_{순번}__{설명}.sql` 패턴인가?
- [ ] 이미 배포된 마이그레이션을 **수정하지 않고** 새 파일로 ALTER 했는가?
- [ ] 모든 SQL 컬럼/테이블에 COMMENT 가 있는가?
- [ ] audit 컬럼이 포함되었는가 (`ON UPDATE CURRENT_TIMESTAMP(6)` 포함)?
- [ ] Entity 가 `@NoArgsConstructor(PROTECTED)` + `@Builder(PRIVATE)` + `of()` 패턴인가?
- [ ] Entity 에 `@Setter` 가 없고 비즈니스 메서드로 상태 변경하는가?
- [ ] enum 은 `@Enumerated(EnumType.STRING)` 인가?
- [ ] 모든 연관관계가 LAZY 로딩인가?
- [ ] UseCase 클래스 레벨에 `@Transactional(readOnly = true)` 기본이 있는가?
- [ ] 외부 API 발행은 Outbox 패턴으로 트랜잭션 커밋 후 처리하는가?
