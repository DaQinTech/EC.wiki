# orders api
## 查询指定商家的所有订单
```
GET /api/v1/accounts/:account_id/stores/:store_id/orders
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
      "store_id": null,
      "name": "小米4",
      "description": "屌丝神器",
      "detail": "商品详情",
      "stock": 100,
      "price": 1999,
      "real_price": 999.12,
      "status": 0,
      "property": null,
      "is_deleted": null,
      "remark": null,
      "deleted_at": null,
      "created_at": "2016-12-01T10:41:42.000Z",
      "updated_at": "2016-12-01T10:41:42.000Z",
      "category_id": null
    }
  ]
}
```

***
## 查询指定商家的单个订单
```
GET /api/v1/accounts/:account_id/stores/:store_id/orders/:id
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
    "store_id": null,
    "name": "小米4",
    "description": "屌丝神器",
    "detail": "商品详情",
    "stock": 100,
    "price": 1999,
    "real_price": 999.12,
    "status": 0,
    "property": null,
    "is_deleted": null,
    "remark": null,
    "deleted_at": null,
    "created_at": "2016-12-01T10:41:42.000Z",
    "updated_at": "2016-12-01T10:41:42.000Z",
    "category_id": null
  }
}
```

***

## 创建指定商家的订单
```
POST /api/v1/accounts/:account_id/stores/:store_id/orders
```
参数：
```
{
    "product": {
        "uuid": null,
        "name": "小米5555",
        "description": "屌丝神器",
        "detail": "商品详情",
        "stock": 100,
        "price": 1999,
        "real_price": 999.12,
        "status": 0,
        "property": null,
        "remark": null,
        "details": [
            {
                "detail_item_id": 1,
                "content": "小米"
            },
            {
                "detail_item_id": 2,
                "content": "5寸"
            }
        ]
    }
}
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "id": 2,
    "uuid": null,
    "store_id": null,
    "name": "小米5555",
    "description": "屌丝神器",
    "detail": "商品详情",
    "stock": 100,
    "price": 1999,
    "real_price": 999.12,
    "status": 0,
    "property": null,
    "is_deleted": null,
    "remark": null,
    "deleted_at": null,
    "created_at": "2016-12-03T08:09:17.000Z",
    "updated_at": "2016-12-03T08:09:17.000Z",
    "category_id": null
  }
}
```

***

## 修改指定商家的订单
```
PUT /api/v1/accounts/:account_id/stores/:store_id/orders/:id
```
参数：
```
 {
      "uuid": null,
      "name": "小米666",
      "description": "屌丝神器",
      "detail": "商品详情",
      "stock": 100,
      "price": 1999,
      "real_price": 999.12,
      "status": 0,
      "property": null,
      "remark": null
 }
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

## 删除指定商家的订单
```
DELETE /api/v1/accounts/:account_id/stores/:store_id/orders/:id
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

## 查询指定客户的所有订单
```
GET /api/v1/accounts/:account_id/customers/:customer_id/orders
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
      "store_id": null,
      "name": "小米4",
      "description": "屌丝神器",
      "detail": "商品详情",
      "stock": 100,
      "price": 1999,
      "real_price": 999.12,
      "status": 0,
      "property": null,
      "is_deleted": null,
      "remark": null,
      "deleted_at": null,
      "created_at": "2016-12-01T10:41:42.000Z",
      "updated_at": "2016-12-01T10:41:42.000Z",
      "category_id": null
    }
  ]
}
```

***
## 查询指定商家的单个订单
```
GET /api/v1/accounts/:account_id/customers/:customer_id/orders/:id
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
    "store_id": null,
    "name": "小米4",
    "description": "屌丝神器",
    "detail": "商品详情",
    "stock": 100,
    "price": 1999,
    "real_price": 999.12,
    "status": 0,
    "property": null,
    "is_deleted": null,
    "remark": null,
    "deleted_at": null,
    "created_at": "2016-12-01T10:41:42.000Z",
    "updated_at": "2016-12-01T10:41:42.000Z",
    "category_id": null
  }
}
```

***

## 创建指定商家的订单
```
POST /api/v1/accounts/:account_id/customers/:customer_id/orders
```
参数：
```
{
    "product": {
        "uuid": null,
        "name": "小米5555",
        "description": "屌丝神器",
        "detail": "商品详情",
        "stock": 100,
        "price": 1999,
        "real_price": 999.12,
        "status": 0,
        "property": null,
        "remark": null,
        "details": [
            {
                "detail_item_id": 1,
                "content": "小米"
            },
            {
                "detail_item_id": 2,
                "content": "5寸"
            }
        ]
    }
}
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "id": 2,
    "uuid": null,
    "store_id": null,
    "name": "小米5555",
    "description": "屌丝神器",
    "detail": "商品详情",
    "stock": 100,
    "price": 1999,
    "real_price": 999.12,
    "status": 0,
    "property": null,
    "is_deleted": null,
    "remark": null,
    "deleted_at": null,
    "created_at": "2016-12-03T08:09:17.000Z",
    "updated_at": "2016-12-03T08:09:17.000Z",
    "category_id": null
  }
}
```

***

## 修改指定商家的订单
```
PUT /api/v1/accounts/:account_id/customers/:customer_id/orders/:id
```
参数：
```
 {
      "uuid": null,
      "name": "小米666",
      "description": "屌丝神器",
      "detail": "商品详情",
      "stock": 100,
      "price": 1999,
      "real_price": 999.12,
      "status": 0,
      "property": null,
      "remark": null
 }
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

## 删除指定商家的订单
```
DELETE /api/v1/accounts/:account_id/customers/:customer_id/orders/:id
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