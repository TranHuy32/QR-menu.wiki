```
curl --location 'http://13.215.253.129:3000/v1/order' \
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

```
{
    "status": 200,
    "ListOrder": {
        "id": 46,
        "status": "pending",
        "phone_number": "0964198329",
        "table_id": 1,
        "total_price": 135000,
        "updatedAt": "2024-08-26T15:28:22.872Z",
        "createdAt": "2024-08-26T15:28:22.507Z",
        "qr_url": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAhwAAAKACAYAAADXWqFEAAAACXBIWXMAAAsSAAALEgHS3X78AAAgAElEQVR4nOx9B5gUxda23/99937f9ZquqAhKzmnJUUAQMKCYI5gVc0QFjJgj5gBIVMSMioKCATNKMIGggAiiwi5LWMKSdpf6n7dmTm9NT1V3T4fZnuW8POcZdqa7qk5VddXbp06d2kMwGAwGg8FgRIw9os6AwWAwGAwGgwkHg8FgMBiMyMGEg8FgMBgMRuRgwsHITezalfzY5Srq9VxOBoPBqBgw4WDkFFQSIf9fVpYUO9Gg78tSr88i8fBWzl0VXk4Gg8HIBphwMHKTbJSWykna+i0p2vuEEGUlJSnpZK+cCTLh6b6kXvY0GAwGozKACQcjJ6BOvjQpAyVLl4ktoyaIzZfcIDZ0PVb8ddiRYkWPY8TKy64R+c+MEJt/mi/EzpJykhKxFcFUztLfV4itk94QRZdcL9b2OF6s7XyUWHt4P1F03pViy/BnxM7v56fcp5azwpaDGAwGI0Qw4WDEHikkITmJl6xYKTbecLsoaNBOrK3aRCyp2UR8VL+eeKVRTTG28aFiVKPqYmyDauLVBoeKLy86V+R/NrM8DXUyj7icpQWFYtOwh8Saxp1EftXGouCQ5qLgUEiLpDQX+Qc3EQW1WoqiSweJnQsWJdIoi66cDAaDURFgwsHICZCvA7D9489FYfveYnWV+mJd3XZiYZNW4sWW9cWolnXE2JZ1xfiW9cSElvXk59hW9cTI+geJCQ0PET8+/nAiraS/RBRWDrWcO76dJ9Z2OVrkH9BAFNRtI9Y0aC/W1G+XLg0Sn/kHNhRrmh8mtr4yOfJyMhgMRrbBhIMRa6g+G0Q21jRsLy0Daxt1FMsathYv5tUTY/PqiAkt6orxkLy6Ylxe8v8t6ooJrRuIcS3riZGH7id+fPwRmU6Z4isRVjlVy8aOud+LwhbdREG1pmJNo45iTb22CdJRr22aWN837CAKareSFo/iMRNT9GbCwWAwch1MOBixB1kMSpYtF4VteoqCGi1EQYP2Ym3dtmJas0ZidJJsjMurI8a3qGORDpJx+C6vnhjfqp4YW6+q+PO9KTI9ciQNYzLfpZSz9O/VorDTkaKgerMEiajbxkg20ohH/XaWNWTHp18l0mbSwWAwKgGYcDBiC7vVoGjgdSL/oEaioGGCbCxu2EpaNyShUKwbOoHFY0Kr+mJ0o0PEu0f3EKUbNyby8LiDxKGQaVaYjdfeIv01iGy4EY000tGwvcg/uLFYf/wAsWvrtnDKyWAwGBUMJhyMWGNXSXKJYtYcsaZRYgLPr99WbKjTTsxu3FyMbplcSslzJhz0O5ZXnq99gFj4xKPW0koQHwmLbCStJTu+nu24fOJZGnaQ5GrbO++n7VxhMBiMXAQTDkZsIYlAknBsfuAJkb9/PekPkV+vjdhYt534snFTMSKvdmI5RS6bOBMOumZMi9ri9XbNxLY//0xzzvRVxrJyC8eG/pdI64T0M/FJOmhJpeDgJqLoipt4twqDwagUYMLBiC0s68GWYrHh9AtFQfWmciIG4Siq005807iZGNUyQTjcyIZKOrC08nz9quKbQVcHciC1L6Vsfe3txFIKyEIQ6wYRj9qtRGHbI6T+fsrHYDAYcQITDkZsYTlhri6Q20sRq0JuH63XRqyv21bMb5RXbrnwaOVQiccLzeuIwq+/8u1AqlpFyoo2irWHHSMKarYMZ0klmQZIB4KbJeqDCQeDwchdMOFgxBYpuz469BYFtVoldnHUayMK67YVKxq0Fq+0qC+3xLo5jaZZOVo3EKPqHSQ+PvcMIRBkS1la8eO7sfn+x6XPhYy1EYJ1wyIcdVpLvxC1PhgMBiMXwYSDkRuEo3054VhTt60kHbByfNukudwWKy0cRDzcCId0IK0jxrduIMbUPkCseOM1X0srVtTTxUtFYYuu0hohyxcy4dj5088p9cFgMBi5CCYcjNiCJtiyDUVi3bFnylDgCQtHgnCAeKyq10ZMbt5AjMmYdCQdSJvWFG8d0UmUbt6SyNNDZE/7NRuvGpKIEupjG6wX59GydeutfBkMBiNXwYSDEVukTOrX3SLyqzQoD6RVLyHrkr4cmS6rWJYOOJDWOVD8eN9dnnw51FNggR2ffS0KauaVB+wKiWzI9GrmiXXHnC52bUvG4mDCwWAwchhMOBgx3xabIABbX30rsUuFliyIdNRtIwrrlUcczZR04LyVMc1qiVfaNxObFi1MO+XVVC75uXOnWHfcWfJAtjAJh0ynUQeRv399seXJUYm8MvAvYTAYjDiCCQcj1rAm963bxLqjT7Mm9wTpSCytIOrokoYtxQvKjpWMHUjrHii+vHKg47KK9X2SBBW/8GrirJSQ/TYkeanVUhTmdRMlS5Z5IkEMBoMRdzDhYMQW9jgX2ya/Z1k5Essq5aQDSyufNm0ink85V8WjlQMkpVU9"
    }
}
```