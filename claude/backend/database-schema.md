# IROVEN 데이터베이스 설계 표준

IROVEN 백엔드 팀의 DB 설계, Flyway, JPA Entity, QueryDSL, 트랜잭션 관리 표준입니다.
JPA Entity 생성, QueryDSL 쿼리 작성, Flyway 마이그레이션 스크립트 작성 시 이 규칙을 따라주세요.

## Flyway 마이그레이션

### 파일 네이밍

```
V{YYYYMMDD}_{순번}__{설명}.sql
```

예시:
```
V20260302_1__create_file_info_table.sql
V20260302_2__add_audit_columns_to_file_info.sql
V20260303_1__add_order_status_column.sql
```

### SQL 작성 규칙

```sql
CREATE TABLE file_info (
    id            BIGINT        NOT NULL AUTO_INCREMENT COMMENT '파일 ID',
    file_name     VARCHAR(255)  NOT NULL                COMMENT '원본 파일명',
    file_path     VARCHAR(500)  NOT NULL                COMMENT '저장 경로',
    file_size     BIGINT        NOT NULL DEFAULT 0      COMMENT '파일 크기(bytes)',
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

## JPA Entity 설계

### BaseTimeEntity (공통 audit)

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

    @Builder(access = AccessLevel.PRIVATE)
    private FileInfo(String fileName, Long fileSize, String filePath) {
        this.fileName = fileName;
        this.fileSize = fileSize;
        this.filePath = filePath;
    }

    /**
     * FileInfo 생성 정적 팩토리 메서드
     */
    public static FileInfo of(MultipartFile file, String objectName, String filePath) {
        return FileInfo.builder()
                .fileName(file.getOriginalFilename())
                .fileSize(file.getSize())
                .filePath(filePath)
                .build();
    }
}
```

**핵심:**
- `@NoArgsConstructor(access = PROTECTED)` — JPA 프록시용
- `@Builder(access = PRIVATE)` — 외부 직접 빌더 금지
- 정적 팩토리 `of()` 또는 `create()`로만 생성
- `@Getter` only, **`@Setter` 금지**
- `BaseTimeEntity` 상속
- 비즈니스 메서드로 상태 변경 (예: `updateStatus()`)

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

**규칙:** 모든 연관관계는 **LAZY 로딩** 기본

## QueryDSL 사용 규칙

### Repository 구조

```java
// 1. JPA Repository — Custom 인터페이스 상속
@Repository
public interface OrderRepository extends JpaRepository<Order, Long>, OrderRepositoryCustom { }

// 2. Custom 인터페이스
public interface OrderRepositoryCustom {
    Page<Order> searchOrders(SearchRequest condition, Pageable pageable);
}

// 3. Custom 구현체 — JPAQueryFactory
@RequiredArgsConstructor
public class OrderRepositoryImpl implements OrderRepositoryCustom {
    private final JPAQueryFactory queryFactory;

    @Override
    public Page<Order> searchOrders(SearchRequest condition, Pageable pageable) {
        // BooleanExpression 헬퍼로 동적 조건 분리
    }

    private BooleanExpression startDateGoe(LocalDate startDate) {
        return startDate == null ? null : order.createdDate.goe(startDate.atStartOfDay());
    }
}
```

**핵심:**
- Custom 인터페이스: `{Entity}RepositoryCustom`
- 구현체: `{Entity}RepositoryImpl`
- `BooleanExpression` 헬퍼 — null 반환 시 조건 무시
- `@EntityGraph`로 N+1 방지
- RepositoryCustom 직접 주입 금지 (JPA Repository 인터페이스로 사용)

## @Transactional 규칙

- **조회만**: `@Transactional(readOnly = true)`
- **변경 포함**: `@Transactional`
- 모든 Service public 메서드에 명시적 선언

## 체크리스트

- [ ] Flyway 파일명이 `V{YYYYMMDD}_{순번}__{설명}.sql` 패턴인가?
- [ ] 모든 SQL 컬럼/테이블에 COMMENT가 있는가?
- [ ] audit 컬럼이 포함되었는가?
- [ ] modified_date에 `ON UPDATE CURRENT_TIMESTAMP(6)`가 있는가?
- [ ] Entity가 `@NoArgsConstructor(PROTECTED)` + `@Builder(PRIVATE)` + `of()` 패턴인가?
- [ ] Entity에 `@Setter`가 없는가?
- [ ] 모든 연관관계가 LAZY 로딩인가?
- [ ] QueryDSL Custom 구현체가 JPA Repository를 통해 사용되는가?
- [ ] 모든 Service 메서드에 `@Transactional`이 명시되었는가?
- [ ] 조회 메서드에 `readOnly = true`가 적용되었는가?
