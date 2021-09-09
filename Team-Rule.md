# Team Rule

## 1. 생활 규칙(routine)
* am 10:00 회의 진행, 금일 해야할 일 정리
  * 필수!!!
* 12:00 점심 시간 (1시간)
* 17:00 저녁 시간 (1시간)
* 17:00 금일 코드 리뷰 + [(월,목) -> KPT 팀회고 작성]
  * 유동적으로


## 2. Git Branch 규칙
(Dev Branch에서) $git checkout -b [페이지]
> 예시: $git checkout -b Workspace


## 3. Commit 규칙
[Action][task card number]: [optional message]
- action : add(추가), mod(수정), del(삭제)
> 예시: [Add][#6]: 회원가입 기능추가
> [TASK] 로그인, 로그아웃, 회원가입 #6


## 4. Task Card 제목 규칙
[Client or Server] [마일스톤] - 작업 내용
> 예시: [Client] [Common] - Board Page 게시판 추가


## 5. npm & node & express & react version
* npm: v6.14.13
* node: v14.17.5
* express: v.4.17.1
* react: v17.0.2
* prettier : v7.1.1.


## 6. 변수이름 형식
### Client
className 규칙
1. 지금 작업하는 page를 className에 붙이기 : login_loginform-box, search_searchform-box
2. click event 변수명, button이름에 Handler 붙이기 : loginBtnHandler, searchBtnHandler, signupBtnHandler
3. state 변수명, setstate에서 set 다음 꼭 대문자로 만들기 : [name, serName]


### Server
1. 행위에 대한 명확한 설명을 짧고 간결하게 : addToFri, addPost, loginRequest, signupRequest, accessToken