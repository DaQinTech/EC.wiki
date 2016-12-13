# orders api
## 查询所有订单
```
GET /api/v1/orders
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
    "id": 10,
    "order_number": "b8e9b8e0-a37f-0134-b13b-00163e10eb0a",
    "status": 1,
    "total_price": 12.4,
    "buyer_id": 6,
    "buyer_type": "Customer",
    "estimate": null,
    "remark": "",
    "is_deleted": null,
    "deleted_at": null,
    "created_at": "2016-12-13T16:32:54.000Z",
    "updated_at": "2016-12-13T16:32:54.000Z",
    "pay_away": 1,
    "time_start": "2016-12-14T00:32:54.000Z",
    "time_expire": "2016-12-14T00:32:54.000Z",
    "consignee_name": "zw",
    "consignee_phone": "111",
    "consignee_address": "shanxi"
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

