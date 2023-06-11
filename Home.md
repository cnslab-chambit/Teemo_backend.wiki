# 위치기반 근거리 만남 주선 모바일 서비스

**요구사항 및 각 설계과정 상의 문서를 정리하는 공간입니다.**

_(*우측 Sidebar를 통해 문서를 확인해 주시기 바랍니다.)_

<br></br>
<br></br>

## [API 설계]
### - Member 관련 

#### API 목록
| method | endPoint | 기능 | 요청시 데이터 | 응답 데이터 |
| --- | --- | --- | --- | --- |
| POST | /api/members/signup | 회원 생성 | email, password, nickname, birthday, gender| HttpStatus |
| GET | /api/members/find/{memberId} | 자기 정보 조회 | memberId | email, nickname, birthday, gender, createdAt, deletedAt|
| PUT | /api/members/update | 회원 정보 수정 | memberId, email, password, nickname | HttpStatus |
| DELETE | /api/members/withdrawal/{memberId} | 회원 탈퇴 | memberId | HttpStatus |
| POST | /api/members/login | 로그인 | email, password | memberId, role |
| GET | /api/members/logout/{memberId} | 로그아웃 | memberId | HttpStatus |

#### 사용 예시

1. 회원 생성

`요청 예시`
```json
POST /api/members/signup HTTP/1.1
Content-Type: application/json
{
    "email":"email@email.email",
    "password":"0123456789012345678901234567890123456789012345678901234567891234",
    "nickname":"nickname",
    "birthday":"2022-01-01",
    "gender":"M"
}
```
`응답 성공`
```json
HTTP/1.1 201 Created
```

***

2. 자기 정보 조회

`요청 예시`
```json
GET /api/members/find?memberId=9 HTTP/1.1
```
`응답 성공`
```json
HTTP/1.1 200 Ok
Content-Type: application/json
{
    "email": "email@email.email",
    "nickname": "nickname",
    "birthday": "2022-01-01",
    "gender": "M",
    "createdAt": "2023-06-09",
    "deletedAt": "2023-09-09"
}
```

***

3. 회원 정보 수정

`요청 예시`
```json
PUT /api/members/update HTTP/1.1
Content-Type: application/json
{
    "memberId":9,
    "email":"updateEmail@email.email",
    "password":"0000000000000000000000000000000000000000000000000000000000000000",
    "nickname":"새로운 닉네임"
}
```
`응답 성공`
```json
HTTP/1.1 200 Ok
```

***

4. 회원 접속 (로그인)

`요청 예시`
```json
POST /api/members/login HTTP/1.1
Content-Type: application/json
{
    "email": "updateEmail@email.email",
    "password": "0000000000000000000000000000000000000000000000000000000000000000",
}
```
`응답 성공`
```json
HTTP/1.1 200 Ok
Content-Type: application/json
{
    "memberId": 9,
    "role": "VIEWER"
}
```

***


5. 회원 접속 해제 (로그아웃)

`요청 예시`
```json
GET /api/members/logout/{memberId} HTTP/1.1
```
`응답 성공`
```json
HTTP/1.1 200 Ok
```

***

6. 회원 탈퇴

`요청 예시`
```json
DELETE /api/members/withdrawal/{memberId} HTTP/1.1
```
`응답 성공`
```json
HTTP/1.1 204 No Content
```

***


### - Tag 관련
#### API 목록
| method | endPoint | 기능 | 요청시 데이터 | 응답 데이터 |
| --- | --- | --- | --- | --- |
| POST | /api/tags/upload | 태그 생성 | memberId, latitude, longitude, title, detail, maxNum, targetGender, upperAge, lowerAge| HttpStatus |
| GET | /api/tags/search | 주변 태그 검색 | memberId, latitude, longitude | [{tagId,latitude,longitude},....,{tagId,latitude,longitude}] |
| GET | /api/tags/find/{tagId} | 특정 태그 정보 검색 | tagId | tagId, title, maxNum, targetGender, upperAge, lowerAge, remainingTime, hostNickName, hostGender, hostAge |
| POST | /api/tags/subscribe | 특정 태그 구독 | memberId, tagId | tagId, latitude, longitude |
| POST | /api/tags/unsubscribe | 특정 태그 구독 취소 | memberId, tagId| HttpStatus |
| DELETE | /api/tags/delete | 태그 삭제 | tagId| HttpStatus |

#### 사용 예시

1. 태그 생성

`요청 예시`
```json
POST /api/tags/upload HTTP/1.1
Content-Type: application/json
{
    "memberId":2,
    "latitude":	37.6236,
    "longitude": 127.0614,
    "title":"newTag",
    "detail":"newdetail", 
    "maxNum":1,
    "targetGender":"N",
    "upperAge":70,
    "lowerAge":10
}
```
`응답 성공`
```json
HTTP/1.1 200 Ok
Content-Type: application/json
{
    "id": 6,
    "createdAt": "0:27:48",
    "deletedAt": "1:27:48"
}
```

