# IROVEN 테스트 작성 표준

IROVEN 백엔드 팀의 테스트 작성 표준입니다.
테스트 코드 작성, 전략 선택, 검증 패턴 적용 시 이 규칙을 따라주세요.

## 테스트 환경

- **Framework**: JUnit 5
- **Assertion**: AssertJ
- **Mocking**: Mockito
- **DB Testing**: H2 인메모리 + Flyway OFF

```java
@ActiveProfiles("test")
```

```yaml
# application-test.yml
spring:
  datasource:
    url: jdbc:h2:mem:testdb
    driver-class-name: org.h2.Driver
  jpa:
    hibernate:
      ddl-auto: create-drop
  flyway:
    enabled: false
```

## 테스트 유형 선택 가이드

```
API 엔드포인트?        → @WebMvcTest (Controller 테스트)
Repository/QueryDSL?  → @DataJpaTest (Repository 테스트)
Service 비즈니스 로직?  → Mockito 단위 테스트 (기본 선택)
여러 서비스 통합?       → @SpringBootTest (최소화)
도메인 로직 (POJO)?    → 순수 JUnit 테스트
```

**기본은 Mockito 단위 테스트, 꼭 필요할 때만 통합 테스트**

통합 테스트가 필요한 경우:
1. 금전 처리 (입금/출금/결제/환불)
2. 트랜잭션 롤백 검증 필수
3. 여러 테이블 데이터 정합성 검증
4. DB 제약조건(Unique/FK) 검증
5. 복잡한 상태 전이 (3단계 이상)
6. Kafka 이벤트 발행/소비 검증
7. 3개 이상 서비스 협력

## Given-When-Then 패턴 (필수)

```java
@Test
@DisplayName("파일 업로드 - 성공")
void uploadFile_ValidFile_Success() {
    // given
    MultipartFile file = new MockMultipartFile("file", "test.jpg", "image/jpeg", "content".getBytes());
    when(storageService.upload(any(), any())).thenReturn("s3://bucket/test.jpg");

    // when
    FileInfo result = fileService.uploadFile(file, "uploads");

    // then
    assertThat(result).isNotNull();
    assertThat(result.getFileName()).isEqualTo("test.jpg");
    verify(storageService, times(1)).upload(any(), any());
}
```

## 테스트 명명 규칙

### 클래스
```java
class FileServiceTest                     // Service 단위 테스트
class FileControllerTest                  // Controller 테스트
class FileInfoRepositoryTest              // Repository 테스트
class FileServiceIntegrationTest          // 통합 테스트
```

### 메서드
```java
// 패턴: {메서드명}_{시나리오}_{예상결과}
void uploadFile_ValidFile_Success()
void uploadFile_EmptyFile_ThrowsException()
void getFileInfo_FileNotFound_ThrowsFileNotFoundException()
```

## 테스트 유형별 예시

### Service 단위 테스트 (Mockito)
```java
@ExtendWith(MockitoExtension.class)
@DisplayName("FileService 단위 테스트")
class FileServiceTest {
    @Mock private FileInfoRepository fileInfoRepository;
    @Mock private StorageService storageService;
    @InjectMocks private FileService fileService;
}
```

### Controller 테스트 (@WebMvcTest)
```java
@ActiveProfiles("test")
@WebMvcTest(FileController.class)
class FileControllerTest {
    @Autowired private MockMvc mockMvc;
    @MockBean private FileService fileService;
}
```

### Repository 테스트 (@DataJpaTest)
```java
@ActiveProfiles("test")
@DataJpaTest
class FileInfoRepositoryTest {
    @Autowired private FileInfoRepository fileInfoRepository;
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
assertThatThrownBy(() -> fileService.getFileInfo(999L))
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

## 체크리스트

- [ ] `@ActiveProfiles("test")` 적용되었는가?
- [ ] Given-When-Then 패턴을 따르는가?
- [ ] `@DisplayName`으로 테스트 의도가 명확한가?
- [ ] 메서드명이 `{메서드}_{시나리오}_{결과}` 패턴인가?
- [ ] AssertJ로 검증하는가?
- [ ] Service 테스트: `@ExtendWith(MockitoExtension.class)` + `@Mock` + `@InjectMocks`
- [ ] Controller 테스트: `@WebMvcTest` + `@MockBean`
- [ ] Repository 테스트: `@DataJpaTest`
