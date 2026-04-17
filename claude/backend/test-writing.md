# IROVEN 테스트 작성 표준

IROVEN 백엔드 팀의 테스트 작성 표준입니다.
헥사고날 모듈 구조에서 **각 테스트가 어느 모듈에 위치하는지** 가 중요합니다.

## 테스트 환경

- **Framework**: JUnit 5
- **Assertion**: AssertJ
- **Mocking**: Mockito (+ `MockMvc` for controller)
- **통합 DB**: H2 인메모리 + Flyway OFF (또는 Testcontainers MySQL)

```java
@ActiveProfiles("test")
```

```yaml
# application-test.yml (진입점 모듈: api/batch)
spring:
  datasource:
    url: jdbc:h2:mem:testdb;MODE=MySQL;DB_CLOSE_DELAY=-1
    driver-class-name: org.h2.Driver
  jpa:
    hibernate:
      ddl-auto: create-drop
  flyway:
    enabled: false
```

## 모듈별 테스트 위치

| 테스트 유형 | 모듈 | 대상 |
|------|------|------|
| 도메인 엔티티 단위 테스트 | `{svc}-domain/src/test` | 엔티티 비즈니스 메서드 (상태 전이, 불변식) |
| Repository 테스트 | `{svc}-infra/src/test` | QueryDSL Impl — `@DataJpaTest` + TestContainers or H2 |
| UseCase/Facade 단위 테스트 | `{svc}-core/src/test` | Mockito 기반 비즈니스 로직 |
| Controller 테스트 | `{svc}-api/src/test` | `@WebMvcTest` + `MockMvc` + `@MockBean` |
| 배치 Job 테스트 | `{svc}-batch/src/test` | `@SpringBootTest` 경량 |
| 통합 테스트 (E2E) | `{svc}-api/src/test` | `@SpringBootTest(webEnvironment = RANDOM_PORT)` |

**원칙:** 테스트는 **테스트 대상이 위치한 모듈** 에 둔다.

## 테스트 유형 선택 가이드

```
API 엔드포인트?         → @WebMvcTest (api 모듈)
Repository/QueryDSL?   → @DataJpaTest (infra 모듈)
UseCase/Facade 로직?   → Mockito 단위 테스트 (core 모듈)  ← 기본
도메인 엔티티 규칙?     → 순수 JUnit (domain 모듈)
여러 서비스 통합?       → @SpringBootTest (최소화)
```

**기본은 Mockito 단위 테스트, 꼭 필요할 때만 통합 테스트.**

통합 테스트가 필요한 경우:
1. 금전 처리 (입금/출금/결제/환불/정산)
2. 트랜잭션 롤백 검증 필수
3. 여러 테이블 데이터 정합성 검증
4. DB 제약조건(Unique/FK) 검증
5. 복잡한 상태 전이 (3단계 이상)
6. Kafka 이벤트 발행/소비 검증
7. 3개 이상 서비스 협력 (Saga)

## Given-When-Then 패턴 (필수)

```java
@Test
@DisplayName("파일 업로드 - 성공")
void uploadFile_ValidFile_Success() {
    // given
    MultipartFile file = new MockMultipartFile("file", "test.jpg", "image/jpeg", "content".getBytes());
    when(storageService.upload(any(), any())).thenReturn("s3://bucket/test.jpg");

    // when
    FileInfo result = fileUploadUseCase.upload(file, "uploads");

    // then
    assertThat(result).isNotNull();
    assertThat(result.getFileName()).isEqualTo("test.jpg");
    verify(storageService, times(1)).upload(any(), any());
}
```

## 테스트 명명 규칙

### 클래스
```java
class FileUploadUseCaseTest              // UseCase 단위 (core)
class FileFacadeTest                     // Facade 단위 (core)
class FileControllerTest                 // Controller (api)
class FileInfoRepositoryImplTest         // QueryDSL Impl (infra)
class FileInfoTest                       // 도메인 엔티티 (domain)
class FileUploadIntegrationTest          // 통합 (api)
```

### 메서드
```java
// 패턴: {메서드명}_{시나리오}_{예상결과}
void upload_ValidFile_ReturnsFileInfo()
void upload_EmptyFile_ThrowsException()
void getFileInfo_FileNotFound_ThrowsFileNotFoundException()
void markDeleted_AlreadyDeleted_ThrowsIllegalStateException()
```

## 테스트 유형별 예시

