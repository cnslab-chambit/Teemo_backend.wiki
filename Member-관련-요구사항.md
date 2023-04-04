### 목적:
- 서비스에 가입한 회원(Member)에 대한 정보를 저장하고, 이를 통해 로그인, 태그 탐색, 채팅방 접근 등의 기능을 제공한다.
### 속성:
- id: 채팅방의 고유 식별자를 저장한다. (Long)
- 이메일(email): 회원의 이메일 주소를 저장한다. (String)
- 비밀번호(password): 회원의 비밀번호를 저장한다. (String)
- 생일(birthday): 회원의 생일을 LocalDate 형식으로 저장한다. (LocalDate)
- 성별(gender): 회원의 성별을 MAN, WOMAN 중 하나로 저장한다. (Enum)
- 역할(role): 회원의 역할을 HOST, GUEST, VIEWER 중 하나로 저장한다. (Enum)
- Tag 정보(tag): 회원이 생성하거나 구독 중인 Tag 정보를 저장한다. (Tag)
- host로서 참여 중인 채팅방 정보(hostChatrooms): 회원이 host로서 참여 중인 채팅방 정보를 최대 10개까지 저장할 수 있다. (List<Chatroom>)
- guest로서 참여 중인 채팅방 정보(guestChatroom): 회원이 guest로서 참여 중인 채팅방 정보를 1개만 저장할 수 있다. (Chatroom)
### 기능:
- 이메일, 비밀번호를 통해 로그인 가능하다. (로그인 기능)
- 회원의 생일을 이용하여 만 나이를 계산할 수 있다. (나이 계산 기능)
- 회원의 Tag 정보 중, targetAgeUpper와 targetAgeLower 범위 내의 나이와 성별에 맞는 Tag 정보를 탐색할 수 있다. (Tag 탐색 기능)
- 회원의 역할(role)에 따라 hostChatrooms, guestChatroom 정보를 반환하는 기능을 제공한다. (채팅방 정보 반환 기능)