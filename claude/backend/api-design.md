# IROVEN API 설계 표준

IROVEN 백엔드 팀의 헥사고날 모듈 구조 기반 API 설계, DTO 네이밍, 패키지 표준입니다.
새로운 REST API, DTO, Controller, UseCase, Facade를 생성할 때 이 규칙을 따라주세요.

## 헥사고날 모듈 구조

IROVEN 서비스는 6개 Gradle 서브모듈로 구성됩니다.

```
{service-name}/
├── {svc}-shared/   # 순수 Java (외부 라이브러리 없음) — 상수, util, 예외 타입
├── {svc}-domain/   # 도메인 모델 — JPA 엔티티, Repository 인터페이스
├── {svc}-core/     # 유스케이스 — @UseCase/@Facade, 이벤트 DTO, 포트 인터페이스
├── {svc}-infra/    # 인프라 어댑터 — Config, Kafka Consumer, ExceptionHandler, 외부 API 구현체, RepositoryImpl(QueryDSL)
├── {svc}-api/      # REST 진입점 — Controller, Request/Response DTO
└── {svc}-batch/    # 배치 진입점 — @Scheduled Job, ShedLock
```

### 모듈 의존성
```
shared  ←  domain  ←  core  ←  infra  ←  api / batch
```

- **shared**: 외부 의존성 0, 순수 POJO
- **domain**: `shared` 만 의존, JPA 엔티티와 Repository 인터페이스
- **core**: `domain` 의존, Spring 사용 가능하나 `webmvc`/`redis`/`kafka` 는 `compileOnly`
- **infra**: `core` 의존, 모든 구현체 위치
- **api / batch**: `infra` 의존, 각각 HTTP / 배치 진입점

## 패키지 구조 (모듈 내부)

```text
com.pg.{servicename}
├── annotation/                    # core: @UseCase, @Facade 커스텀 스테레오타입
├── domain/                         # domain 모듈 내부
│   └── {aggregate}/
│       ├── entity/                # JPA 엔티티
│       ├── repository/            # Repository 인터페이스 (+ *Custom.java)
│       └── enums/                 # 도메인 상태 enum
├── application/                    # core 모듈 내부
│   ├── usecase/
│   │   └── {aggregate}/           # *UseCase, *Facade, *MessageFactory 등
│   └── dto/                       # Service 레이어 DTO (record)
├── event/                          # core: Kafka 이벤트 DTO (record)
├── port/                           # core: 외부 연동 포트 인터페이스
├── config/                         # infra: 설정 클래스
├── ex/                             # infra: GlobalExceptionHandler, StatusCode, 도메인 예외
├── kafka/consumer/                 # infra: Kafka Consumer
├── {pg}/                          # infra: 외부 PG 어댑터 (toss, naver 등)
└── {aggregate}/                    # api: Controller, request/response
    └── controller/
        ├── request/
        └── response/
```

### Migration 위치
`{svc}-core/src/main/resources/db/migration/V{YYYYMMDD}_{n}__{desc}.sql`

## 계층 구조 — Controller → Facade → UseCase → Repository

### 1. Controller (api 모듈)
- HTTP 관심사만, 비즈니스 로직 금지
- Facade 또는 UseCase 직접 호출

### 2. Facade (core 모듈) — 복수 UseCase 조합 시에만 사용
```java
@Facade
@RequiredArgsConstructor
public class OrderFacade {
    private final CreateOrderUseCase createOrderUseCase;
    private final PaymentLinkUseCase paymentLinkUseCase;

    public OrderCreatedResult createAndGenerateLink(OrderRequest request) {
        String orderId = createOrderUseCase.create(request);
        String linkUrl = paymentLinkUseCase.generate(orderId);
        return new OrderCreatedResult(orderId, linkUrl);
    }
}
```

### 3. UseCase (core 모듈) — 단일 비즈니스 시나리오
```java
@UseCase
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class OrderQueryUseCase {

    private final OrderRepository orderRepository;

    public OrderDetail getOrder(Long userId, String orderId) {
        Order order = orderRepository.findByOrderId(orderId)
                .orElseThrow(() -> new OrderNotFoundException(orderId));
        return OrderDetail.from(order);
    }
}
```

**핵심:**
- `@UseCase` (core/annotation 패키지 커스텀 스테레오타입, meta `@Service`)
- `@Facade` (여러 UseCase 오케스트레이션 시)
- `*Service` 네이밍 금지 → **`*UseCase`, `*Facade` 사용**
- `@Transactional(readOnly = true)` 클래스 레벨 기본, 변경 메서드만 메서드 레벨 `@Transactional` 오버라이드

## DTO 규칙

### Request DTO (api 모듈) — class 사용

```java
@Schema(description = "주문 생성 요청")
@Getter
@Builder(access = AccessLevel.PRIVATE)
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@AllArgsConstructor(access = AccessLevel.PRIVATE)
public class OrderRequest {

    @Schema(description = "상품명", example = "테스트 상품", requiredMode = Schema.RequiredMode.REQUIRED)
    @NotBlank(message = "상품명은 필수입니다")
    @Size(max = 200, message = "상품명은 200자 이하여야 합니다")
    private String productName;

    @Schema(description = "결제 금액", example = "10000", requiredMode = Schema.RequiredMode.REQUIRED)
    @NotNull(message = "결제 금액은 필수입니다")
    private Integer totalAmount;

    public static OrderRequest of(String productName, Integer totalAmount) {
        return OrderRequest.builder()
                .productName(productName)
                .totalAmount(totalAmount)
                .build();
    }
}
```

