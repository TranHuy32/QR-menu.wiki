```
curl --location 'http://localhost:3000/v1/order/all?startDate=2024-08-18&endDate=2024-08-19&status=pending&page=1&pageSize=10&null=null&phone_number=0964198329'
```

```
{
    "status": 200,
    "listOrder": {
        "total_price": 1485000,
        "numberOfOrder": 10,
        "pagesNumber": 1,
        "currentPage": [
            {
                "id": 4,
                "status": "pending",
                "phone_number": "0964198329",
                "total_price": 270000,
                "table_id": 1,
                "bill_id": null,
                "qr_url": null,
                "createdAt": "2024-08-18T13:41:14.000Z",
                "updatedAt": "2024-08-14T13:41:13.000Z",
                "dishes": [
                    {
                        "id": 1,
                        "name": "kem ốc quế",
                        "price": 10000,
                        "image": "http://13.215.253.129:3000/v1/image/1724230761361-218044672-kem ốc quê hộp.png",
                        "description": "abcefj",
                        "quantity": 687,
                        "category_id": 3,
                        "createdAt": "2024-08-05T17:25:45.000Z",
                        "updatedAt": "2024-08-26T15:13:28.000Z",
                        "orderdishes": {
                            "quantity": 5,
                            "dish_id": 1,
                            "order_id": 4,
                            "option_id": 1,
                            "note": null,
                            "createdAt": "2024-08-18T13:41:14.000Z",
                            "updatedAt": "2024-08-14T13:41:14.000Z"
                        }
                    },
                    {
                        "id": 2,
                        "name": "kem dừa",
                        "price": 10000,
                        "image": "http://13.215.253.129:3000/v1/image/1724232860937-617542864-kem dừa 2.png",
                        "description": "abce",
                        "quantity": 600,
                        "category_id": 3,
                        "createdAt": "2024-08-05T17:26:40.000Z",
                        "updatedAt": "2024-08-26T15:13:29.000Z",
                        "orderdishes": {
                            "quantity": 4,
                            "dish_id": 2,
                            "order_id": 4,
                            "option_id": 2,
                            "note": null,
                            "createdAt": "2024-08-18T13:41:14.000Z",
                            "updatedAt": "2024-08-14T13:41:14.000Z"
                        }
                    },
                    {
                        "id": 3,
                        "name": "kem chanh",
                        "price": 10000,
                        "image": "http://13.215.253.129:3000/v1/image/1724232926863-17450090-kem chanh dÃ¢y.png",
                        "description": "abce",
                        "quantity": 700,
                        "category_id": 3,
                        "createdAt": "2024-08-05T17:26:46.000Z",
                        "updatedAt": "2024-08-26T15:13:29.000Z",
                        "orderdishes": {
                            "quantity": 2,
                            "dish_id": 3,
                            "order_id": 4,
                            "option_id": 2,
                            "note": null,
                            "createdAt": "2024-08-18T13:41:14.000Z",
                            "updatedAt": "2024-08-14T13:41:14.000Z"
                        }
                    }
                ]
            },
            {
                "id": 8,
                "status": "pending",
                "phone_number": "0964198329",
                "total_price": 135000,
                "table_id": 1,
                "bill_id": null,
                "qr_url": null,
                "createdAt": "2024-08-18T15:19:25.000Z",
                "updatedAt": "2024-08-18T15:19:25.000Z",
                "dishes": []
            },
            {
                "id": 9,
                "status": "pending",
                "phone_number": "0964198329",
                "total_price": 135000,
                "table_id": 1,
                "bill_id": null,
                "qr_url": null,
                "createdAt": "2024-08-18T15:21:08.000Z",
                "updatedAt": "2024-08-18T15:21:08.000Z",
                "dishes": []
            },
            {
                "id": 10,
                "status": "pending",
                "phone_number": "0964198329",
                "total_price": 135000,
                "table_id": 1,
                "bill_id": null,
                "qr_url": null,
                "createdAt": "2024-08-18T15:21:40.000Z",
                "updatedAt": "2024-08-18T15:21:40.000Z",
                "dishes": [
                    {
                        "id": 1,
                        "name": "kem ốc quế",
                        "price": 10000,
                        "image": "http://13.215.253.129:3000/v1/image/1724230761361-218044672-kem ốc quê hộp.png",
                        "description": "abcefj",
                        "quantity": 687,
                        "category_id": 3,
                        "createdAt": "2024-08-05T17:25:45.000Z",
                        "updatedAt": "2024-08-26T15:13:28.000Z",
                        "orderdishes": {
                            "quantity": 1,
                            "dish_id": 1,
                            "order_id": 10,
                            "option_id": 1,
                            "note": "giảm đá",
                            "createdAt": "2024-08-18T15:21:40.000Z",
                            "updatedAt": "2024-08-18T15:21:40.000Z"
                        }
                    },
                    {
                        "id": 2,
                        "name": "kem dừa",
                        "price": 10000,
                        "image": "http://13.215.253.129:3000/v1/image/1724232860937-617542864-kem dừa 2.png",
                        "description": "abce",
                        "quantity": 600,
                        "category_id": 3,
                        "createdAt": "2024-08-05T17:26:40.000Z",
                        "updatedAt": "2024-08-26T15:13:29.000Z",
                        "orderdishes": {
                            "quantity": 4,
                            "dish_id": 2,
                            "order_id": 10,
                            "option_id": 2,
                            "note": "giảm đường",
                            "createdAt": "2024-08-18T15:21:41.000Z",
                            "updatedAt": "2024-08-18T15:21:41.000Z"
                        }
                    },
                    {
                        "id": 3,
                        "name": "kem chanh",
                        "price": 10000,
                        "image": "http://13.215.253.129:3000/v1/image/1724232926863-17450090-kem chanh dÃ¢y.png",
                        "description": "abce",
                        "quantity": 700,
                        "category_id": 3,
                        "createdAt": "2024-08-05T17:26:46.000Z",
                        "updatedAt": "2024-08-26T15:13:29.000Z",
                        "orderdishes": {
                            "quantity": 2,
                            "dish_id": 3,
                            "order_id": 10,
                            "option_id": 2,
                            "note": "không đá không đường",
                            "createdAt": "2024-08-18T15:21:41.000Z",
                            "updatedAt": "2024-08-18T15:21:41.000Z"
                        }
                    }
                ]
            },
            {
                "id": 11,
                "status": "pending",
                "phone_number": "0964198329",
                "total_price": 135000,
                "table_id": 1,
                "bill_id": null,
                "qr_url": null,
                "createdAt": "2024-08-18T16:40:50.000Z",
                "updatedAt": "2024-08-18T16:40:50.000Z",
                "dishes": [
                    {
                        "id": 1,
                        "name": "kem ốc quế",
                        "price": 10000,
                        "image": "http://13.215.253.129:3000/v1/image/1724230761361-218044672-kem ốc quê hộp.png",
                        "description": "abcefj",
                        "quantity": 687,
                        "category_id": 3,
                        "createdAt": "2024-08-05T17:25:45.000Z",
                        "updatedAt": "2024-08-26T15:13:28.000Z",
                        "orderdishes": {
                            "quantity": 1,
                            "dish_id": 1,
                            "order_id": 11,
                            "option_id": 1,
                            "note": null,
                            "createdAt": "2024-08-18T16:40:50.000Z",
                            "updatedAt": "2024-08-18T16:40:50.000Z"
                        }
                    },
                    {
                        "id": 2,
                        "name": "kem dừa",
                        "price": 10000,
                        "image": "http://13.215.253.129:3000/v1/image/1724232860937-617542864-kem dừa 2.png",
                        "description": "abce",
                        "quantity": 600,
                        "category_id": 3,
                        "createdAt": "2024-08-05T17:26:40.000Z",
                        "updatedAt": "2024-08-26T15:13:29.000Z",
                        "orderdishes": {
                            "quantity": 4,
                            "dish_id": 2,
                            "order_id": 11,
                            "option_id": 2,
                            "note": null,
                            "createdAt": "2024-08-18T16:40:50.000Z",
                            "updatedAt": "2024-08-18T16:40:50.000Z"
                        }
                    },
                    {
                        "id": 3,
                        "name": "kem chanh",
                        "price": 10000,
                        "image": "http://13.215.253.129:3000/v1/image/1724232926863-17450090-kem chanh dÃ¢y.png",
                        "description": "abce",
                        "quantity": 700,
                        "category_id": 3,
                        "createdAt": "2024-08-05T17:26:46.000Z",
                        "updatedAt": "2024-08-26T15:13:29.000Z",
                        "orderdishes": {
                            "quantity": 2,
                            "dish_id": 3,
                            "order_id": 11,
                            "option_id": 2,
                            "note": null,
                            "createdAt": "2024-08-18T16:40:50.000Z",
                            "updatedAt": "2024-08-18T16:40:50.000Z"
                        }
                    }
                ]
            },
            {
                "id": 12,
                "status": "pending",
                "phone_number": "0964198329",
                "total_price": 135000,
                "table_id": 1,
                "bill_id": null,
                "qr_url": null,
                "createdAt": "2024-08-18T16:43:15.000Z",
                "updatedAt": "2024-08-18T16:43:15.000Z",
                "dishes": [
                    {
                        "id": 1,
                        "name": "kem ốc quế",
                        "price": 10000,
                        "image": "http://13.215.253.129:3000/v1/image/1724230761361-218044672-kem ốc quê hộp.png",
                        "description": "abcefj",
                        "quantity": 687,
                        "category_id": 3,
                        "createdAt": "2024-08-05T17:25:45.000Z",
                        "updatedAt": "2024-08-26T15:13:28.000Z",
                        "orderdishes": {
                            "quantity": 1,
                            "dish_id": 1,
                            "order_id": 12,
                            "option_id": 1,
                            "note": null,
                            "createdAt": "2024-08-18T16:43:16.000Z",
                            "updatedAt": "2024-08-18T16:43:16.000Z"
                        }
                    },
                    {
                        "id": 2,
                        "name": "kem dừa",
                        "price": 10000,
                        "image": "http://13.215.253.129:3000/v1/image/1724232860937-617542864-kem dừa 2.png",
                        "description": "abce",
                        "quantity": 600,
                        "category_id": 3,
                        "createdAt": "2024-08-05T17:26:40.000Z",
                        "updatedAt": "2024-08-26T15:13:29.000Z",
                        "orderdishes": {
                            "quantity": 4,
                            "dish_id": 2,
                            "order_id": 12,
                            "option_id": 2,
                            "note": null,
                            "createdAt": "2024-08-18T16:43:16.000Z",
                            "updatedAt": "2024-08-18T16:43:16.000Z"
                        }
                    },
                    {
                        "id": 3,
                        "name": "kem chanh",
                        "price": 10000,
                        "image": "http://13.215.253.129:3000/v1/image/1724232926863-17450090-kem chanh dÃ¢y.png",
                        "description": "abce",
                        "quantity": 700,
                        "category_id": 3,
                        "createdAt": "2024-08-05T17:26:46.000Z",
                        "updatedAt": "2024-08-26T15:13:29.000Z",
                        "orderdishes": {
                            "quantity": 2,
                            "dish_id": 3,
                            "order_id": 12,
                            "option_id": 2,
                            "note": null,
                            "createdAt": "2024-08-18T16:43:16.000Z",
                            "updatedAt": "2024-08-18T16:43:16.000Z"
                        }
                    }
                ]
            },
            {
                "id": 13,
                "status": "pending",
                "phone_number": "0964198329",
                "total_price": 135000,
                "table_id": 1,
                "bill_id": null,
                "qr_url": null,
                "createdAt": "2024-08-18T16:44:05.000Z",
                "updatedAt": "2024-08-18T16:44:05.000Z",
                "dishes": [
                    {
                        "id": 1,
                        "name": "kem ốc quế",
                        "price": 10000,
                        "image": "http://13.215.253.129:3000/v1/image/1724230761361-218044672-kem ốc quê hộp.png",
                        "description": "abcefj",
                        "quantity": 687,
                        "category_id": 3,
                        "createdAt": "2024-08-05T17:25:45.000Z",
                        "updatedAt": "2024-08-26T15:13:28.000Z",
                        "orderdishes": {
                            "quantity": 1,
                            "dish_id": 1,
                            "order_id": 13,
                            "option_id": 1,
                            "note": null,
                            "createdAt": "2024-08-18T16:44:05.000Z",
                            "updatedAt": "2024-08-18T16:44:05.000Z"
                        }
                    },
                    {
                        "id": 2,
                        "name": "kem dừa",
                        "price": 10000,
                        "image": "http://13.215.253.129:3000/v1/image/1724232860937-617542864-kem dừa 2.png",
                        "description": "abce",
                        "quantity": 600,
                        "category_id": 3,
                        "createdAt": "2024-08-05T17:26:40.000Z",
                        "updatedAt": "2024-08-26T15:13:29.000Z",
                        "orderdishes": {
                            "quantity": 4,
                            "dish_id": 2,
                            "order_id": 13,
                            "option_id": 2,
                            "note": null,
                            "createdAt": "2024-08-18T16:44:05.000Z",
                            "updatedAt": "2024-08-18T16:44:05.000Z"
                        }
                    },
                    {
                        "id": 3,
                        "name": "kem chanh",
                        "price": 10000,
                        "image": "http://13.215.253.129:3000/v1/image/1724232926863-17450090-kem chanh dÃ¢y.png",
                        "description": "abce",
                        "quantity": 700,
                        "category_id": 3,
                        "createdAt": "2024-08-05T17:26:46.000Z",
                        "updatedAt": "2024-08-26T15:13:29.000Z",
                        "orderdishes": {
                            "quantity": 2,
                            "dish_id": 3,
                            "order_id": 13,
                            "option_id": 2,
                            "note": null,
                            "createdAt": "2024-08-18T16:44:06.000Z",
                            "updatedAt": "2024-08-18T16:44:06.000Z"
                        }
                    }
                ]
            },
            {
                "id": 14,
                "status": "pending",
                "phone_number": "0964198329",
                "total_price": 135000,
                "table_id": 1,
                "bill_id": null,
                "qr_url": null,
                "createdAt": "2024-08-18T16:45:01.000Z",
                "updatedAt": "2024-08-18T16:45:01.000Z",
                "dishes": [
                    {
                        "id": 1,
                        "name": "kem ốc quế",
                        "price": 10000,
                        "image": "http://13.215.253.129:3000/v1/image/1724230761361-218044672-kem ốc quê hộp.png",
                        "description": "abcefj",
                        "quantity": 687,
                        "category_id": 3,
                        "createdAt": "2024-08-05T17:25:45.000Z",
                        "updatedAt": "2024-08-26T15:13:28.000Z",
                        "orderdishes": {
                            "quantity": 1,
                            "dish_id": 1,
                            "order_id": 14,
                            "option_id": 1,
                            "note": null,
                            "createdAt": "2024-08-18T16:45:01.000Z",
                            "updatedAt": "2024-08-18T16:45:01.000Z"
                        }
                    },
                    {
                        "id": 2,
                        "name": "kem dừa",
                        "price": 10000,
                        "image": "http://13.215.253.129:3000/v1/image/1724232860937-617542864-kem dừa 2.png",
                        "description": "abce",
                        "quantity": 600,
                        "category_id": 3,
                        "createdAt": "2024-08-05T17:26:40.000Z",
                        "updatedAt": "2024-08-26T15:13:29.000Z",
                        "orderdishes": {
                            "quantity": 4,
                            "dish_id": 2,
                            "order_id": 14,
                            "option_id": 2,
                            "note": null,
                            "createdAt": "2024-08-18T16:45:01.000Z",
                            "updatedAt": "2024-08-18T16:45:01.000Z"
                        }
                    },
                    {
                        "id": 3,
                        "name": "kem chanh",
                        "price": 10000,
                        "image": "http://13.215.253.129:3000/v1/image/1724232926863-17450090-kem chanh dÃ¢y.png",
                        "description": "abce",
                        "quantity": 700,
                        "category_id": 3,
                        "createdAt": "2024-08-05T17:26:46.000Z",
                        "updatedAt": "2024-08-26T15:13:29.000Z",
                        "orderdishes": {
                            "quantity": 2,
                            "dish_id": 3,
                            "order_id": 14,
                            "option_id": 2,
                            "note": null,
                            "createdAt": "2024-08-18T16:45:01.000Z",
                            "updatedAt": "2024-08-18T16:45:01.000Z"
                        }
                    }
                ]
            },

        ]
    }
}
```