# pg-ai-command

IROVEN 개발팀을 위한 AI 커맨드 저장소입니다.
Claude Code, Cursor, Codex에서 사용할 수 있는 슬래시 커맨드를 제공합니다.

## 설치

### 원라인 설치

```bash
# Claude Code - Backend 커맨드 설치
curl -sL https://raw.githubusercontent.com/seonhyeokjun/pg-ai-command/main/install.sh | bash -s -- claude backend

# Claude Code - Common 커맨드 설치
curl -sL https://raw.githubusercontent.com/seonhyeokjun/pg-ai-command/main/install.sh | bash -s -- claude common

# Cursor - Backend 커맨드 설치
curl -sL https://raw.githubusercontent.com/seonhyeokjun/pg-ai-command/main/install.sh | bash -s -- cursor backend

# Cursor - Common 커맨드 설치
curl -sL https://raw.githubusercontent.com/seonhyeokjun/pg-ai-command/main/install.sh | bash -s -- cursor common

# Codex - Common 커맨드 설치
curl -sL https://raw.githubusercontent.com/seonhyeokjun/pg-ai-command/main/install.sh | bash -s -- codex common
```

### 수동 설치

```bash
git clone https://github.com/seonhyeokjun/pg-ai-command.git
cp pg-ai-command/claude/backend/*.md ~/.claude/commands/
cp pg-ai-command/claude/common/*.md ~/.claude/commands/
```

## 커맨드 목록

### Claude Code

#### Backend (7개)

| 커맨드 | 설명 |
|--------|------|
| `/pr-review` | PR 생성 전 IROVEN 코딩 표준 기반 셀프 리뷰 |
| `/pr-create` | 브랜치 생성 → 커밋 → 푸시 → PR 생성 워크플로우 |
| `/pr-feedback` | PR 리뷰 코멘트 분석 및 반영 |
| `/api-design` | API 설계, DTO, 패키지 구조 표준 |
| `/error-handling` | 예외 처리, StatusCode, GlobalExceptionHandler 표준 |
| `/database-schema` | Flyway, JPA Entity, QueryDSL, 트랜잭션 표준 |
| `/test-writing` | 테스트 전략, Given-When-Then, Mockito/AssertJ 표준 |

#### Common (3개)

| 커맨드 | 설명 |
|--------|------|
| `/code-review` | PR 코드 리뷰 체크리스트 |
| `/git-conventions` | Git 커밋 메시지, 브랜치 전략, PR 규칙 |
| `/github-issue` | GitHub Issue 조회 (팀/상태/라벨 필터) |

### Cursor

#### Backend (2개)

| 커맨드 | 설명 |
|--------|------|
| `/commit` | gitmoji 기반 커밋 메시지 생성 (한글) |
| `/pr` | GitHub PR 자동 생성 |

#### Common (3개)

| 커맨드 | 설명 |
|--------|------|
| `/clean-docs-structure` | 문서 구조 분석 가이드 |
| `/clean-docs-refine` | 문서 문장 다듬기 가이드 |
| `/clean-docs-category` | 문서 유형 분류 가이드 |

### Codex

#### Common (1개)

| 커맨드 | 설명 |
|--------|------|
| `/github-issue` | GitHub Issue 조회 (read-only) |

## 워크플로우

```
코드 작성 → /pr-review (셀프 리뷰) → /pr-create (PR 생성) → /pr-feedback (리뷰 반영)
```

## 기술 스택 기준

- Java 25 + Spring Boot 4.x
- JPA/Hibernate + QueryDSL
- MySQL 8.0+ + Flyway
- Kafka, Redis, JWT
- JUnit 5 + Mockito + AssertJ
