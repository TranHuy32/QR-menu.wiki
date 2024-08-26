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

res

```
{
    "status": 200,
    "ListOrder": {
        "id": 45,
        "status": "pending",
        "phone_number": "0964198329",
        "table_id": 1,
        "total_price": 135000,
        "updatedAt": "2024-08-26T15:13:31.007Z",
        "createdAt": "2024-08-26T15:13:29.456Z",
        "qr_url": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAhwAAAKACAYAAADXWqFEAAAACXBIWXMAAAsSAAALEgHS3X78AAAgAElEQVR4nOx9B5gUxda23//de78bTFdQAZWcYclZUBAwgBgxgVnBnFAJJgyomBMqSFRERUUFMaCICVAEI4oKoogKm2CXsKTdpf7nrZnTW9PT1blne9jz3ufclZmeCqfS26dOndpLMBgMBoPBYESMvaLOgMFgMBgMBoMJB4PBYDAYjMjBhIPBYDAYDEbkYMLByE7s3p38s9tR1Oe5nAwGg1E5YMLByCqoJEL+d3l5UsxEgz4vT30+g8TDXTl3V3o5GQwGIxNgwsHITrJRViYXaeO7pFj+TghRXlqakk7mypkgE65+l6yXOQ0Gg8HYE8CEg5EVUBdfWpSB0lWrxdYJ08SWodeLou79xZ+HHy3W9DxOrL30apE77mmx5dvvhNhVWkFSIrYi6MpZ9usasW3GK6J46HWisOcJorDrMaLwyAGi+LwrxNYHx4ldX32X8ju1nJW2HcRgMBghggkHI/ZIIQnJRbx0zVqx6fpbRV6jDqLw4GZiZe1m4v2GDcSLTWqLyU0PFROa1BKTG9UULzU6VHx60bki96MFFWmoi3nE5SzLKxCbR98n8pt2EbkHNxV5h7QUeYdCcpLSUuTWaCby6rQWxZcME7uWr0ikUR5dORkMBqMywISDkRUgXwdgx/yPRUHHPmJ9tYZiQ/0O4odmbcRzrRuKCa3ricmt64uprRuIaa0byL+T2zQQ4xseJKY1PkR888j9ibSS/hJRWDnUcu78fJko7HasyK3eSOTVbyfyG3UU+Q07pEujxN/cAxuL/JaHi20vzoq8nAwGg5FpMOFgxBqqzwaRjfzGHaVloLBJZ7G6cVvxXKsGYnKremJaTn0xFdKqvpjSKvnfOfXFtLaNxJTWDcT4Q/cX3zzygEynXPGVCKucqmVj59KvREFOD5FXs7nIb9JZ5DdonyAdDdqnifF5404ir24bafEomTQ9pd5MOBgMRraDCQcj9iCLQenq30RBu14i77Ackdeooyis31681aKJmJgkG1Na1RNTc+oZpINkCj5r1UBMbdNATG5wsP"
    }
}
```