# GitHub Pull Request Generator

현재 브랜치의 변경사항을 분석하여 main 브랜치로 보낼 GitHub Pull Request를 자동 생성 후 원격 저장소에 업로드

## 현재 작업 상태 분석

```bash
git branch --show-current                    # 현재 브랜치명
git fetch origin --prune                     # 원격 최신 상태 갱신
git diff origin/main --name-only             # origin/main과 비교한 수정 파일명
git diff origin/main --stat                  # origin/main과 비교한 파일별 변경 라인 수
git log origin/main..HEAD --oneline          # origin/main 이후 추가된 커밋들
git diff origin/main                         # origin/main과의 상세 차이점 (필요시)
```

## PR 작성 가이드라인

1. 불필요한 섹션은 생략
2. "기능 추가"가 아닌 "사용자 프로필 수정 기능 추가"처럼 구체적으로
3. 실제 확인 가능한 체크리스트만 포함
4. 브랜치명과 커밋 메시지에서 맥락 파악

### 제목 작성 규칙

Conventional Commits 접두사 사용:

- `feat:` - 새로운 기능 추가
- `fix:` - 버그 수정
- `hotfix:` - 긴급 핫픽스
- `refactor:` - 코드 리팩토링
- `test:` - 테스트 케이스
- `docs:` - 문서 수정
- `chore:` - 설정 파일 수정
- `perf:` - 성능 개선

### PR 본문 템플릿

```markdown
## Summary
- 변경 사항 요약 (1-3줄)

## Changes
- [ ] 변경된 파일/기능 목록

## Test Plan
- [ ] 테스트 방법과 결과

## Notes
- 리뷰어가 알아야 할 사항
```

### 분석 방법

1. **현재 브랜치 확인**: `git branch`로 현재 브랜치 파악
2. **변경사항 분석**: `git diff`로 변경된 파일들 확인
3. **파일 유형별 분류**:
   - `.java` → 기능/비즈니스 관련
   - `.sql` → 데이터베이스 관련
   - `.yml`, `.properties` → 설정 관련
   - `.gradle` → 빌드/의존성 관련
   - `*Test.java` → 테스트 관련
   - `.md`, `.txt` → 문서 관련

### 제목 선택 기준

- **새로운 기능 추가** → `feat:`
- **버그 수정** → `fix:`
- **코드 정리/최적화** → `refactor:`
- **긴급 수정** → `hotfix:`
- **테스트 추가** → `test:`

### 주요 변경 사항 작성 팁

- 변경된 파일들의 핵심 기능을 요약
- 사용자에게 미치는 영향 설명
- 기술적 변경사항 간단히 언급
- 새로운 의존성이나 설정 변경사항 포함
