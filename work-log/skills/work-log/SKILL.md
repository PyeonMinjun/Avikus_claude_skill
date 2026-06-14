---
name: work-log
description: A/S 작업 내용을 자연어로 입력받아 Jira 칸반보드에 자동 반영. Epic 하위 Task를 찾아 내용을 추가하거나 없으면 새로 생성. 비개발자가 읽기 쉬운 형태로 구조화하며 최종 컨펌은 유저가 진행. 선택적으로 Notion 임시 저장 가능.
argument-hint: "[작업 내용 (자연어로 간단히)] [--notion] [--project 프로젝트키]"
allowed-tools: Bash, AskUserQuestion, mcp__claude_ai_Atlassian_Rovo__getVisibleJiraProjects, mcp__claude_ai_Atlassian_Rovo__searchJiraIssuesUsingJql, mcp__claude_ai_Atlassian_Rovo__getJiraIssue, mcp__claude_ai_Atlassian_Rovo__createJiraIssue, mcp__claude_ai_Atlassian_Rovo__editJiraIssue, mcp__claude_ai_Atlassian_Rovo__addCommentToJiraIssue, mcp__claude_ai_Atlassian_Rovo__addWorklogToJiraIssue, mcp__claude_ai_Atlassian_Rovo__transitionJiraIssue, mcp__claude_ai_Atlassian_Rovo__getTransitionsForJiraIssue, mcp__claude_ai_Atlassian_Rovo__getJiraProjectIssueTypesMetadata, mcp__claude_ai_Notion__notion-create-pages, mcp__claude_ai_Notion__notion-search
user-invocable: true
license: MIT
---

# /work-log — A/S 작업 내용을 Jira에 자동 반영

원격 작업(RustDesk, AnyDesk 등)을 마친 후 작업 내용을 자연어로 한 줄만 입력하면 Jira 칸반보드를 읽고 적합한 위치에 자동으로 기록합니다.

---

## 전체 흐름

```
① 작업 내용 수집
② 비개발자용 언어로 구조화
③ Jira 보드 조회 (Epic + Task 목록)
④ 매칭 또는 신규 생성 판단
⑤ 미리보기 출력 → 유저 컨펌
⑥ Jira 반영 (+ 선택 시 Notion 저장)
```

---

## Step 1 — 작업 내용 수집

인수(args)가 있으면 그것을 작업 내용으로 사용한다.  
인수가 없으면 `AskUserQuestion`으로 묻는다:

> "오늘 어떤 작업 하셨어요? 간단히 말씀해주세요. (예: ABC고객사 로그인 오류 수정 + 서버 재시작)"

여러 고객사나 여러 작업이 나열되면 각각 분리해서 처리한다.

**`--notion` 플래그**가 있으면 Jira 반영 후 Notion에도 동일 내용을 임시 저장한다.  
**`--project 키`** 플래그가 있으면 해당 Jira 프로젝트 키를 우선 사용한다.

---

## Step 2 — 비개발자용 언어로 구조화

입력된 작업 내용을 아래 기준으로 변환한다:

- 기술 용어는 일반인이 이해할 수 있는 말로 풀어 쓴다
  - "DB 백업 설정 변경" → "데이터 자동 백업 주기 조정"
  - "로그인 인증 오류 수정" → "로그인이 안 되던 문제 원인 파악 및 수정 완료"
  - "서버 재시작" → "서비스 재가동 후 정상 작동 확인"
- 완료 작업은 명확하게 "완료" 표현으로 끝낸다
- 작업 유형을 분류한다: `[유지보수]`, `[장애대응]`, `[기능추가]`, `[설정변경]`, `[점검]`
- 고객사명이 언급되면 반드시 포함한다

구조화 결과 예시:
```
[장애대응] ABC고객사
• 로그인 인증 오류 원인 파악 및 수정 완료
• 데이터 자동 백업 주기 조정
• 서비스 재가동 후 정상 작동 확인
```

---

## Step 3 — Jira 보드 조회

### 3-1. 프로젝트 목록 확인
`--project` 플래그가 없으면 `getVisibleJiraProjects`로 접근 가능한 프로젝트 목록을 가져온다.  
프로젝트가 여러 개면 작업 내용의 고객사명 또는 키워드로 가장 관련성 높은 프로젝트를 추론한다.  
추론이 어려우면 `AskUserQuestion`으로 "어느 Jira 프로젝트인가요?" 묻는다.

