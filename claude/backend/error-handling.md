# IROVEN 에러 핸들링 표준

IROVEN 백엔드 팀의 에러 핸들링, 예외 처리, 로깅 표준입니다.
헥사고날 모듈 구조에서 **각 요소가 어느 모듈에 위치하는지** 가 중요합니다.

## 모듈별 위치

| 요소 | 모듈 | 경로 |
|------|------|------|
| StatusCode Enum | `{svc}-shared` 또는 `{svc}-core` | `ex/StatusCode.java` |
| 도메인 예외 | `{svc}-core` | `ex/{domain}/*.java` |
| GlobalExceptionHandler | `{svc}-infra` | `ex/handler/` 또는 `common/exception/` |
| ResponseData 래퍼 | `{svc}-shared` | `common/response/ResponseData.java` |
| 로깅 MDC 필터 | `{svc}-infra` | `config/filter/MdcLoggingFilter.java` |

**원칙:**
- StatusCode 는 모든 모듈에서 참조 가능해야 하므로 `-shared` 선호
- 도메인 예외는 UseCase 에서 throw 하므로 `-core`
- ExceptionHandler 는 Spring MVC 의존 → `-infra`

## StatusCode Enum 관리

모든 응답 코드는 `StatusCode` enum 으로 중앙 관리:

```java
package com.pg.{servicename}.ex;

@Getter
@RequiredArgsConstructor
public enum StatusCode {
    // HTTP 표준 코드
    SUCCESS(200, "성공"),
    CREATED(201, "생성됨"),
    BAD_REQUEST(400, "잘못된 요청"),
    UNAUTHORIZED(401, "인증되지 않음"),
    FORBIDDEN(403, "권한 없음"),
    NOT_FOUND(404, "리소스를 찾을 수 없음"),
    CONFLICT(409, "상태 충돌"),
    INTERNAL_SERVER_ERROR(500, "서버 내부 오류"),

    // 도메인별 커스텀 코드 (1000번대부터)
    USER_NOT_FOUND(1001, "사용자를 찾을 수 없음"),
    ORDER_NOT_FOUND(1028, "주문을 찾을 수 없음"),
    PAYMENT_FAILED(1050, "결제에 실패했습니다"),
    PG_ACCOUNT_NOT_ACTIVE(1080, "PG 셀러 계정이 활성 상태가 아닙니다"),
    ;

    private final int code;
    private final String message;
}
```

**규칙:**
- HTTP 표준 코드: 200~500 범위
- 커스텀 코드: 1000번대부터 도메인별 할당
- 모든 코드에 한글 메시지 필수

## 커스텀 예외 패키지 구조 (core 모듈)

```text
com.pg.{servicename}.ex/
├── StatusCode.java
├── auth/
│   ├── InvalidTokenException.java
│   └── TokenGenerationException.java
├── order/
│   ├── OrderNotFoundException.java
│   └── OrderAlreadyCanceledException.java
└── payment/
    ├── PaymentException.java
    └── WebhookVerificationException.java
```

### 커스텀 예외 작성 패턴

```java
package com.pg.{servicename}.ex.order;

/**
 * 주문을 찾을 수 없을 때 발생하는 예외.
 * HTTP 404 로 매핑됨 (OrderExceptionHandler).
 */
public class OrderNotFoundException extends RuntimeException {

    public OrderNotFoundException(String orderId) {
        super("주문을 찾을 수 없습니다: orderId=" + orderId);
    }

    public OrderNotFoundException(String orderId, Throwable cause) {
        super("주문을 찾을 수 없습니다: orderId=" + orderId, cause);
    }
}
```

**핵심:**
- `RuntimeException` 상속
- 도메인별 서브패키지 `ex/{domain}/`
- Javadoc 주석 필수 (HTTP 상태 코드 명시)
- 주요 식별자를 생성자에서 받아 메시지 일관성 확보

## GlobalExceptionHandler (infra 모듈)

단일 파일로 구성하거나 도메인별 핸들러로 분리. pg-user-service 는 분리 방식 사용:

```
ex/handler/
├── AuthExceptionHandler.java
├── BusinessExceptionHandler.java
├── ReviewExceptionHandler.java
└── SecurityExceptionHandler.java
```

### 작성 패턴

