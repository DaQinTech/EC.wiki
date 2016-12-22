# orders api
## 指定买家的所有订单
```
GET /api/v1/orders?buyer_type=x&buyer_id=x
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
      "uuid": null,
      "product_id": 1,
      "unit_price": 1999,
      "amount": 10,
      "status": 0,
      "total_price": 19990,
      "buyer_id": 1,
      "buyer_type": "Store",
      "seller_id": 1,
      "seller_type": "Store",
      "estimate": 0,
      "remark": null,
      "is_deleted": null,
      "deleted_at": null,
      "created_at": "2016-12-01T10:41:42.000Z",
      "updated_at": "2016-12-01T10:41:42.000Z"
    },
    {
      "id": 2,
      "uuid": null,
      "product_id": 1,
      "unit_price": 1999,
      "amount": 10,
      "status": 0,
      "total_price": 19990,
      "buyer_id": 1,
      "buyer_type": "Customer",
      "seller_id": 1,
      "seller_type": "Store",
      "estimate": 0,
      "remark": null,
      "is_deleted": null,
      "deleted_at": null,
      "created_at": "2016-12-01T10:41:42.000Z",
      "updated_at": "2016-12-01T10:41:42.000Z"
    }
  ]
}
```

***
## 查询单个订单
```
GET /api/v1/orders/:id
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
    "uuid": null,
    "product_id": 1,
    "unit_price": 1999,
    "amount": 10,
    "status": 0,
    "total_price": 19990,
    "buyer_id": 1,
    "buyer_type": "Store",
    "seller_id": 1,
    "seller_type": "Store",
    "estimate": 0,
    "remark": null,
    "is_deleted": null,
    "deleted_at": null,
    "created_at": "2016-12-01T10:41:42.000Z",
    "updated_at": "2016-12-01T10:41:42.000Z"
  }
}
```

***

## 创建订单
```
POST /api/v1/orders
```
参数：
```
{
    "order": {
        "total_price": 12.4,
        "consignee_name": "",
        "consignee_phone": "",
        "consignee_address": "",
        "estimate": ""
    },
    "buyer_id": 1,
    "buyer_type": "Customer",
    "details": [
        {
            "product_id": 1,
            "quantity": 22,
            "price": 10
        },
        {
            "product_id": 2,
            "quantity": 33,
            "price": 10
        }
    ]
}
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "order": {
      "id": 65,
      "order_number": "37e32a553548c3f9972fbe782660d520",
      "status": 1,
      "total_price": 0.01,
      "buyer_id": 22,
      "buyer_type": "Customer",
      "estimate": null,
      "remark": "",
      "is_deleted": null,
      "deleted_at": null,
      "created_at": "2016-12-19T14:02:06.000Z",
      "updated_at": "2016-12-19T14:02:06.000Z",
      "pay_away": 1,
      "time_start": "2016-12-19T22:02:06.000Z",
      "time_expire": "2016-12-19T22:02:06.000Z",
      "consignee_name": "zw",
      "consignee_phone": "111",
      "consignee_address": "shanxi",
      "pay_price": 0.01
    },
    "prepay_data": {
      "appId": "wx0958a9b801758435",
      "timeStamp": 1482156127,
      "nonceStr": "785b7b624578ce8e65f78b8ecc5df60c",
      "package": "prepay_id=wx20161219220209f34a3de9040309858606",
      "signType": "SHA1",
      "paySign": "0AF1AC40DA878EBEDDD5BCFDD61E1A20",
      "config_signature": "2cc1e58a904f6cdded8c6e6e9e16adc9ef946b59",
      "jsapi_ticket": "kgt8ON7yVITDhtdwci0qebSmv90ASVgKVkK5adhlkuU0DLXnTqzLNao6q_WGijeUvo8Wo2T0BBxVX5EoZ3Ckdg"
    }
  }
}
```

***

## 修改订单
```
PUT /api/v1/orders/:id
```
参数：
```
{
    "order": {
        "amount": "100000"
    }
}
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "id": 3,
    "amount": 100000,
    "uuid": null,
    "product_id": 2,
    "unit_price": 4.5,
    "status": 0,
    "total_price": null,
    "buyer_id": 1,
    "buyer_type": "Store",
    "seller_id": 4,
    "seller_type": "Customer",
    "estimate": null,
    "remark": "",
    "is_deleted": null,
    "deleted_at": null,
    "created_at": "2016-12-04T04:11:09.000Z",
    "updated_at": "2016-12-04T04:29:26.000Z"
  }
}
```

***

## 删除订单
```
DELETE /api/v1/orders/:id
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
    "name": "小米666",
    "description": "屌丝神器",
    "detail": "商品详情",
    "stock": 100,
    "price": 1999,
    "real_price": 999.12,
    "status": 0,
    "property": null,
    "remark": null,
    "uuid": null,
    "store_id": null,
    "is_deleted": null,
    "deleted_at": null,
    "created_at": "2016-12-01T10:41:42.000Z",
    "updated_at": "2016-12-03T08:11:27.000Z",
    "category_id": null
  }
}
```

***

