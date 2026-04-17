# PR 생성 전 코드 리뷰

PR 을 생성하기 전에 현재 변경사항을 사전 검토하는 1차 셀프 리뷰 커맨드입니다.
IROVEN 팀의 헥사고날 모듈 구조 + 코딩 표준에 맞춰 잠재적 이슈를 미리 발견하고 수정하여 코드 품질을 높입니다.

## 인자
- `$ARGUMENTS`: 없음

## 워크플로우

### 1단계: 변경사항 수집
- `git status` 로 변경된 파일 목록 확인
- `git diff` 로 전체 변경 내용 상세 분석
- 스테이징된 파일과 스테이징되지 않은 파일 모두 포함

### 2단계: IROVEN 코딩 표준 기반 분석
다음 항목들을 IROVEN 표준에 맞춰 중점 검토:

#### 헥사고날 모듈 배치
- 엔티티/Repository 인터페이스가 `-domain` 모듈에 있는가
- UseCase/Facade/포트 인터페이스가 `-core` 모듈에 있는가
- Config/ExceptionHandler/Kafka Consumer/QueryDSL Impl/외부 API 구현체가 `-infra` 에 있는가
- Controller / Request DTO / Response DTO 가 `-api` 에 있는가
- Flyway 마이그레이션이 `-core/src/main/resources/db/migration/` 에 있는가
- 의존 방향 위반 없는가 (core 가 infra/api 를 참조하면 안 됨)

#### 네이밍 & 어노테이션 (신규 패턴)
- Service 대신 `@UseCase` / `@Facade` 사용하는가
- 클래스명이 `*UseCase`, `*Facade` 인가 (`*Service` 금지)
- Controller → Facade(선택) → UseCase → Repository 순서인가

#### DTO & 엔티티 네이밍 컨벤션
- Request DTO: class + `@Builder(access = PRIVATE)` + `of()` 패턴
- Response DTO: record + `@Builder(access = PRIVATE)` + `of()` / `from()` 패턴
- 이벤트 DTO: record + 명시 필드
- Entity: `@NoArgsConstructor(PROTECTED)` + `@Builder(PRIVATE)` + 정적 팩토리
- Entity 에 `@Setter` 금지, 비즈니스 메서드로 상태 변경

#### 데이터베이스
- Flyway 파일: `V{YYYYMMDD}_{순번}__{설명}.sql` 네이밍
- 이미 배포된 마이그레이션 수정 금지 (새 파일로 ALTER)
- 모든 SQL 컬럼/테이블에 MySQL COMMENT 필수
- audit 컬럼(`created_date`, `modified_date` + `ON UPDATE CURRENT_TIMESTAMP(6)`) 포함
- enum 은 `@Enumerated(EnumType.STRING)`
- 모든 연관관계 LAZY 로딩
- N+1 쿼리 문제 가능성 (fetch join / `@EntityGraph`)

#### 트랜잭션 & Outbox
- UseCase 클래스 레벨 `@Transactional(readOnly = true)` + 변경 메서드 오버라이드
- 외부 API 호출이 트랜잭션 범위에 포함되지 않는가
- Kafka publish 는 Outbox 패턴으로 커밋 후 발행하는가

#### 예외 처리
- 도메인 예외가 `-core/ex/{domain}/` 에 위치
- GlobalExceptionHandler 가 `-infra` 에 위치
- StatusCode enum 에 코드 등록
- 비즈니스 예외: `log.warn()`, 시스템 예외: `log.error()`

#### 보안 (Critical)
- 하드코딩된 비밀번호, API 키, 토큰 없는지
- **민감 정보 로그 평문 노출 없는지** (`MaskingUtil.maskToken()` 사용)
  - 비밀번호/재설정 토큰, JWT/세션 토큰, API Key, Webhook Secret, 카드번호, 주민번호, 계좌번호
- SQL Injection 가능성 없는지 (QueryDSL/JPQL 파라미터 바인딩)
- **예측 가능한 ID 생성 없는지** — `Math.random()` 금지, `SecureRandom` 또는 `UUID.randomUUID()` 사용
- 웹훅 서명 검증 누락 없는지 (HMAC 비교는 `MessageDigest.isEqual` 로 타이밍 공격 방어)
- CORS 설정 와일드카드 + credentials 조합 금지 → 화이트리스트
- `.env`, `application-prod.yml` 변경 없는지