### 3-2. Epic 목록 조회
```
JQL: project = "{프로젝트키}" AND issuetype = Epic AND statusCategory != Done ORDER BY updated DESC
```
최근 업데이트된 Epic 목록을 가져온다.

### 3-3. 관련 Task 조회
작업 내용 키워드(고객사명, 작업 유형 등)로 기존 Task를 검색한다:
```
JQL: project = "{프로젝트키}" AND issuetype = Task AND statusCategory != Done AND text ~ "{키워드}" ORDER BY updated DESC
```

### 3-4. 매칭 판단 기준
- **기존 Task가 있고 내용이 관련됨** → 해당 Task에 작업 내용을 코멘트 또는 설명에 추가
- **기존 Task가 없거나 관련 없음** → Epic 하위에 새 Task 생성
- **Epic도 없음** → 새 Epic 생성 여부를 유저에게 묻고, 승인 시 생성 후 Task 추가

---

## Step 4 — 미리보기 출력

유저에게 다음 형태로 보여준다:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📋 Jira 반영 예정 내용
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
프로젝트: [PROJECT-KEY] 프로젝트명
Epic:     [EPIC-123] A/S 유지보수 - 2026년 6월

[기존 Task에 추가하는 경우]
Task:     [TASK-456] ABC고객사 정기 점검
작업:     코멘트 추가

[새 Task를 만드는 경우]
Task:     (신규 생성)
제목:     [장애대응] ABC고객사 로그인 오류 대응
작업:     Epic EPIC-123 하위에 생성 후 Done 처리

작업 내용:
• 로그인 인증 오류 원인 파악 및 수정 완료
• 데이터 자동 백업 주기 조정
• 서비스 재가동 후 정상 작동 확인
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅ Jira에 반영할까요? (확인 / 수정사항 말씀해주세요)
```

유저가 수정사항을 말하면 반영 후 다시 미리보기를 보여준다.  
"응", "ㅇㅇ", "확인", "ok", "y" 등의 긍정 응답이면 Step 5로 진행한다.

---

## Step 5 — Jira 반영

### 기존 Task에 추가하는 경우
`addCommentToJiraIssue`를 사용해 구조화된 작업 내용을 코멘트로 추가한다.  
코멘트 형식:
```
[작업일: 2026-06-14]

[장애대응] ABC고객사
• 로그인 인증 오류 원인 파악 및 수정 완료
• 데이터 자동 백업 주기 조정
• 서비스 재가동 후 정상 작동 확인
```

### 새 Task를 생성하는 경우
`createJiraIssue`로 Task를 생성한다:
- `issuetype`: Task
- `parent`: 해당 Epic 키
- `summary`: "[작업유형] 고객사명 + 핵심 내용" (30자 이내)
- `description`: 구조화된 전체 작업 내용

생성 후 `transitionJiraIssue`로 상태를 처리한다:
- 작업이 완료된 경우: `Done` 상태로 전환
- 진행 중인 경우: `In Progress` 상태로 전환

---

## Step 6 — Notion 저장 (선택)

`--notion` 플래그가 있을 때만 실행한다.  
`notion-create-pages`로 임시 페이지를 생성한다:
- 제목: `[work-log] YYYY-MM-DD 작업 기록`
- 내용: 구조화된 작업 내용 전체
- Jira Task 링크 포함

---

## 완료 메시지

```
✅ 완료!
- Jira: [TASK-456] 업데이트됨 → {Jira URL}
- Notion: (저장된 경우) → {Notion URL}
```

---

## 주의사항

- Jira Cloud는 OAuth 인증이 Atlassian Rovo MCP를 통해 자동 처리됨
- JQL 검색 결과가 없어도 오류를 내지 말고 "새 Task 생성"으로 fallback
- 고객사명이 없으면 "일반 A/S 작업"으로 처리
- 작업 내용이 여러 고객사에 걸쳐 있으면 고객사별로 개별 Task를 생성
- 유저가 "취소"라고 하면 아무것도 반영하지 않고 종료
