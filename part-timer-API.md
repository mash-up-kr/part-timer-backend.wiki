Welcome to the part-timer-backend wiki!

## HOST

[https://part-timer-backend.herokuapp.com/](https://part-timer-backend.herokuapp.com/)

## API

name | method | uri
--- | --- | ---
[유저 및 근무지 정보 가져오기](#유저-및-근무지-정보-가져오기) | GET | /api/user
[근무 시간 기록하기](#근무-시간-기록하기) | POST | /api/work
[월별 급여 정보 가져오기](#월별-급여-정보-가져오기) | GET | /api/monthly_work/{date}

### 유저 및 근무지 정보 가져오기

**URI**
```
GET /api/user
```
**REQUEST**
```
body 없음
```
**RESPONSE**
```json
[
   {
      "work": {
         "id" : 1,
         "name": "Mash-up",
         "latitude": "37.576029",
         "longitude": "126.976920",
         "hourlyWage": 7530,
         "payDay": 15
      },
      "user": {
         "id" : 1,
         "name": "홍길동",
         "totalSalary": 100000
      }
   }
]
```
**DESCRIPTION OF THE FIELD**

parameter1|parameter2|type|description
---|---|---|---
work|id|int|알바id
&nbsp;|name|string|알바명
&nbsp;|latitude|string|위도
&nbsp;|longitude|string|경도
&nbsp;|hourlyWage|int|시급
&nbsp;|payDay|int|월급날
user|id|int|유저id
&nbsp;|name|string|유저명
&nbsp;|totalSalary|int|이번달번돈
### 근무 시간 기록하기

**URI**
```
POST /api/work
```
**REQUEST**
```json
[
   {
      "userId": 1,
      "workId": 1,
      "date": "2018-06-30",
      "startTime": 1530376846316,
      "endTime": 1530406846316
   }
]
```
**RESPONSE**

200 : OK
```
[
   { "status": "200 : OK" }
]
```
400 : BAD REQUEST
```
미구현
```
500 : INTERNAL SERVER ERROR
```
미구현
```
**DESCRIPTION OF THE FIELD**

parameter|type|description
---|---|---
userId|int|유저id
workId|int|알바id
date|string|일자
startTime|int|시작시간
endTime|int|종료시간

### 월별 급여 정보 가져오기

**URI**
```
GET /api/monthly_work/{date}
```
**REQUEST**
```
body 없음
```
**RESPONSE**
```json
[
   {
      "1":20000,
      "2":25000,
      "9":14000,
      "15":17000,
      "20":50000,
      "27":42000,
      "30":38000
   }
]
```
**DESCRIPTION OF THE FIELD**

parameter|type|description
---|---|---
1~31|int|그날번돈