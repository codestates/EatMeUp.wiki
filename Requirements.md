# Client


## Bare minimum requirements

### 1. 로그인
- 로그인 요청에 서버에 보내기
- 로그인 유무에 따른 nav바 상태 변경
- 에러메시지 띄우기

### 2. 로그아웃
- 로그아웃요청에 따른 nav바 상태 변경
- 로그아웃 요청 서버에 보내기

### 3. 회원가입
- 유효성 검사 기능 구현
- 에러메시지 띄우기

### 4. 유저정보
- read : 유저정보요청 서버에서 전달받기
- update : 유저정보 수정요청 서버에 보내기
- delete : 유저정보 삭제요청 서버에 보내기
- 프로필사진 이미지 업로드 기능 구현

### 5. 식재료
- create : 유저가 냉장고에 추가한 식재료 정보 저장 서버로 요청
- read : 냉장고에 포함된 식재료 정보 서버로 전달받기
- update : 식재료 정보 수정 서버로 요청
- delete : 냉장고에 있던 식재료 삭제 서버로 요청
- 신선/보통/위험에 따른 필터링 기능 구현
- drag and drop가능 구현(냉장고 정리)
- 모달창 구현
- 이미지 업로드 기능 구현

### 6. 레시피
- 서버로 모든 레시피 요청보내고 응답받기
- 레시피 카드 다양한 레이아웃 구현하기
- 좋아요 기능 만들기
- 각각의 레시피에 대한 정보 응답받기

### 6. 포스트(유저레시피)
- create : 유저가 작성한 레시피저장 서버에 요청
- read : 레시피 정보 전달 서버에 요청
- update : 레시피 정보 수정 서버에 요청
- delete : 레시피 삭제 서버에 요청
- 이미지 업로드 기능 구현

## 7. 랜딩페이지
- css와 스크립트를 이용한 멋진 소개글 만들기

## Advanced
- follow / following 기능
- 유통기한이 얼마남지 않은 재료에 대한 알림 설정해주기 
- 레시피 별 필터링 구현하기
- 관리자 페이지 구현하기

## Nightmare
- 마켓 연동하기


# Server


## Bare minimum requirements

### 1. 로그인
- DB에 입력한 유저정보(id, password) -> id로 토큰생성 **accessToken, refreshToken**
- 로그인한 유저의 DB에 **refreshToken** **넣어주기**
- DB에 입력한 유저정보(id, password)와 일치하면 응답으로 유저데이터와 'ok' 보내주기

### 2. 로그아웃
- 요청한 유저를 DB에서 찾아 **refreshToken** **Null로 바꿔주기
- **Cookie**의 **refreshToken, accessToken Null로 바꿔주기

### 3. 회원가입
- create : 요청이 오면(id, password, email, name) DB에 저장 - 성공하면 응답으로 'ok'

### 4. 유저정보
- read : 유저정보 전달
- update : 유저정보 수정 (username, avartar)
- delete : 유저정보 삭제 (계정)

### 5. 식재료
- create : 유저가 냉장고에 추가한 식재료 정보 저장
- read : 냉장고에 포함된 식재료 정보 전달
- update : 식재료 정보 수정
- delete : 냉장고에 있던 식재료 삭제

### 6. 레시피
- create : 요리 레시피 API 활용하여 DB에 데이터 추가 
- read : 레시피 데이터 전달

### 6. 포스트(유저레시피)
- create : 유저가 작성한 레시피 저장
- read : 레시피 정보 전달
- update : 레시피 정보 수정
- delete : 레시피 삭제


## Advanced
- 게스트 로그인
- 식단 관리
- 유저정보 삭제시 유저가 작성했던 포스트도 함께 삭제
- follow / following 기능
- 관리자 : 요리 레시피 API 호출하여 신규 레시피 DB 업데이트


## Nightmare
- 냉장고 : 마켓 연동 구현