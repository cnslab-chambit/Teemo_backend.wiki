##  API 목록
| 요청 방식 | 엔드포인트 | 기능 | 요청 본문 | 응답 본문 |
| --- | --- | --- | --- | --- |
| POST | /tags | 태그 생성 | CreateTagRequest | HttpStatus |
| GET | /tags | tag 전체 조회 | FindTagsRequest | FindTagsResponse |
| GET | /tags/{tagId} | 특정 tag 조회 | - | SearchTagResponse |
| POST | /tags/{tagId}/subscribe | 특정 tag 를 목적지로 설정 | memberId | SubscribeTagResponse |
| POST | /tags/{tagId}/unsubscribe | 목적지로 설정한 tag 를 포기 | memberId | HttpStatus |
| DELETE | /tags/{tagId} | tag 삭제 | - | HttpStatus |

## 상세 정보

### 1. 태그 생성
**- 요청 예시**
```json
POST /tags HTTP/1.1
Content-Type: application/json
{
  "hostId": 1234,
  "latitude": 37.12345,
  "longitude": 127.54321,
  "title": "축구 같이 할 사람 구해요",
  "detail": "공원에서 축구 같이 하실 분 모집합니다!",
  "maxNum": 10,
  "targetGender": "MAN",
  "targetAgeUpper": 40,
  "targetAgeLower": 20
}
```
**- 응답 예시(성공)**
```json
HTTP/1.1 201 Created
```

<br>

### 2. tag 전체 조회
**- 요청 예시**
```json
GET /tags HTTP/1.1
Content-Type: application/json
{
  "memberId": 123,
  "latitude": 37.12345,
  "longitude": 127.12345
}
```
**- 응답 예시(성공)**
```json
HTTP/1.1 200 OK
Content-Type: application/json
[
    {
      "tagId": "string",
      "latitude": 0,
      "longitude": 0
    },
    {
      "tagId": "string",
      "latitude": 0,
      "longitude": 0
    }
]
```

<br>


### 3. 특정 tag 조회
**- 요청 예시**
```json
GET /tags/{tagId} HTTP/1.1
```

**- 응답 예시(성공)**
```json
{
  "tagId": 1234,
  "title": "축구 같이 할 사람 구해요",
  "detail": "공원에서 축구 같이 하실 분 모집합니다!",
  "maxNum": 5,
  "targetAgeUpper": 30,
  "targetAgeLower": 20,
  "targetGender": "NOMATTER",
  "remainingTime": 60,
  "hostNickName": "john",
  "hostGender": "MAN",
  "hostAge": 25
}

```

<br>

### 4. 특정 tag 를 목적지로 설정
**- 요청 예시**
```json
POST /tags/{tagId}/subscribe HTTP/1.1
Content-Type: application/json
{
  "memberId": 12345
}
```

**- 응답 예시(성공)**
```json
{
  "tagId": 12345,
  "latitude": 37.12345,
  "longitude": 127.12345
}
```
<br>

### 5. 목적지로 설정한 tag 를 포기
**- 요청 예시**
```json
POST /tags/{tagId}/unsubscribe HTTP/1.1
Content-Type: application/json
{
  "memberId": 12345
}
```

**- 응답 예시(성공)**
```json
HTTP/1.1 200 OK
```
<br>

### 6. tag 삭제
**- 요청 예시**
```json
DELETE /tags/{tagId} HTTP/1.1
```

**- 응답 예시(성공)**
```json
HTTP/1.1 204 No Content
```
  