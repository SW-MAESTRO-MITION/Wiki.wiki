# API

아직 못 짠 API: 전대인 정보가져오기(어떻게 할지 더 정리하기), 지도 API는 보류. 계약서 만들기, 결제하기, 싸인하기, push 보류

> candidate_room을 dibs로 변경함. dibs = 찜하다.

## USER

### 유저 회원가입
- method: post
- body: name, password, email, phone_number
- url: user/sign

### 유저 로그인
- method: post
- body: id, password
- url: user/login

### 유저 정보 가져오기
- method: get
- param: user_id
- url: user/:id

### 찜한 방 가져오기
- method: get
- param: user_id
- url: user/:id/dibs

### 방 찜하기
- method: put
- param: room_id
- url: user/dibs/:id/addtion

### 방 찜하기 취소
- method: put
- param: room_id
- url: user/dibs/:id/extraction
 
## CONTRACT

### 계약 정보 가져오기
- method: get
- param: resident_user_id
- url: contract/user/:id

## ROOM

### 방 정보 가져오기
- method: get
- param: room_id
- url: room/:id