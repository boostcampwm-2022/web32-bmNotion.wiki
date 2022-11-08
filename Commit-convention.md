# commit convention

## Commit message convention

```
type: 제목
(한 줄 띄워 분리)
body
(한 줄 띄워 분리)
footer
```
type - 커밋 타입

body - 설명, 무엇을 왜 했는지 작성

footer - issue ID 명시

## Commit Types

```
feat - 새로운 기능 추가
fix - 버그를 고친 경우
design - css 등 사용자 UI 디자인 변경
style - 코드 포맷 변경, 세미 콜론 누락 등
refactor - 리팩토링
comment - 주석 추가 및 변경
docs - 문서를 수정한 경우
test - 테스트 추가, 테스트 리팩토링
chore - 빌드 태스크 업데이트. 패키지 매니저를 설정하는 경우
rename - 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우
remove - 파일을 삭제하는 작업만 수행한 경우
!breaking change - 커다란 API 변경, DB 테이블 변경, 급하게 치명적인 버그를 고쳐야 하는 경우
```