***

2. 주변 태그 검색

`요청 예시`
```json
GET /api/members/search?memberId=3&latitude=37.623662&longitude=127.061441 HTTP/1.1
```
`응답 성공`
```json
HTTP/1.1 200 OK
Content-Type: application/json
[
    {
        "tagId": 1,
        "latitude": 37.623662704,
        "longitude": 127.061441277
    },
    {
        "tagId": 3,
        "latitude": 37.623662704,
        "longitude": 127.061441277
    },
    {
        "tagId": 4,
        "latitude": 37.623662704,
        "longitude": 127.061441277
    },
    {
        "tagId": 6,
        "latitude": 37.6236,
        "longitude": 127.0614
    }
]
```

***


3. 특정 태그 정보 검색

`요청 예시`
```json
GET /api/tags/find/{tagId} HTTP/1.1
```
`응답 성공`
```json
HTTP/1.1 200 OK
Content-Type: application/json
{
    "tagId": 2,
    "title": "title4",
    "maxNum": 3,
    "targetGender": "M",
    "upperAge": 35,
    "lowerAge": 25,
    "remainingMinutes": 12,
    "hostNickname": "nickname4",
    "hostGender": "W",
    "hostAge": 28
}

```

***

4. 특정 태그 구독

`요청 예시`
```json
POST /api/tags/subscribe HTTP/1.1
Content-Type: application/json
{
    "memberId":3,
    "tagId": 2
}
```
`응답 성공`
```json
HTTP/1.1 200 OK
Content-Type: application/json
{
    "tagId": 2,
    "latitude": 37.623662704,
    "longitude": 127.061441277
}

```

***

5. 특정 태그 구독 해제

`요청 예시`
```json
POST /api/tags/unsubscribe HTTP/1.1
Content-Type: application/json
{
    "memberId":3,
    "tagId": 2
}
```
`응답 성공`
```json
HTTP/1.1 200 OK

```

***

6. 태그 삭제

`요청 예시`
```json
DELETE /api/tags/delete HTTP/1.1
Content-Type: application/json
{
    "memberId":2,
    "tagId": 2
}
```
`응답 성공`
```json
HTTP/1.1 204 No Content
```

***


### - Chatroom 관련
#### API 목록
| method | endPoint | 기능 | 요청시 데이터 | 응답 데이터 |
| --- | --- | --- | --- | --- |
| POST | /api/chatrooms/create | 채팅방 생성 | memberId, tagId, latitude, longitude | HttpStatus |
| GET | /api/chatrooms/search | 참여 가능한 채팅방 검색 | memberId, tagId | [{chatroomId,nickname,age,gender,title},..,{chatroomId,nickname,age,gender,title}] |
| GET | /api/chatrooms/enter/{chatroomId} | 채팅 내역 불러오기 | chatroomId | [{chatId, nickname, msg},..,{chatId, nickname, msg}] |
| DELETE | /api/delete/{memberId}/{chatroomId} | 채팅방 삭제 | memberId, chatroomId | HttpStatus |

#### 사용 예시

1. 채팅방 생성

`요청 예시`
```json
POST /api/chatrooms/create HTTP/1.1
Content-Type: application/json
{
    "memberId":3,
    "tagId":2,
    "latitude":37.6236, 
    "longitude":127.06144
}
```
`응답 성공`
```json
HTTP/1.1 200 Ok
{
    "chatroomId": 1,
    "nickname": "nickname4",
    "age": 28,
    "gender": "W",
    "title": "title4"
}

```

***

2. 참여 가능한 채팅방 검색

`요청 예시`
```json
GET /api/chatrooms/search?memberId=3&tagId=2 HTTP/1.1
```
`응답 성공`
```json
HTTP/1.1 200 Ok
[
    {
        "chatroomId": 1,
        "nickname": "nickname4",
        "age": 28,
        "gender": "W",
        "title": "title4"
    }
]

```

***

3. 채팅 내역 불러오기

`요청 예시`
```json
GET /api/chatrooms/enter/{chatroomId} HTTP/1.1
```
`응답 성공`
```json
HTTP/1.1 200 Ok
[
    {
        "chatId": 101231312312,
        "nickname": "nickname3",
        "msg": "안녕하세요.",
    },
    {
        "chatId": 2312311231223,
        "nickname": "nickname5",
        "msg": "안녕하세요~~",
    }
]

```

***

4. 채팅방 삭제

