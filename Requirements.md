# Client


## Bare minimum requirements

### 1. 랜딩페이지
- 스크롤링에 따라 기능 짤 & 설명
- 

### 2. 로그인 / 회원가입 페이지
- 모달창 구현
- 유효성 검사
- 에러메시지 처리

### 3. 냉장고 메인 페이지
- 드래그 앤 드랍 구현
- 신선 / 보통 / 위험 필터링
- 유통기한 관리 구현 -> (유통기한 유무) ? 남은 유통기한 (D-@, D+@) : 등록한 날짜 기준(+@)

### 4. 냉장고 식재료 상세(수정 / 삭제) 페이지
- 모달창 구현
- 이미지 업로드 구현
- 수정 / 삭제 기능 구현
- Date picker로 날짜 구현

### 5. 식재료 추가 / 페이지
- 모달창 구현
- 이미지 업로드 구현

### 6. 레시피 메인 페이지
- 
- 

### 7. 레시피 상세 페이지
- 이미지 유무에 따른 화면 구성 변화
- Like 기능 구현

### 8. 마이 페이지
- 회원정보 보기 버튼 구현
- 포스팅한 레시피 미리보기 구현
- Like한 레시피 미리보기 구현

### 9. 레시피 포스팅 페이지
- 이미지 업로드
- 레시피 추가 / 수정 / 삭제 기능
- HashTag 추가 / 삭제 기능
- 에디터 구현

### 10. 레시피 즐겨찾기 페이지
- Like한 레시피 보기 구현

### 11. 회원정보 페이지
- 이미지 업로드
- 회원정보 수정 / 삭제 기능


## Advanced
- follow / following 기능


## Nightmare
- 냉장고 : 마켓 연동 구현
- 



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
- read : API 레시피 데이터 전달

### 6. 포스트(유저레시피)
- create : 유저가 작성한 레시피 저장
- read : 레시피 정보 전달
- update : 레시피 정보 수정
- delete : 레시피 삭제


## Advanced
- 유저정보 삭제시 유저가 작성했던 포스트도 함께 삭제
- follow / following 기능
- 관리자 : 요리 레시피 API 호출하여 신규 레시피 DB 업데이트


## Nightmare
- 냉장고 : 마켓 연동 구현