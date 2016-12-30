# withdraw_details api
## 查询指定买家的所有体现记录
```
GET /api/v1/withdraw_details?customer_id=x
```
参数：
```
无
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": [
    {
      "id": 1,
      "customer_id": 22,
      "mobile_number": "22",
      "detailed_address": "",
      "is_default": true,
      "remark": null,
      "created_at": "2016-12-22T18:03:05.000Z",
      "updated_at": "2016-12-22T18:05:20.000Z"
    }
  ]
}
```

***
## 查询单个体现记录
```
GET /api/v1/withdraw_details/:id
```
参数：
```
id: account id
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "id": 1,
    "customer_id": 22,
    "mobile_number": "22",
    "detailed_address": "",
    "is_default": true,
    "remark": null,
    "created_at": "2016-12-22T18:03:05.000Z",
    "updated_at": "2016-12-22T18:05:20.000Z"
  }
}
```

***

## 创建指定用户的提现申请
```
POST /api/v1/withdraw_details
```
参数：
```
{
    "back_account": {
        "name": "xxx",
        "card_number": "123456",
        "bank": "中国银行",
        "is_default": true
    },
    "customer_id": 1
}
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "id": 1,
    "customer_id": 22,
    "mobile_number": "11",
    "detailed_address": "",
    "is_default": true,
    "remark": null,
    "created_at": "2016-12-22T18:03:05.000Z",
    "updated_at": "2016-12-22T18:03:05.000Z"
  }
}
```

***

## 删除提现记录
```
DELETE /api/v1/withdraw_details/:id
```
参数：
```
id: account id
```
响应：
```
{
  "code": 0,
  "message": "successful"
}
```

***
