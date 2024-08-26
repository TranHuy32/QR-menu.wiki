```
curl --location 'http://13.215.253.129:3000/v1/evaluate' \
--form 'description="quán này 0 ngon "' \
--form 'star="4"' \
--form 'phone_number="0974821187"'
```

```
{
    "status": 200,
    "data": {
        "id": 6,
        "description": "quán này 0 ngon ",
        "star": "4",
        "image": "",
        "updatedAt": "2024-08-26T17:25:29.869Z",
        "createdAt": "2024-08-26T17:25:29.869Z"
    }
}
```