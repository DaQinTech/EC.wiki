# distributions api

## 创建账户
```
POST /api/v1/distributions 
```
参数：
```
{
    "customer_id": "6",
    "parent_id": "3"
}
```
响应：
```
{
    "code": 0,
    "message": "success",
    "data": {
        "id": 1,
        "uuid": "uuid",
        "type": "",
        "mobile_number": "18112345678",
        "email": "xxx",
        "level": "1",
        "created_at": "",
        "updated_at": ""
    }
}
```

***