### UseCase 단위 테스트 (Mockito, core 모듈)
```java
@ExtendWith(MockitoExtension.class)
@DisplayName("FileUploadUseCase 단위 테스트")
class FileUploadUseCaseTest {

    @Mock private FileInfoRepository fileInfoRepository;
    @Mock private StorageService storageService;
    @InjectMocks private FileUploadUseCase fileUploadUseCase;

    @Test
    @DisplayName("정상 업로드 시 FileInfo 반환")
    void upload_ValidFile_ReturnsFileInfo() {
        // given / when / then
    }
}
```

### 도메인 엔티티 단위 테스트 (순수 JUnit, domain 모듈)
```java
@DisplayName("FileInfo 도메인 테스트")
class FileInfoTest {

    @Test
    @DisplayName("markDeleted 시 status가 DELETED")
    void markDeleted_ChangesStatus() {
        // given
        FileInfo file = FileInfo.of(mockMultipartFile(), "/path");
        // when
        file.markDeleted();
        // then
        assertThat(file.getStatus()).isEqualTo(FileStatus.DELETED);
    }
}
```

### Controller 테스트 (@WebMvcTest, api 모듈)
```java
@ActiveProfiles("test")
@WebMvcTest(FileController.class)
@DisplayName("FileController 테스트")
class FileControllerTest {

    @Autowired private MockMvc mockMvc;
    @MockBean private FileFacade fileFacade;

    @Test
    @DisplayName("POST /v1/files - 200 반환")
    void uploadFile_ValidRequest_Returns200() throws Exception {
        mockMvc.perform(multipart("/v1/files")
                        .file("file", "content".getBytes()))
                .andExpect(status().isOk());
    }
}
```

### Repository 테스트 (@DataJpaTest, infra 모듈)
```java
@ActiveProfiles("test")
@DataJpaTest
@Import({QueryDslConfig.class, FileInfoRepositoryImpl.class})
@DisplayName("FileInfoRepository 테스트")
class FileInfoRepositoryImplTest {

    @Autowired private FileInfoRepository repository;

    @Test
    @DisplayName("filePath로 조회")
    void findByFilePath_Returns() {
        // ...
    }
}
```

## AssertJ 검증 패턴

```java
// 단일 값
assertThat(response).isNotNull();
assertThat(response.fileName()).isEqualTo("test.jpg");

// 컬렉션
assertThat(files).hasSize(3);
assertThat(files).extracting(FileInfo::getFileName)
        .containsExactlyInAnyOrder("a.jpg", "b.jpg", "c.jpg");

// 예외
assertThatThrownBy(() -> fileQueryUseCase.get(999L))
        .isInstanceOf(FileNotFoundException.class)
        .hasMessageContaining("파일을 찾을 수 없습니다");
```

## Mockito 패턴

```java
when(repository.findById(1L)).thenReturn(Optional.of(entity));
doNothing().when(storageService).delete(any());
verify(repository, times(1)).save(any());
verify(repository).save(argThat(f -> f.getFileName().equals("test.jpg")));
```

## 테스트 픽스처 / 테스트 데이터

- **엔티티 생성**: 실제 정적 팩토리 메서드 호출 (`FileInfo.of(...)`) — 테스트와 운영 코드 모두 같은 경로
- **Reflection 사용 금지**: `@Setter` 가 없으니 리플렉션 유혹 들지만, 대신 **테스트 전용 빌더** 를 엔티티에 추가하거나 Fixture 클래스 작성
- **공통 픽스처**: `src/testFixtures/java/` (Gradle `java-test-fixtures` 플러그인)

## 체크리스트

- [ ] 테스트가 **대상 클래스와 같은 모듈** 에 있는가?
- [ ] `@ActiveProfiles("test")` 가 통합/Controller/Repository 테스트에 적용되었는가?
- [ ] Given-When-Then 패턴을 따르는가?
- [ ] `@DisplayName` 으로 테스트 의도가 명확한가?
- [ ] 메서드명이 `{메서드}_{시나리오}_{결과}` 패턴인가?
- [ ] AssertJ 로 검증하는가?
- [ ] UseCase 테스트: `@ExtendWith(MockitoExtension.class)` + `@Mock` + `@InjectMocks`
- [ ] Controller 테스트: `@WebMvcTest` + `@MockBean`
- [ ] Repository 테스트: `@DataJpaTest` + `@Import` (QueryDSL Impl 수동 등록)
- [ ] 도메인 엔티티 테스트: 순수 JUnit (Spring 컨텍스트 없음)
- [ ] 민감 데이터(토큰/API Key) 가 테스트 픽스처/로그에 포함되지 않는가?
