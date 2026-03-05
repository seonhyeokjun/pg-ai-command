# GitHub Issue 조회

GitHub CLI로 현재 저장소의 이슈를 빠르게 조회하는 커맨드입니다.
주요 목적은 **조회 위주 워크플로우**로, 조회 결과를 바로 판단/선택할 수 있도록 합니다.

## 인자
- `$ARGUMENTS`: 추가 인자
  - 단독 사용 시 기본 동작: 내 담당 오픈 이슈 조회
- `-a, --assignee <사용자|@me>`: 담당자. `@me`는 로그인 사용자
- `-s, --state <상태>`: 상태 (open, closed, all) 기본 `open`
- `-l, --label <라벨>`: 라벨 필터
- `-q, --query <검색어>`: 제목/내용 검색어
- `-n, --limit <숫자>`: 조회 개수 (기본 20, 최대 100)
- `--sort <컬럼>`: 정렬 기준 (created, updated, comments) 기본 `updated`
- `-f, --format <table|json>`: 출력 형식

## 사용법

- `/github-issue`
  - 현재 저장소의 내 담당 오픈 이슈 조회 (최근 업데이트 순)

- `/github-issue -a @me -n 30`
  - 내 담당 이슈 최근 30건 조회

- `/github-issue -q "결제" -s open -n 10`
  - "결제" 검색어가 들어간 오픈 이슈 10건 조회

- `/github-issue -l bug -s open`
  - bug 라벨이 붙은 오픈 이슈 조회

## 워크플로우

### 1단계: 입력 파싱
- 인자를 파싱하고 누락 값은 기본값 적용

### 2단계: 이슈 조회
- `gh issue list` 명령어로 이슈 조회
- 필터 조건: assignee, state, label, query
- 기본 정렬: `updated desc`

### 3단계: 결과 출력

기본 출력 형식:
```
| # | 제목 | 상태 | 담당자 | 라벨 | 업데이트 |
|---|------|------|--------|------|----------|
| 42 | 결제 API 타임아웃 처리 | open | @seonhyeokjun | bug | 2시간 전 |
```

### 4단계: 상세 조회 (선택)
- 사용자가 번호를 선택하면 해당 이슈의 상세 내용 표시
- `gh issue view {번호}` 실행

## 커맨드 규칙
- **조회만 수행**: 이슈 생성/수정/상태변경/닫기는 하지 않음
- 응답은 간결하게, 핵심 정보만 노출
- 동일 요청은 동일 형식으로 일관 제공

## 사용 예시
```
/github-issue                          # 내 담당 오픈 이슈
/github-issue -l enhancement           # enhancement 라벨 이슈
/github-issue -q "Flyway" -s all       # Flyway 관련 전체 이슈
/github-issue -a @me -f json           # JSON 형식 출력
```
