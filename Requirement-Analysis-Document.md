# 요구사항 분석서
## Member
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
r><br>
## Tag
### 목적:
- 서비스에 생성된 Tag 정보를 저장하고, 호스트 및 게스트 정보를 관리하여 Tag에 대한 탐색 및 사용자의 참여 여부를 확인할 수 있다.
### 속성:
- id: 채팅방의 고유 식별자를 저장한다. (Long)
- 호스트 정보(host): 해당 Tag를 생성한 Member 객체를 가리킨다. (Member)
- 게스트 정보(guests): 해당 Tag를 구독하는 여러명의 Member 객체를 가리킨다. (List<Member>)
- Tag 제목(title): Tag의 제목을 저장한다. (String)
- Tag 설명(detail): Tag에 대한 상세한 설명을 저장한다. (String)
- 모집인원(maxNum): Tag에 참여할 수 있는 최대 인원수를 저장한다. (int)
- 모집 성별(targetGender): Tag 참여를 원하는 성별을 MAN, WOMAN, NOMATTER 중 하나로 저장한다. (Enum)
- 모집나이 상한(targetAgeUpper): Tag 참여를 원하는 최대 나이를 저장한다. (int)
- 모집나이 하한(targetAgeLower): Tag 참여를 원하는 최소 나이를 저장한다. (int)
- tag 생성 시간(createAt): Tag가 생성된 시간을 저장한다. (LocalDateTime)
- tag를 생성한 위도(latitude): Tag를 생성한 위치의 위도를 저장한다. (double)
- tag를 생성한 경도(longitude): Tag를 생성한 위치의 경도를 저장한다. (double)
### 기능:
- 호스트 정보(host)를 반환하는 기능을 제공한다. (호스트 정보 반환 기능)
- 게스트 정보(guests)를 반환하는 기능을 제공한다. (게스트 정보 반환 기능)
- Tag 구독 가능 여부를 확인하고, Tag 정보를 반환하는 기능을 제공한다. (Tag 정보 반환 기능)

> ## Chatroom
### 목적:
- 서비스에 생성된 채팅방 정보를 저장하고, 호스트 및 게스트 정보를 관리하여 채팅방에 대한 접근 및 사용자의 참여 여부를 확인할 수 있다.
### 속성:
- id: 채팅방의 고유 식별자를 저장한다. (Long)
- 호스트 정보(host): 채팅방을 생성한 호스트의 Member 객체를 저장한다. (Member)
- 호스트 정보(guest): 채팅방에 참여한 게스트의 Member 객체를 저장한다. (Member)
### 기능:
- 호스트 정보(host)를 반환하는 기능을 제공한다. (호스트 정보 반환 기능)
- 게스트 정보(guest)를 반환하는 기능을 제공한다. (게스트 정보 반환 기능)