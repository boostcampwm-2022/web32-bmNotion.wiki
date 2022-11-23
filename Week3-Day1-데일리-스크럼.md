# 11/21 회의록

## 개인 분담 작업
### 김현호

### 전인성

- 인증 API
- TOKEN 관리 로직

### 정현우

- 인증 API
- TOKEN 관리 로직

### 장현준


## 회의 내용
1. 로직 분석

- 블럭 데이터 구조1 (파싱 x)
    - id(임의)
    - type
    - index
    - contents
    - data
- 형식
    - 텍스트 (본문)
        - type : text
        - index: 임의
        - contents: 내용
        - data: null
    - H1
        - type : h1
        - index : 임의
        - contents :  내용
        - data: null
    - H2
        - type : h2
        - index: 임의
        - contents: 내용
        - data: null
    - H3
        - type : h3
        - index: 임의
        - contents: 내용
        - data: null
    - 체크리스트
        - type : checklist
        - index: 임의
        - contents: 내용
        - data: 체크 상태 ?! 유무
    - ul
        - type : unorderedlist
        - index: 임의
        - contents: 내용
        - data: tab 갯수
    - ol
        - type : orderedlist
        - index: 임의
        - contents: 내용
        - data: tab 갯수 && 번호
    - 구분선
        - type : line
        - index: 임의
        - contents: 없음
        - data: 없음
    - 페이지 링크
        - type : page
        - index: 임의
        - contents: title
        - data: link address
    - 이미지
        - type : image
        - index: 임의
        - contents: 없음
        - data: image link
    - 영상 스트리밍 서비스(youtube)
        - type :
        - index:
        - contents:
        - data:
    - 지도
        - type :
        - index:
        - contents:
        - data:
    - 데이터베이스
        - type :
        - index:
        - contents:
        - data:

2. Week3 데모시나리오 작성