# IROVEN 코드 리뷰 체크리스트

PR 코드 리뷰 시 확인해야 할 항목들을 정의합니다.
코드 리뷰, self-review, 커밋 전 품질 검증 시 이 체크리스트를 사용하세요.
IROVEN 은 헥사고날 6-module 구조를 사용합니다.

## 1. 헥사고날 모듈 배치

- [ ] Entity / Repository **인터페이스** 가 `-domain` 모듈에 있는가?
- [ ] UseCase / Facade / 포트 인터페이스가 `-core` 모듈에 있는가?
- [ ] Config / ExceptionHandler / Kafka Consumer / QueryDSL Impl / 외부 API 구현체가 `-infra` 모듈에 있는가?
- [ ] Controller / Request DTO / Response DTO 가 `-api` 모듈에 있는가?
- [ ] Flyway SQL 이 `-core/src/main/resources/db/migration/` 에 있는가?
- [ ] 의존 방향 위반 없는가? (core → infra/api 참조 금지)

## 2. 레이어 & 네이밍

- [ ] Controller → Facade(선택) → UseCase → Repository 순서인가?
- [ ] `*Service` 네이밍 금지, `*UseCase` / `*Facade` 를 사용했는가?
- [ ] `@UseCase` / `@Facade` 커스텀 어노테이션을 썼는가?
- [ ] Controller 에 비즈니스 로직이 없는가?

## 3. DTO & 엔티티 컨벤션

- [ ] Request DTO: class + `@Builder(access = PRIVATE)` + `of()` 패턴
- [ ] Response DTO: record + `@Builder(access = PRIVATE)` + `of()` / `from()` 패턴
- [ ] 이벤트 DTO: record + 명시 필드
- [ ] Entity: `@NoArgsConstructor(PROTECTED)` + `@Builder(PRIVATE)` + 정적 팩토리
- [ ] Entity 에 `@Setter` 금지, 상태 변경은 비즈니스 메서드로만
- [ ] enum 은 `@Enumerated(EnumType.STRING)` (ORDINAL 금지)

## 4. 데이터베이스

- [ ] Flyway 파일: `V{YYYYMMDD}_{순번}__{설명}.sql` 네이밍
- [ ] **이미 배포된 마이그레이션을 수정하지 않았는가?** (ALTER 는 새 파일)
- [ ] 모든 SQL 컬럼/테이블에 MySQL COMMENT 가 있는가?
- [ ] audit 컬럼 (`created_date`, `modified_date` + `ON UPDATE CURRENT_TIMESTAMP(6)`) 포함
- [ ] 모든 연관관계가 LAZY 로딩인가?
- [ ] N+1 문제 가능성 (`fetch join` / `@EntityGraph`) 은 없는가?
- [ ] 동시 쓰기 충돌 가능 테이블에 `@Version` 이 있는가?

## 5. 트랜잭션 & 이벤트

- [ ] UseCase 클래스 레벨 `@Transactional(readOnly = true)` 기본 + 변경 메서드 오버라이드
- [ ] 외부 API 호출이 트랜잭션 범위에 포함되지 않는가?
- [ ] Kafka publish 는 **Outbox 패턴** 으로 커밋 후 발행하는가?
- [ ] 웹훅 처리는 멱등성(중복 처리 방지) 보장되는가? (Redis `setIfAbsent` 등)

## 6. 예외 처리

- [ ] 도메인 예외가 `-core/ex/{domain}/` 에 위치
- [ ] GlobalExceptionHandler 가 `-infra` 에 위치
- [ ] Spring MVC 예외가 catch-all 보다 먼저 처리되는가?
- [ ] `StatusCode` enum 에 코드가 등록되었는가?

## 7. 보안 (P0 — 즉시 수정)

- [ ] `application-prod.yml` 이 변경되지 않았는가?
- [ ] `.env` 파일이 변경되지 않았는가?
- [ ] 하드코딩된 비밀번호, API 키, 토큰이 없는가?
- [ ] **민감 정보 (비밀번호/토큰/API Key/세션/카드/계좌/주민번호) 평문 로깅 없는가?**
  - `MaskingUtil.maskToken()` 등 마스킹 유틸 사용
- [ ] SQL Injection 가능성이 없는가? (JPQL/QueryDSL 파라미터 바인딩)
- [ ] **예측 가능한 ID 생성 없는가?** `Math.random()` 금지 → `SecureRandom` / `UUID.randomUUID()`
- [ ] 웹훅 서명 검증이 **구현** 되어 있는가? (`return true` 같은 스텁 금지)
- [ ] 서명 비교는 `MessageDigest.isEqual` 로 타이밍 공격 방어되는가?
- [ ] CORS: `allowed-origin-patterns: "*"` + `allow-credentials: true` 조합 금지 → 화이트리스트

## 8. 로깅

- [ ] SLF4J 플레이스홀더 `{}` 사용 (문자열 연결 금지)
- [ ] 비즈니스 예외: `log.warn()`, 시스템 예외: `log.error()`
- [ ] 주요 비즈니스 플로우에 `log.info()` 추가
- [ ] MDC (`requestId`, `merchantId`, `clientIp`) 활용

## 9. API 문서

- [ ] Controller 에 `@Tag` + `@Operation` (Swagger)
- [ ] DTO 에 `@Schema` (description + example + requiredMode)
- [ ] Javadoc 주석 작성

## 10. 테스트

- [ ] 테스트가 **대상 클래스와 같은 모듈** 에 있는가?
  - Entity → `-domain/src/test`
  - UseCase → `-core/src/test`
  - Repository Impl → `-infra/src/test`
  - Controller → `-api/src/test`
- [ ] 새로운 기능에 대한 테스트가 작성되었는가?
- [ ] Given-When-Then 패턴을 따르는가?
- [ ] `@DisplayName` 으로 테스트 의도가 명확한가?
- [ ] `@ActiveProfiles("test")` 적용되었는가?
- [ ] 명명: `{메서드}_{시나리오}_{결과}`

## 11. CI/CD

- [ ] `.github/workflows/*.yml` path filter 에 **새 모듈** 이 포함되어 있는가?
  - 예: `*-shared/**`, `*-domain/**`, `*-infra/**` 누락되지 않았는지
- [ ] Gradle 빌드/테스트 통과하는가? (`./gradlew compileJava test`)

## 리뷰 우선순위

| 우선순위 | 항목 | 이유 |
|---------|------|------|
| 🔴 P0 | 보안 (민감 로깅/하드코딩/예측ID/웹훅미검증), 프로덕션 설정 | 즉시 수정 필요 |
| 🟠 P1 | 트랜잭션, Outbox, 예외 처리, 데이터 정합성 | 런타임 장애 가능 |
| 🟡 P2 | 모듈 배치, UseCase 네이밍, 엔티티 규칙 | 유지보수성 저하 |
| 🟢 P3 | 로깅, 문서, 테스트 | 개선 사항 |
