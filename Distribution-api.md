# distributions api

## 创建分销关系
```
POST /api/v1/distributions 
```
参数：
```
{
    "distribution": {
        "owner_type": "Customer",
        "owner_id": "6",
        "parent_id": "3",
        "parent_type": "Store/Customer"
    },
    "store_id": "1"
}

store_id: 分销的商家id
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

## 查询指定分销用户的账户余额
```
GET /api/v1/distributions/commission?customer_id=1 
```
参数：
```
customer_id: 查询分销者customer id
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

## 查询指定分销用户的是否有分销权限
```
GET /api/v1/distributions/authority?store_id=x&owner_type=x&owner_id=x
```
参数：
```
store_id: 商家id
owner_type：Customer
owner_id： customer id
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