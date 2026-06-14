# work-log

A/S 작업 내용을 자연어로 입력하면 Jira 칸반보드를 자동 조회해서 Task에 반영하는 Claude Code 스킬.

## 설치

### 방법 1 — GitHub에서 설치 (다른 Claude Code에서 사용할 때)

```bash
/plugin marketplace add <GitHub유저명>/work-log
/plugin install work-log@<마켓플레이스명>
/reload-plugins
```

### 방법 2 — 로컬 설치 (이 스킬 파일을 직접 가진 경우)

1. 이 폴더를 클론하거나 복사
2. `installed_plugins.json`에 아래 항목 추가:

```json
"work-log@local": [
  {
    "scope": "user",
    "installPath": "/절대경로/.claude-cache/work-log/1.0.0",
    "version": "1.0.0",
    "installedAt": "2026-06-14T00:00:00.000Z",
    "lastUpdated": "2026-06-14T00:00:00.000Z"
  }
]
```

3. 캐시 디렉토리에 파일 복사:
```bash
mkdir -p ~/.claude/plugins/cache/local/work-log/1.0.0
cp -r .claude-plugin ~/.claude/plugins/cache/local/work-log/1.0.0/
cp -r skills ~/.claude/plugins/cache/local/work-log/1.0.0/
```

4. Claude Code에서 `/reload-plugins` 실행

## 사용법

```bash
# 기본 사용
/work-log ABC고객사 로그인 오류 수정하고 서버 재시작함

# Notion에도 저장
/work-log ABC고객사 DB 백업 설정 변경 --notion

# 특정 Jira 프로젝트 지정
/work-log XYZ고객사 화면 오류 수정 --project MYPROJECT

# 인수 없이 실행 (대화형으로 입력)
/work-log
```

## 필요 조건

- Claude Code에 Atlassian Rovo MCP 연결 (Jira Cloud 인증 자동 처리)
- Notion MCP 연결 (--notion 옵션 사용 시)

## 흐름

```
작업 내용 입력 (자연어)
    ↓
비개발자용 언어로 구조화
    ↓
Jira 칸반보드 조회 (Epic + Task)
    ↓
기존 Task 매칭 or 신규 생성 판단
    ↓
미리보기 출력 → 유저 컨펌
    ↓
Jira 반영 + 상태 변경
(선택) Notion 임시 저장
```
