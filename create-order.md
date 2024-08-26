```
curl --location 'http://localhost:3000/v1/order' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywibmFtZSI6InRpZXAiLCJwaG9uZW51bWJlciI6IjA5NjE0MTk4MzI5IiwiZW1haWwiOiJob2FuZ3h1YW50aWVwQGdtYWlsLmNvbSIsImFnZSI6MTgsImFkZHJlc3MiOiJOYW0gxJDhu4tuaCIsInBhc3N3b3JkIjoiJDJiJDA4JDhmZGZnNEk3enE4eVRXRTRpMDJsd09vcHRFOThKZDZsOFBGSVZTYTk0Rks5eDBYUFdIQlFTIiwiY3JlYXRlZEF0IjoiMjAyNC0wNy0wMVQxNTo0ODo0Ny4wMDBaIiwidXBkYXRlZEF0IjoiMjAyNC0wNy0wMVQxNTo0ODo0Ny4wMDBaIiwiaWF0IjoxNzIxMDM1MDI2LCJleHAiOjE3MjExMjE0MjZ9.iLcur1OsAvZKPjYISc7XLzVDDpwrFfC4kOUoW6ewhB4' \
--data '{
    "table_id": 1,
    "phone_number": "0964198329",
    "dishes": [
        {
            "dish_id": 1,
            "quantity": 1,
            "option_id": 1,
            "note": "giảm đá"
        },
        {
            "dish_id": 2,
            "quantity": 4,
            "option_id": 2,
            "note": "giảm đường"
        },
        {
            "dish_id": 3,
            "quantity": 2,
            "option_id": 2,
            "note": "không đá không đường"
        }
    ]
}'
```