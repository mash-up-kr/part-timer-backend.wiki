```json
{
  "works": {
    "$id": {
      "name": "STRING",
      "latitude": "STRING",
      "longitude": "STRING",
      "hourlyWage": "NUMBER",
      "payDay": "NUMBER",
    },
  },
  "users": {
    "$id": {
      "name": "STRING",
      "totalSalary": "NUMBER",
    },
  },
  "workHours": {
    "$month": {
      "$date": {
        "startTime": "NUMBER",
        "endTime": "NUMBRER",
      }
    },
  }
}
```