#### 성능
- N+1 쿼리 문제
- 불필요한 반복문 내 DB 호출
- 캐싱 기회 누락

#### 테스트
- 테스트가 대상과 같은 모듈에 있는가 (예: UseCase → `-core/src/test`)
- Given-When-Then 패턴 준수
- `@DisplayName` 작성
- 명명 패턴: `{메서드}_{시나리오}_{결과}`

#### CI/CD
- `.github/workflows/*.yml` path filter 에 **새 모듈** 이 빠지지 않았는지 (`*-shared`, `*-domain`, `*-infra` 추가 포함)

### 3단계: 리뷰 결과 보고

다음 형식으로 분석 결과를 정리하여 사용자에게 보여주기:

```
## 코드 리뷰 결과

### 🔴 Critical (즉시 수정 필요) - {n}건
| 파일 | 라인 | 이슈 | 설명 | 수정 방안 |
|------|------|------|------|----------|
| OrderController.java | 42 | 하드코딩 시크릿 | Toss API Key 가 소스에 있음 | 환경변수(`@Value`)로 이동 |
| PaymentService.java | 67 | 평문 토큰 로깅 | JWT 토큰이 log.info 로 출력됨 | MaskingUtil.maskToken() 적용 |

### 🟡 Warning (권장 수정) - {m}건
| 파일 | 라인 | 이슈 | 설명 | 수정 방안 |
|------|------|------|------|----------|
| OrderController.java | 80 | N+1 쿼리 | 반복문 내 DB 호출 | fetch join 또는 batch 사용 |
| OrderCreateUseCase.java | 30 | Service 네이밍 | `*Service` 사용 | `*UseCase` 로 리네임 + `@UseCase` |

### 🔵 Info (개선 제안) - {k}건
| 파일 | 라인 | 이슈 | 설명 | 수정 방안 |
|------|------|------|------|----------|
| PaymentUseCase.java | 120 | 네이밍 개선 | 변수명이 모호함 | data → paymentRequest |

### ✅ 테스트 누락 - {p}건
| 파일 | 설명 | 필요한 테스트 |
|------|------|--------------|
| OrderCreateUseCase.java | 신규 UseCase 추가 | Mockito 단위 테스트 |

### 총 {n+m+k+p}건의 리뷰 포인트 발견
```

**반드시 사용자에게 확인받기:**
- Critical 이슈는 반드시 수정할 것인지
- Warning/Info 중 어떤 것을 수정할 것인지
- 테스트 코드를 지금 작성할 것인지

### 4단계: 이슈 수정
- 사용자가 선택한 이슈들을 순차적으로 수정
- 각 수정 후 간단히 검토
- 수정 완료 후 변경사항 요약

### 5단계: 재검토 (선택)
- 수정 완료 후 사용자에게 재검토 여부 확인
- 재검토 선택 시 1단계부터 다시 수행

### 6단계: 완료 안내
- 리뷰 완료 메시지 출력
- 다음 단계 안내: `/pr-create` 사용 권장
- 수정된 파일 목록 요약

## 주의사항
- **커밋하지 않음**: 이 커맨드는 코드만 수정하고 커밋은 하지 않음
- **사용자 확인 필수**: 자동으로 수정하지 않고 항상 사용자 승인 필요
- **보수적 접근**: 확실한 이슈만 지적하고, 주관적인 의견은 Info 로 분류
- **비즈니스 로직 존중**: 기술적 이슈에 집중, 비즈니스 결정은 사용자에게 맡김
- **보안 이슈는 항상 Critical**: 민감 정보 노출/SQL Injection/하드코딩/예측 가능 ID 는 지체 없이 보고

## 사용 예시
```
# 1. 코드 작성 완료 후
/pr-review

# 2. 리뷰 결과 확인 및 수정 (대화형으로 진행)

# 3. 리뷰 통과 후 PR 생성
/pr-create
```

## 워크플로우 연계
```
코드 작성 → /pr-review (1차 셀프 리뷰) → /pr-create (PR 생성) → /pr-feedback (팀원 리뷰 반영)
```

## 관련 커맨드
- `/pr-create`: PR 생성 워크플로우 자동화
- `/pr-feedback`: PR 리뷰 코멘트 처리 자동화
