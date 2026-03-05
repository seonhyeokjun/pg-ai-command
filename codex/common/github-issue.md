# GitHub Issue 조회

이 커맨드의 목적은 GitHub CLI를 이용해 이슈 조회만 빠르게 수행하는 것입니다.

## 사용 원칙
- 기본 동작은 조회이며, 생성/수정/닫기 같은 쓰기 액션은 수행하지 않는다.
- 기본 출력은 짧고 정렬된 표 형식이다.

## 인자
- `$ARGUMENTS`: 전체 인자 문자열
- 단축 인자:
  - `-a, --assignee <사용자|@me>`
  - `-s, --state <상태>` (open, closed, all)
  - `-l, --label <라벨>`
  - `-q, --query <검색어>`
  - `-n, --limit <숫자>` (기본 20)
  - `--sort <컬럼>` (created, updated, comments) 기본 updated
  - `-f, --format <table|json>` (기본 table)

## 동작

1) `/github-issue` 단독 호출
- assignee 미지정: `@me`
- state 미지정: `open`
- limit 기본 `20`
- 결과: `[#] [Title] [State] [Assignee] [Labels] [Updated]`

2) `/github-issue -a @me -s open -n 30`
- 내 담당 오픈 이슈 30개 조회

3) `/github-issue -q "결제" -f json`
- 검색어 "결제"로 조회, JSON으로 출력

## 파이프라인
1. 인자 파싱
2. 누락 값은 기본값 적용
3. `gh issue list` 쿼리 실행
4. 정렬 후 출력

## 실패 처리
- 인증 문제: `gh auth login` 안내
- 0건: 더 넓은 조건/검색어 변경 제안
- 저장소 미설정: `gh repo set-default` 안내

## 중요
- 이 커맨드는 조회만 수행한다.
- 이슈 생성, 수정, 닫기, 코멘트 등 쓰기 액션은 절대 수행하지 않는다.