`요청 예시`
```json
DELETE /api/chatrooms/delete/{memberId}/{chatroomId} HTTP/1.1
```
`응답 성공`
```json
HTTP/1.1 204 No Content
```

***


<br></br>
<br></br>

## [요구사항]

### - Member 관련

#### 목적
> 서비스에 가입한 회원에 대한 정보를 저장하고, 이를 통해 로그인, 태그 탐색, 채팅방 접근 등의 기능을 제공한다.

#### 속성 및 제약조건
- member_id (*primary):
    + Long
      * Db 탐색 용 식별자
- email:
    + String
    + 이메일
      * 중복을 허용하지 않는다.
      * [5 ~ 100] 자 사이의 길이를 가져야 한다. (경계값 포함)
      * 대소문자를 구분한다.
      * 로그인 시 사용한다.
      * 수정 가능하다.
- password:
    + String
    + 비밀번호
      * [64] 자 길이를 가져야 한다.
      * 영문, 숫자, 특수문자 를 포함한 문자열의 hash 값이다.
      * 대소문자를 구분한다.
      * hash 값으로 변환되어 서버에 전달되어야 한다.
      * 로그인 시 사용한다.
      * 수정 가능하다.
- nickname:
    + String
    + 닉네임
      * 중복을 허용하지 않는다.
      * [2 ~ 10] 자 사이의 길이를 가져야 한다. (경계값 포함)
      * 대소문자를 구분한다.
      * 한글,영문,숫자 로만 구성한다.
      * 수정 가능하다.
- birthday:
    + LocalDate ("yyyy-mm-dd")
    + 생일
      * 만 나이를 계산하여 Tag 조건 과 비교할 수 있어야 한다.
      * ( 금일 기준 100 년 전 ~ 금일 ) 사이의 값을 가져야 한다. (경계값 미포함)
- gender:
    + Enum ({"M", "W", "N"})
    + 성별
- role:
    + Enum ({"HOST", "GUEST", "VIEWER"})

<br></br>

### - Tag 관련

#### 목적
> 서비스에 생성된 Tag 정보를 저장하고, 호스트 및 게스트 정보를 관리하여 Tag에 대한 탐색 및 사용자의 참여 여부를 확인할 수 있다.

#### 속성 및 제약조건
- id (*primary):
  + Long
  + Db 탐색 용 식별자
- title:
  + String
  + 태그 제목
    * [1 ~ 15] 자 사이의 길이를 가져야 한다. (경계값 포함)
    * 한글,영문,숫자 로만 구성한다. (특수문자 x)
- detail:
  + String
  + 상세 설명
    * [0 ~ 40] 자 사이의 길이를 가져야 한다. (경계값 포함)
    * 한글,영문,숫자 로만 구성한다. (특수문자 x)
- maxNum:
  + Integer
  + 최대모집 인원수
    * [1 ~ 5] 사이의 값을 가져야 한다. (경계값 포함)
- targetGender:
  + Enum ({"M", "W", "N"})
  + 모집 성별 조건
    * "M" 인 경우, 남성 사용자에게만 태그가 노출된다.
    * "W" 인 경우, 여성 사용자에게만 태그가 노출된다.
    * "N" 인 경우, 모든 성별의 사용자에게 태그가 노출된다.
- upperAge:
  + Integer
  + 모집 나이 상한
    * [Host의 나이, 100] 사이의 값을 가져야 한다. (경계값 포함)
    * 이 값보다 작거나 같은 나이 값을 가진 사용자에게만 태그가 노출된다. 
- lowerAge:
  + Integer
  + 모집 나이 하한
    * [10, Host의 나이] 사이의 값을 가져야 한다. (경계값 포함)
    * 이 값보다 크거나 같은 나이 값을 가진 사용자에게만 태그가 노출된다. 
- latitude:
  + Double
  + Tag 생성 위도
    * [33.11, 38.61] 사이의 값을 가져야 한다. (경계값 포함)
- longitude:
  + Double
  + Tag 생성 경도
    * [124.60, 131.87] 사이의 값을 가져야 한다. (경계값 포함)
- createdAt:
  + LocalDateTime
  + Tag 생성 시간
    * 서버 시간을 기준으로 값이 설정되어야 한다.
- deletedAt:
  + LocalDateTime
  + Tag 삭제 시간
    * createdAt 를 기준으로 1시간 뒤, Tag 는 삭제돼야 한다.


<br></br>
<br></br>

## [용어 사전]
+ Tag
    - 모집, 만남 에 대한 목적과 조건 정보를 담은 게시물
+ Host
    - Tag 를 게시한 사용자
+ Guest
    - 특정 Tag 를 확인하고, 향하는 사용자  
+ Viewer
    - Host, Guest 가 아닌 사용자