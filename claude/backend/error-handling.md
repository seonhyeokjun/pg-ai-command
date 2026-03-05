# IROVEN 에러 핸들링 표준

IROVEN 백엔드 팀의 에러 핸들링, 예외 처리, 로깅 표준입니다.
커스텀 예외, GlobalExceptionHandler, StatusCode, 로깅 코드를 작성할 때 이 규칙을 따라주세요.

## StatusCode Enum 관리

모든 응답 코드는 `StatusCode` enum으로 중앙 관리:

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
    INTERNAL_SERVER_ERROR(500, "서버 내부 오류"),

    // 도메인별 커스텀 코드 (1000번대)
    USER_NOT_FOUND(1001, "사용자를 찾을 수 없음"),
    ORDER_NOT_FOUND(1028, "주문을 찾을 수 없음"),
    ;

    private final int code;
    private final String message;
}
```

**규칙:**
- HTTP 표준 코드: 200~500 범위
- 커스텀 코드: 1000번대부터 도메인별 할당
- 모든 코드에 한글 메시지 필수

## 커스텀 예외 패키지 구조

```text
ex/
├── GlobalExceptionHandler.java
├── StatusCode.java
├── file/
│   ├── FileNotFoundException.java
│   └── FileUploadException.java
├── payment/
│   └── PaymentException.java
└── settlement/
    └── SettlementException.java
```

### 커스텀 예외 작성 패턴

```java
package com.pg.{servicename}.ex.file;

/**
 * 파일을 찾을 수 없을 때 발생하는 예외
 */
public class FileNotFoundException extends RuntimeException {

    public FileNotFoundException(String message) {
        super(message);
    }

    public FileNotFoundException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

**핵심:**
- `RuntimeException` 상속
- 도메인별 서브패키지 `ex/{domain}/`
- Javadoc 주석 필수
- 2개 생성자: message only, message + cause

## GlobalExceptionHandler

```java
@Slf4j
@RestControllerAdvice
public class GlobalExceptionHandler {

    /**
     * Bean Validation 예외 처리
     */
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ResponseData<Object>> handleMethodArgumentNotValidException(
            MethodArgumentNotValidException ex) {
        log.warn("MethodArgumentNotValidException", ex);
        // 필드 에러 메시지 수집 → ResponseData 반환
    }

    /**
     * 예상하지 못한 예외 처리 (catch-all, 가장 마지막)
     */
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ResponseData<Object>> handleGenericException(Exception ex) {
        log.error("Unexpected exception occurred", ex);
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(ResponseData.of(StatusCode.INTERNAL_SERVER_ERROR.getCode(),
                        "서버 내부 오류가 발생했습니다.", null));
    }
}
```

**핵심:**
- Spring MVC 4xx 예외는 **개별 핸들러**로 처리
- 각 `@ExceptionHandler`에 **Javadoc 주석 필수**
- 비즈니스 예외: `log.warn()`, 시스템 예외: `log.error()`
- 응답: `ResponseData.of(statusCode, message, null)`

## 로깅 전략

| 레벨 | 용도 | 예시 |
|------|------|------|
| `DEBUG` | 개발 디버깅 | `log.debug("Finding user by id: {}", id)` |
| `INFO` | 정상 비즈니스 플로우 | `log.info("주문 생성 완료: orderId={}", orderId)` |
| `WARN` | 비즈니스 예외 (예상된 에러) | `log.warn("사용자 없음: userId={}", userId)` |
| `ERROR` | 시스템 예외 (예상치 못한 에러) | `log.error("DB 저장 실패", ex)` |

**핵심:**
- SLF4J 플레이스홀더 `{}` 사용 (문자열 연결 금지)
- `ERROR`에서는 Exception 객체를 마지막 인자로 전달
- 민감 정보(비밀번호, 토큰) 로그 출력 금지

## 체크리스트

- [ ] 커스텀 예외가 `ex/{domain}/` 패키지에 위치하는가?
- [ ] 예외 클래스에 Javadoc 주석이 있는가?
- [ ] `RuntimeException`을 상속하는가?
- [ ] GlobalExceptionHandler에 핸들러가 등록되었는가?
- [ ] Spring MVC 예외가 catch-all보다 먼저 처리되는가?
- [ ] 비즈니스 예외 `log.warn()`, 시스템 예외 `log.error()` 구분하는가?
- [ ] SLF4J 플레이스홀더 `{}`를 사용하는가?
- [ ] StatusCode enum에 코드가 등록되었는가?
