## 눈에 띄는 버그

- **‘childNodes’**  Cannot read properties of undefined

key의 역할 => 리액트는 필요한것만 교체하고자 (렌더링하고자) 노력한다 => key가 무엇을 교체할것인지 더 확실하게 해준다

## 해야 될 일

### frontend

- build 로직 구성 → Index.html
- Top, Sidbar 포지션 문제(UI)
- 사이드바 리렌더링
- 제목 엔터
- 아이디 ⇒ sha256(userid+date) 그냥 아이디어
- `Paste`(ctrl + v)
    - 현재 `이미지` 붙여넣기에 집중 & 그외 상황에 대해서는 컨트롤 X ⇒ 어떻게 할것인지 고찰 후 반영 필요
    - 아마 해야될 흐름 ⇒ paste가 일어날때, 정확히 어떤 것들이 일어나는지 체크한다.
    - ⇒ 필요하다면 `디폴트 paste 동작`을 막고, `상황에 따라 필요한 작업만 일어나도록` 한다.

### backend

- 서버 재구성 → 좋은거로 바꾸자
- bulk ⇒ 결국 여러번 한번으로 변경

## 토요일 숙제

- 정현우
    - 아이디
    - 블럭 삭제 로직
    - mongo db 페이지 업데이트 로직
- 전인성
    - 새로고침시 페이지 유지
    - 실시간 통신
    - 서버 재구성
- 장현준
    - `paste 동작`
- 김현호
    - 드래그 좌표 버그 수정
    - top bar, side bar UI
    - 제목 엔터 버그 수정
    - childNodes 버그 수정