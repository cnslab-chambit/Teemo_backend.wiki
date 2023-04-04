## 목적:
**서비스에 생성된 Tag 정보를 저장하고, 호스트 및 게스트 정보를 관리하여 Tag에 대한 탐색 및 사용자의 참여 여부를 확인할 수 있다.**

## 상세:
1. 모든 멤버는 단 한개의 Tag 를 생성 혹은 구독할 수 있다. 
2. Tag 의 유효 시간은 1시간이며, 그 이후에는 삭제된다.
3. Tag 를 최초로 만든 HOST 는 Tag 를 삭제할 수 있지만, 내용 등을 수정할 수 없다.
4. Tag 가 삭제 되면 연관된 HOST 와 GUEST 의 역할은 VIEWER 로 전환되면, Tag 의 정보를 잃는다. 

## 속성:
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
