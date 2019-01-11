## URI 명세서

### Users (사용자 관련)

| 메소드 | 경로                          | 설명                               |
| ------ | ----------------------------- | ---------------------------------- |
| POST   | /users                        | 회원가입                           |
| POST   | /users/login                  | 로그인                             |
| DELETE | /users                        | 회원탈퇴                           |
| GET    | /users/edit                   | 회원정보 조회                      |
| PUT    | /users/edit                   | 회원정보 변경                      |
| PUT    | /users/picture                | 프로필사진 변경                    |
| DELETE | /users/picture                | 프로필사진 삭제                    |
| GET    | /users/myinfo                 | 유저의 마이페이지 메인 정보 조회   |
| GET    | /users/cond                   | 유저의 맞춤조건 현황 조회          |
| GET    | /users/noticelist             | 유저의 스크랩한 지원사업 목록 조회 |
| GET    | /users/alert                  | 유저의 알람설정 현황 조회          |
| PUT    | /users/alert/cond             | 유저의 맞춤조건 알람설정 토글      |
| PUT    | /users/alert/talk             | 유저의 창업토크 알람설정 토글      |
| GET    | /users/notification           | 유저의 알람함 조회                 |
| GET    | /users/notification/unchecked | 유저의 읽지않은 알람함 개수 조회   |



### Notices (지원사업 공고)

| 메소드 | 경로                 | 설명                            |
| ------ | -------------------- | ------------------------------- |
| GET    | /notices/count       | (맞춤or전체) 지원사업 개수 조회 |
| GET    | /notices/list        | (맞춤or전체) 지원사업 목록 조회 |
| GET    | /notices/detail      | 지원사업 상세 조회              |
| GET    | /notices/scrap       | 스크랩 여부 조회                |
| PUT    | /notices/scrap       | 스크랩 설정/해제 토글           |



### Conds (맞춤조건)

| 메소드 | 경로                   | 설명                         |
| ------ | ---------------------- | ---------------------------- |
| GET    | /conds                 | 맞춤조건 조회                |
| POST   | /conds                 | 맞춤조건 추가                |
| PUT    | /conds/{condIdx}       | 맞춤조건 변경                |
| DELETE | /conds/{condIdx}       | 맞춤조건 삭제                |
| PUT    | /conds/count           | 맞춤조건으로 공고 개수 확인  |
| PUT    | /conds/alert/{condIdx} | 맞춤조건 알람 설정/해제 토글 |



### Search (검색)

| 메소드 | 경로                        | 설명                                                 |
| ------ | --------------------------- | ---------------------------------------------------- |
| GET    | /search/notices             | 모든 지원사업공고 대상으로 검색                      |
| GET    | /search/notices/count       | 모든 지원사업공고 대상으로 검색 결과의 개수 조회     |
| GET    | /search/log                 | 최근 검색어 기록 조회                                |
| DELETE | /search/log/{order}         | 최근 검색어 기록 삭제                                |
| GET    | /search/notices/scarp       | 스크랩한 지원사업공고 대상으로 검색                  |
| GET    | /search/notices/scarp/count | 스크랩한 지원사업공고 대상으로 검색 결과의 개수 조회 |



### Admin (관리자 모드)

| 메소드 | 경로                                  | 설명                               |
| ------ | ------------------------------------- | ---------------------------------- |
| GET    | /admin                                | 관리자 웹페이지 메인               |
| GET    | /admin/log                            | 서버 로그 확인 웹페이지            |
| GET    | /admin/notices                        | 지원사업 공고 리스트 웹페이지      |
| GET    | /admin/notices/add                    | 지원사업 공고 추가 팝업창 웹페이지 |
| POST   | /admin/notices/add                    | 지원사업 공고 추가                 |
| PUT    | /admin/notices/invalidate/{noticeIdx} | 지원사업 비활성화                  |
| GET    | /notices/detail/{noticeIdx}           | 지원사업 공고 상세조회 팝업창      |

