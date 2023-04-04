##  API 목록
| 요청 방식 | 엔드포인트 | 기능 | 요청 본문 | 응답 본문 |
| --- | --- | --- | --- | --- |
| POST | /members | 회원 생성 | CreateMemberRequest| HttpStatus |
| GET | /members/{memberId} | 자기 정보 조회 | - | FindMemberResponse|
| PATCH | /members/{memberId}/email?email= | 이메일 수정 | - | ResponseEntity |
| PATCH | /members/{memberId}/password?password= | 비밀번호 수정 | - | ResponseEntity |
| PATCH | /members/{memberId}/nickname?nickname= | 닉네임 수정 | - | ResponseEntity |
| DELETE | /members/{memberId} | 회원탈퇴 | - | HttpStatus |

## 상세 정보

### 1. 회원 생성
**- 요청 예시**
```json
POST /members HTTP/1.1
Content-Type: application/json
{
  "email": "test@email.test",
  "password": "testpassword",
  "nickname": "testNickname",
  "birthday": "2000-01-01",
  "gender": "WOMAN",
}
```
**- 응답 예시(성공)**
```json
HTTP/1.1 201 Created
```

<br>

### 2. 자기 정보 조회
**- 요청 예시**
```json
GET /members/{memberId} HTTP/1.1
```
**- 응답 예시(성공)**
```json
HTTP/1.1 200 OK
Content-Type: application/json
{
  "email": "test@email.test",
  "nickname": "testNickname",
  "gender": "WOMAN",
  "birthday": "2000-01-01"
}
```

<br>


### 3. 이메일 수정
**- 요청 예시**
```json
PATCH /members/{memberId}/email?email= HTTP/1.1
```

**- 응답 예시(성공)**
```json
HTTP/1.1 200 OK
```

<br>

### 4. 비밀번호 수정
**- 요청 예시**
```json
PATCH /members/{memberId}/password?password= HTTP/1.1
```

**- 응답 예시(성공)**
```json
HTTP/1.1 200 OK
```
<br>

### 5. 닉네임 수정
**- 요청 예시**
```json
PATCH /members/{memberId}/nickname?nickname= HTTP/1.1
```

**- 응답 예시(성공)**
```json
HTTP/1.1 200 OK
```
<br>

### 6. 회원탈퇴
**- 요청 예시**
```json
DELETE /members/{memberId} HTTP/1.1
```

**- 응답 예시(성공)**
```json
HTTP/1.1 204 No Content
```
  