```java
@Slf4j
@RestControllerAdvice
@RequiredArgsConstructor
public class BusinessExceptionHandler {

    /**
     * 주문 없음 → 404.
     */
    @ExceptionHandler(OrderNotFoundException.class)
    public ResponseEntity<ResponseData<Object>> handleOrderNotFound(OrderNotFoundException ex) {
        log.warn("OrderNotFoundException: {}", ex.getMessage());
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(ResponseData.of(StatusCode.ORDER_NOT_FOUND.getCode(), ex.getMessage(), null));
    }

    /**
     * Bean Validation 예외 처리 → 400.
     */
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ResponseData<Object>> handleValidation(MethodArgumentNotValidException ex) {
        log.warn("Validation failed: {}", ex.getMessage());
        Map<String, String> fieldErrors = ex.getBindingResult().getFieldErrors().stream()
                .collect(Collectors.toMap(FieldError::getField, FieldError::getDefaultMessage, (a, b) -> a));
        return ResponseEntity.badRequest()
                .body(ResponseData.of(StatusCode.BAD_REQUEST.getCode(), "입력값이 유효하지 않습니다", fieldErrors));
    }

    /**
     * 예상하지 못한 예외 (catch-all, 가장 마지막).
     */
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ResponseData<Object>> handleGeneric(Exception ex) {
        log.error("Unexpected exception", ex);
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(ResponseData.of(StatusCode.INTERNAL_SERVER_ERROR.getCode(), "서버 내부 오류가 발생했습니다.", null));
    }
}
```

**핵심:**
- Spring MVC 4xx 예외는 **개별 핸들러**로 처리 (구체적 → 일반적 순서)
- 각 `@ExceptionHandler` 에 **Javadoc 주석 필수** (HTTP 상태, 사유)
- 비즈니스 예외: `log.warn()`, 시스템 예외: `log.error()`
- 응답: `ResponseData.of(statusCode, message, null)`
- 도메인이 많으면 핸들러 파일 분리 가능 (`@RestControllerAdvice` 가 여러 개여도 무방)

## 로깅 전략

| 레벨 | 용도 | 예시 |
|------|------|------|
| `DEBUG` | 개발 디버깅 | `log.debug("Finding user by id: {}", id)` |
| `INFO` | 정상 비즈니스 플로우 | `log.info("주문 생성 완료: orderId={}", orderId)` |
| `WARN` | 비즈니스 예외 (예상된 에러) | `log.warn("사용자 없음: userId={}", userId)` |
| `ERROR` | 시스템 예외 (예상치 못한 에러) | `log.error("DB 저장 실패", ex)` |

**핵심:**
- SLF4J 플레이스홀더 `{}` 사용 (문자열 연결 금지)
- `ERROR` 에서는 Exception 객체를 마지막 인자로 전달
- MDC: `requestId`, `merchantId`, `clientIp` 자동 첨부 (MdcLoggingFilter)

### 🚨 민감 정보 로깅 금지

다음은 **절대 평문 로그 금지**:
- 비밀번호, 비밀번호 재설정 토큰
- JWT / Session Token / Refresh Token
- API Key, Secret Key, Webhook Secret
- 카드번호, 계좌번호, 주민등록번호
- 이메일(선택적 마스킹)

마스킹은 `MaskingUtil` 사용:

```java
import com.pg.{svc}.util.MaskingUtil;

// 안 됨
log.info("토큰 생성: token={}", token);

// 권장
log.info("토큰 생성: token={}", MaskingUtil.maskToken(token));
// 결과: token=a1b2************************************
```

`maskToken()`: 앞 4자 노출 + 나머지 `*` (8자 이하 전체 마스킹).
디버깅 시 식별 가능성은 유지 + 재사용 불가 보장.

## 체크리스트

- [ ] StatusCode 가 `-shared` 또는 `-core/ex/` 에 있는가?
- [ ] 도메인 예외가 `-core/ex/{domain}/` 에 있는가?
- [ ] ExceptionHandler 가 `-infra` 에 있는가?
- [ ] 예외 클래스에 Javadoc 주석 (HTTP 상태/사유) 이 있는가?
- [ ] `RuntimeException` 을 상속하는가?
- [ ] Spring MVC 예외가 catch-all 보다 먼저 처리되는가?
- [ ] 비즈니스 예외 `log.warn()`, 시스템 예외 `log.error()` 구분하는가?
- [ ] SLF4J 플레이스홀더 `{}` 를 사용하는가?
- [ ] 토큰/API Key/세션 등 민감 정보는 `MaskingUtil` 로 마스킹하는가?
- [ ] StatusCode enum 에 신규 코드가 등록되었는가?
