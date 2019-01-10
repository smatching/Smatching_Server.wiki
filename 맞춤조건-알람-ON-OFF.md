## 맞춤조건 알람 ON / OFF

| 메소드 | 경로                       | 설명                   |
| ------ | -------------------------- | ---------------------- |
| PUT    | **/conds/alert/{condIdx}** | 맞춤조건 알람 ON / OFF |

-----

### 요청 헤더

```
Authorization : 토큰
Client : iOS (iOS에서만)
```

### 요청 바디

```

```

-----

### 응답 바디

**맞춤조건 알람 ON으로 변경성공** - <u>해당 유저의 다른 맞춤조건들은 자동으로 알람 OFF 로 전환됨</u>

```
{
    "status": 200,
    "message": "맞춤조건 알람설정 변경 성공",
    "data": true
}
```

**맞춤조건 알람 OFF로 변경성공**

```
{
    "status": 200,
    "message": "맞춤조건 알람설정 변경 성공",
    "data": false
}
```

**맞춤조건 알람 ON으로 변경성공(iOS 헤더 추가시)**

```
{
    "status": 200,
    "message": "맞춤조건 알람설정 변경 성공",
    "data": {
        "result": true
    }
}
```

**맞춤조건 알람 OFF로 변경성공(iOS 헤더 추가시)**

```
{
    "status": 200,
    "message": "맞춤조건 알람설정 변경 성공",
    "data": {
        "result": false
    }
}
```

---

**유저가 해당 condIdx를 갖고 있지 않은 경우**

```
{
    "status": 400,
    "message": "존재하지 않는 맞춤조건 인덱스 입니다.",
    "data": null
}
```

---

**헤더에 토큰이 아예 없는 경우**

```
{
    "status": 401,
    "message": "인증 실패: 토큰 없음",
    "data": null
}
```

**토큰이 유효하지 않은 경우 (헤더의 Authorization 키가 존재하지만 토큰 디코딩에 실패)**

```
{
    "status": 403,
    "message": "인가 실패: 유효하지 않은 토큰",
    "data": null
}
```

---

**서버 내부 에러**

```
{
    "status": 500,
    "message": "서버 내부 에러",
    "data": null
}
```

**데이터베이스 에러**

```
{
    "status": 600,
    "message": "데이터베이스 에러",
    "data": null
}
```