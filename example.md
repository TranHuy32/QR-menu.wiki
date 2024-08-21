## API
- api: http://localhost:3000/payment/handle
- method: PUT
## PURPOSE
Chức năng:...........

Mục đích: ...............
## REQUEST 

Body:
| name | type |requiment|function|
| ------ | ------ |------|------|
|paymentId|string|yes|id của payment|
|action|ActionType |yes|đồng ý hoặc từ chối|
|twoFaCode|string|yes|mã xác thực hai lớp|

enum:
```
ActionType {
  CANCEL = 'CANCEL',
  ACCEPT = 'ACCEPT',
}
```

sample:
```
{
    "paymentId": "66842cb1af2975921afb4173",
    "action": "ACCEPT",
    "twoFaCode": "12345678"
}
```
cURL:
```
curl --location --request PUT 'http://localhost:3000/payment/handle' \
--header 'Content-Type: application/json' \
--header 'Authorization: string' \
--data '{
    "paymentId": "66842cb1af2975921afb4173",
    "action": "ACCEPT",
    "twoFaCode": "12345678"
}'
```

## RESPONSE
| name | type |requiment|function|
| ------ | ------ |------|------|
|{||||
|success|1||thành công|
|message|SUCCESS|||
|data|obj||payment khi đã update thành công|

sample:
```
{
    "success": 1,
    "message": "SUCCESS",
    "data": {
        "user_id": "664cb6328542b9d3002dde95",
        "user_name": "0974825111",
        "owner_id": null,
        "type": "DEPOSIT",
        "amount": 20,
        "status": "COMPLETED",
        "initiated_by": "USER",
        "group_id": "664caecb8542b9d3002ddbc5",
        "completed_at": null,
        "canceled_at": null,
        "created_at": "2024-07-08T11:32:42.227Z",
        "updated_at": "2024-07-08T11:32:42.227Z",
        "deleted_at": null,
        "_id": "668bcfbfbd85eb548e2284df",
        "__v": 0
    }
}
```
## ERROR
| name | type |requiment|function|
| ------ | ------ |------|------|
|||||
|||||
|||||
|||||