**핵심:**
- `@Builder(access = PRIVATE)` + 정적 팩토리 `of()`
- `@NoArgsConstructor(access = PROTECTED)` (Jackson 역직렬화)
- `@AllArgsConstructor(access = PRIVATE)` (빌더용)
- Bean Validation + `@Schema` 필수

### Response DTO (api 모듈) — record 사용

```java
@Builder(access = AccessLevel.PRIVATE)
public record OrderResponse(
        @Schema(description = "생성된 주문 ID", example = "ORD-20231001-001")
        String orderId
) {
    public static OrderResponse of(String orderId) {
        return OrderResponse.builder().orderId(orderId).build();
    }

    public static OrderResponse from(Order order) {
        return of(order.getOrderId());
    }
}
```

### Service 레이어 DTO (core 모듈) — record 권장
```java
public record OrderCreateCommand(Long userId, String productName, Integer totalAmount) {
    public static OrderCreateCommand from(OrderRequest request, Long userId) {
        return new OrderCreateCommand(userId, request.getProductName(), request.getTotalAmount());
    }
}
```

### 이벤트 DTO (core 모듈) — record + 명시 필드
```java
public record PaymentCompletedEvent(
        String eventId,
        String eventType,
        String paymentId,
        String merchantId,
        String pgType,
        Long amount
) { }
```

## Controller 설계

```java
@Slf4j
@RestController
@RequiredArgsConstructor
@RequestMapping("/v1/orders")
@Tag(name = "Order", description = "주문 API")
public class OrderController {

    private final OrderFacade orderFacade;
    private final OrderQueryUseCase orderQueryUseCase;

    /**
     * 주문 생성
     */
    @Operation(summary = "주문 생성")
    @PostMapping
    public OrderResponse createOrder(
            @UserId Long userId,
            @Valid @RequestBody OrderRequest request) {
        log.info("주문 생성 요청: userId={}, amount={}", userId, request.getTotalAmount());
        String orderId = orderFacade.createOrder(OrderCreateCommand.from(request, userId));
        return OrderResponse.of(orderId);
    }

    /**
     * 주문 상세 조회
     */
    @Operation(summary = "주문 상세 조회")
    @GetMapping("/{orderId}")
    public ResponseData<OrderDetailResponse> getOrder(
            @UserId Long userId,
            @PathVariable String orderId) {
        OrderDetailResponse response = OrderDetailResponse.from(orderQueryUseCase.getOrder(userId, orderId));
        return ResponseData.of(StatusCode.SUCCESS.getCode(), "조회 성공", response);
    }
}
```

**핵심:**
- `@Slf4j`, `@RestController`, `@RequiredArgsConstructor` 필수
- `@Tag` + `@Operation` 으로 Swagger 문서
- `@UserId` 커스텀 어노테이션으로 인증 사용자 ID 추출 (Passport 연계)
- `@Valid`로 Request Validation 적용
- Javadoc 주석으로 API 의도 설명

## 응답 형식 — ResponseData 래퍼 (선택)

```java
ResponseData.of(StatusCode.SUCCESS.getCode(), "조회 성공", data);
```

```json
{
  "status": 200,
  "message": "조회 성공",
  "data": { "orderId": "ORD-001", "amount": 10000 }
}
```

새 API는 응답 DTO만 반환해도 무방 (ResponseData 의존 축소 방향).

## ID 생성 규칙

**금지:** `Math.random()`
**권장:** `UUID.randomUUID()` 또는 `SecureRandom` — 둘 다 `java.security.SecureRandom` 기반.

```java
private static final SecureRandom SECURE_RANDOM = new SecureRandom();
String random = String.format("%06d", SECURE_RANDOM.nextInt(1_000_000));
```

ID 열거 공격(enumeration)을 막기 위해 결제/주문/빌링키/정산 ID의 랜덤 세그먼트는 반드시 SecureRandom 사용.

## 체크리스트

- [ ] 새 모듈이 올바른 위치에 있는가? (엔티티=domain, UseCase=core, Controller=api, 설정/구현체=infra)
- [ ] 의존 방향을 지켰는가? (core는 infra/api를 참조하지 않음)
- [ ] Request DTO는 class + `@Builder(PRIVATE)` + `of()` 패턴인가?
- [ ] Response DTO는 record + `@Builder(PRIVATE)` + `of()` / `from()` 패턴인가?
- [ ] Request DTO에 Bean Validation이 적용되었는가?
- [ ] `@Schema`/`@Tag`/`@Operation` Swagger 문서화되었는가?
- [ ] Service 대신 `@UseCase` / `@Facade` 사용했는가?
- [ ] Controller에 `@Slf4j`, `@RequiredArgsConstructor` 있는가?
- [ ] 민감/예측가능 ID는 `SecureRandom` 또는 `UUID.randomUUID()` 로 생성하는가?
- [ ] Javadoc 주석이 작성되었는가?
