## URI 명세서

### Users (사용자 정보)

| 메소드 | 경로                 | 설명                |
| ------ | -------------------- | ------------------- |
| POST   | /users               | 회원가입            |
| POST   | /users/login         | 로그인              |
| GET    | /users/notifications | ~~회원 알람 내역 조회~~ |



### Notices (지원공고)

| 메소드 | 경로                                                | 설명                   |
| ------ | -------------------------------------------------- | ---------------------- |
| GET    | /notices/fit?cond_idx=11&request_num=5&exist_num=0 | 맞춤지원사업 목록 조회 |
| GET    | /notices/all?request_num=5&exist_num=0             | 전체지원사업 목록 조회 |
| GET    | /notices/detail/{noticeIdx}                        | ~~지원공고 상세조회~~  |
| POST   | /notices/{noticeIdx}                               | ~~지원공고 추가~~       |
| PUT    | /notices/{noticeIdx}                               | ~~지원공고 활성화/비활성화~~ |



### Conditions (맞춤조건)

| 메소드 | 경로               | 설명          |
| ------ | ----------------- | ------------- |
| GET    | /conds/{cond_idx} | ~~맞춤조건 조회~~ |
| POST   | /conds            | ~~맞춤조건 추가~~ |
| PUT    | /conds/{cond_idx} | ~~맞춤조건 변경~~ |
| DELETE | /conds/{cond_idx} | ~~맞춤조건 삭제~~ |



### 전체 검색 기능

| 메소드 | 경로    | 설명                                                  |
| ------ | ------- | ----------------------------------------------------- |
| GET    | /search | ~~모든 데이터 대상 검색(지원공고, 창업토크, 사업계획서)~~ |


