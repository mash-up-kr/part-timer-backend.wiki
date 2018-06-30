```json
{
  "works": [
    {
      "$_id": "NUMBER",
      "name": "STRING",
      "latitude": "STRING",
      "longitude": "STRING",
      "hourlyWage": "NUMBER",
      "payDay": "NUMBER",
    }
  ],
  "users": [
    {
      "$_id": "NUMBER",
      "name": "STRING",
      "totalSalary": "NUMBER",
    },
  ],
  "workHours": [
    {
      "month": "NUMBER",
      "date": [
        {
          "$day": "NUMBER",
          "startTime": "NUMBER",
          "endTime": "NUMBER"
        }
      ]
    }
  ]
}
```