## 목적
- 서비스에 가입한 회원(Member)에 대한 정보를 저장하고, 이를 통해 로그인, 태그 탐색, 채팅방 접근 등의 기능을 제공한다.


## 속성
- id (unique):
  + Long
  + Db 탐색용 식별자

<br></br>
- email (unique):
  + String 
  + 이메일
  + 로그인 시 사용 

<br></br>
- password:
  + String
  + 비밀번호 
  + 로그인 시 사용

<br></br>
- 생일(birthday): 
  + LocalDate ("yyyy-mm-dd")
  + 모집 제약 조건

<br></br>
- 성별(gender): 
  + Enum ({"M", "W", "N"})
  + 모집 제약 조건

<br></br>
- 역할(role):
  + Enum ({"HOST", "GUEST", "VIEWER"})


## 기능
- 이메일, 비밀번호를 통해 로그인 가능하다. (로그인 기능)
- 회원의 생일을 이용하여 만 나이를 계산할 수 있다. (나이 계산 기능)
- 회원의 Tag 정보 중, targetAgeUpper와 targetAgeLower 범위 내의 나이와 성별에 맞는 Tag 정보를 탐색할 수 있다. (Tag 탐색 기능)
- 회원의 역할(role)에 따라 hostChatrooms, guestChatroom 정보를 반환하는 기능을 제공한다. (채팅방 정보 반환 기능)