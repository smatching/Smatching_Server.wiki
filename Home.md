## Smatching Server API 안내 위키 홈

Welcome to the Smatching_Server wiki!

URI 명세서, API 명세서를 제공합니다.

-----

## URI 명세서

* [URI 명세서](https://github.com/smatching/Smatching_Server/wiki/URI-%EB%AA%85%EC%84%B8%EC%84%9C) - DB 테이블 구조 및 사용자 기능 관점에서 작성

-----

## API 명세서  
* [API 명세서](https://github.com/smatching/Smatching_Server/wiki#api-%EB%AA%85%EC%84%B8%EC%84%9C) - 클라이언트 뷰 관점에서 작성
* ```기능명 - HTTP Method : Request Data / 정상 Response Data```

### 로그인 화면

* [로그인](https://github.com/smatching/Smatching_Server/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8) - POST : 이메일, 패스워드 / 토큰
* [회원가입](https://github.com/smatching/Smatching_Server/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85) - POST : 닉네임, 이메일, 패스워드 / 닉네임

### 상단 고정바

* ~~[전체 검색](https://github.com/smatching/Smatching_Server/wiki/%EC%A0%84%EC%B2%B4-%EA%B2%80%EC%83%89)~~ - GET : 검색어, 토큰 / 지원사업,창업토크,사업계획서 별로 검색된 결과
* 알람 내역 - GET : 토큰 / 해당 사용자 알람 내역

### 홈 탭

* [메인화면 정보](https://github.com/smatching/Smatching_Server/wiki/%EB%A9%94%EC%9D%B8%ED%99%94%EB%A9%B4-%EC%A0%95%EB%B3%B4)- GET : 토큰(생략가능) / 전체지원사업 4건, 맞춤지원사업 3건(토큰없으면 null), 닉네임(토큰없으면 null)
* [전체지원사업 목록 조회](https://github.com/smatching/Smatching_Server/wiki/%EC%A0%84%EC%B2%B4%EC%A7%80%EC%9B%90%EC%82%AC%EC%97%85-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C) - GET : 요청할 개수, 이미 띄워져있는 개수 / 검색된 전체 개수, 공고정보들

### 맞춤지원 탭

* 맞춤조건 조회 - GET : 
* 맞춤조건 추가 - POST : 
* 맞춤조건 변경 - PUT : 
* 맞춤조건 삭제 - DELETE : 
* 맞춤지원사업 목록 조회 - GET : 맞춤조건 인덱스, 요청할 개수, 이미 띄워져있는 개수 / 검색된 전체 개수, 공고정보들

### 창업토크 탭

* ~~보류~~

### 마이페이지 탭

* 마이페이지 메인 - GET : 토큰 / 이름, 프사 URI, 맞춤지원스크랩 카운트, ~~창업토크스크랩 카운트~~
* 프로필사진 조회 - GET : 토큰 / 프사 URI
* 프로필사진 변경 - PUT : 토큰, 새 프사 파일 / boolean
* 프로필사진 삭제 - DELETE : 토큰 / boolean
* 맞춤지원 스크랩 데이터]() - GET : 토큰, 현재표시중인 개수 / 맞춤지원정보 xx건
* ~~스크랩된 맞춤지원 검색 - GET : 토큰, 검색어 / 검색결과~~
* ~~창업토크 스크랩 데이터 - GET : 토큰, 현재표시중인 개수 / 창업토크글 xx건~~
* ~~스크랩된 창업토크 검색 - GET : 토큰, 검색어 / 검색결과~~

### 사업계획서 탭

* ~~보류~~

### 기타 기능

* 지원사업 상세조회
* 지원사업 스크랩
* 창업토크 스크랩

### 관리자

* 지원사업 추가

-----

