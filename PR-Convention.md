# PR Convention

## PR template

### Template 경로
`root/.github/PULL_REQUEST_TEMPLATE.md`

### Template
```
### PR Checklist
-[ ] Commit Convention을 지켰는가
-[ ] 테스트 추가 (for bug fixes / features)
-[ ] Docs 추가 / 업데이트 (for bug fixes / features)

### PR 타입(하나 이상의 PR 타입을 선택해주세요)
-[ ] 기능 추가
-[ ] 기능 삭제
-[ ] 버그 수정
-[ ] 의존성, 환경 변수, 빌드 관련 코드 업데이트

### 반영 브랜치
ex) feat/login -> dev

### 변경 사항
ex) 로그인 시, 구글 소셜 로그인 기능을 추가했습니다.

### 테스트 결과
ex) 베이스 브랜치에 포함되기 위한 코드는 모두 정상적으로 동작해야 합니다.

### issue 번호, 링크
- Issue Number: 
- Link: 

### 리뷰를 원하는 부분


```

## Branch protection rule
- merge 전에 1명 이상에게 코드리뷰 받기
