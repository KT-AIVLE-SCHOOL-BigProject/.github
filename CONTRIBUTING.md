# Git Convention

## 1. Branch Convention

| Branch | Description |
|---|---|
| main | 안정적인 통합 코드 관리 |
| feat | 새로운 기능 개발 |
| fix | 버그 및 오류 수정 |
| refactor | 코드 리팩토링 |
| docs | 문서 작성 및 수정 |
| chore | 환경설정 및 기타 작업 |
| test | 테스트 코드 작성 및 수정 |
| ci | CI/CD 관련 작업 |

### Naming Rule

    type/name_issue-number

### Example

    feat/heejin_12
    fix/heejin_23
    docs/heejin_20
    chore/heejin_18

## 2. Commit Convention

| Type | Description |
|---|---|
| feat | 새로운 기능 추가 |
| fix | 버그 수정 |
| refactor | 기능 변경 없는 코드 개선 |
| docs | 문서 작성 및 수정 |
| style | 코드 포맷 수정 |
| design | UI 및 CSS 디자인 수정 |
| test | 테스트 코드 작성 및 수정 |
| chore | 환경설정 및 기타 작업 |
| build | 빌드 및 의존성 관련 작업 |
| ci | CI/CD 설정 변경 |
| perf | 성능 개선 |
| revert | 이전 변경사항 되돌리기 |

### Commit Message

    type: 작업 내용 (#이슈번호)

### Example

    feat: 로그인 기능 구현 (#12)
    fix: 데이터 조회 오류 수정 (#15)
    docs: API 명세서 작성 (#20)
    chore: 프로젝트 초기 환경 설정

### Commit Rules

- 작업 단위별로 커밋합니다.
- 커밋 메시지는 변경 목적을 명확하게 작성합니다.
- 서로 다른 작업을 하나의 커밋에 포함하지 않습니다.
- 민감정보 및 환경변수 파일을 커밋하지 않습니다.

## 3. Issue Convention

- 작업 시작 전 Issue를 생성합니다.
- Issue 제목에 작업 유형을 명시합니다.
- 담당자와 작업 내용을 명확하게 작성합니다.
- 작업 완료 조건을 정의합니다.

## 4. Pull Request Convention

- Issue 단위로 Pull Request를 생성합니다.
- 관련 Issue를 연결합니다.
- 변경사항과 테스트 결과를 작성합니다.
- 최소 1명 이상의 팀원 리뷰를 권장합니다.
- 리뷰 완료 후 Merge를 진행합니다.

## 5. Collaboration Workflow

1. Issue 생성
2. Branch 생성
3. 기능 개발 및 Commit
4. Pull Request 생성
5. Code Review
6. Merge
7. Issue 종료
