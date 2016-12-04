# products api

## 按照分类查询商品信息
```
GET /api/v1/accounts/:account_id/stores/:store_id/products?category=all&limit=10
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
      "category": {
        "id": 8,
        "name": "鲜果系",
        "parent_id": 1,
        "lft": 12,
        "rgt": 13,
        "depth": 1,
        "children_count": 0,
        "created_at": "2016-12-02T01:45:38.000Z",
        "updated_at": "2016-12-02T02:54:44.000Z",
        "picture": {
          "id": 82,
          "name": "fruit01.jpg",
          "url": "/images/huanqiubushou/categories/fruit01.jpg",
          "imageable_id": 8,
          "imageable_type": "Category",
          "remark": null,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2016-12-04T11:23:33.000Z",
          "updated_at": "2016-12-04T11:23:33.000Z"
        }
      },
      "products": [
        {
          "id": 17,
          "uuid": null,
          "store_id": null,
          "name": "美国嘎啦果",
          "description": "果皮光泽鲜艳  浓甜芳香",
          "detail": "进口嘎啦果4斤装",
          "stock": 841,
          "price": 89,
          "real_price": 89,
          "status": 0,
          "property": 0,
          "is_deleted": null,
          "remark": "苹果",
          "deleted_at": null,
          "created_at": "2016-12-04T07:55:56.000Z",
          "updated_at": "2016-12-04T07:55:56.000Z",
          "category_id": 8
        },
        {
          "id": 19,
          "uuid": null,
          "store_id": null,
          "name": "美国嘎啦果",
          "description": "果皮光泽鲜艳  浓甜芳香",
          "detail": "进口嘎啦果4斤装",
          "stock": 841,
          "price": 89,
          "real_price": 89,
          "status": 0,
          "property": 0,
          "is_deleted": null,
          "remark": "苹果",
          "deleted_at": null,
          "created_at": "2016-12-04T09:13:28.000Z",
          "updated_at": "2016-12-04T09:13:28.000Z",
          "category_id": 8
        },
        {
          "id": 20,
          "uuid": null,
          "store_id": null,
          "name": "海南超级菠萝蜜",
          "description": "海南三亚热带新鲜水果 香脆有弹性 果肉香脆爽滑",
          "detail": "海南三亚热带新鲜水果菠萝蜜20斤 果园现摘 礼盒装",
          "stock": 0,
          "price": 288,
          "real_price": 79.9,
          "status": 0,
          "property": 0,
          "is_deleted": null,
          "remark": "菠萝蜜",
          "deleted_at": null,
          "created_at": "2016-12-04T09:21:14.000Z",
          "updated_at": "2016-12-04T09:21:14.000Z",
          "category_id": 8
        },
        {
          "id": 21,
          "uuid": null,
          "store_id": null,
          "name": "台湾进口释迦果",
          "description": "新鲜进口水果 台湾释迦果 ",
          "detail": "5斤/5-6个 精选 发顺丰",
          "stock": 21539,
          "price": 268,
          "real_price": 158,
          "status": 0,
          "property": 0,
          "is_deleted": null,
          "remark": "进口释迦果",
          "deleted_at": null,
          "created_at": "2016-12-04T09:22:44.000Z",
          "updated_at": "2016-12-04T09:22:44.000Z",
          "category_id": 8
        },
        {
          "id": 22,
          "uuid": null,
          "store_id": null,
          "name": "章姬奶油草莓",
          "description": "新鲜章姬草莓 日本章姬奶油草莓 新鲜水果",
          "detail": "章姬奶油草莓 2盒广东顺丰包邮",
          "stock": 9940,
          "price": 119,
          "real_price": 89,
          "status": 0,
          "property": 0,
          "is_deleted": null,
          "remark": "草莓",
          "deleted_at": null,
          "created_at": "2016-12-04T09:36:57.000Z",
          "updated_at": "2016-12-04T09:36:57.000Z",
          "category_id": 8
        },
        {
          "id": 23,
          "uuid": null,
          "store_id": null,
          "name": "美国华盛顿进口红蛇果",
          "description": "香甜新鲜水果 蛇果原生态 ",
          "detail": "4粒/单果220-250g",
          "stock": 600,
          "price": 49,
          "real_price": 45,
          "status": 0,
          "property": 0,
          "is_deleted": null,
          "remark": "进口蛇果",
          "deleted_at": null,
          "created_at": "2016-12-04T09:39:31.000Z",
          "updated_at": "2016-12-04T09:39:31.000Z",
          "category_id": 8
        },
        {
          "id": 24,
          "uuid": null,
          "store_id": null,
          "name": "南非柠檬",
          "description": "新鲜水果二三级皮薄柠檬切片泡茶榨汁酸味十足",
          "detail": "5斤装 单个独立包装 南非产地直供 地道 正宗！",
          "stock": 62136,
          "price": 29.8,
          "real_price": 25.9,
          "status": 0,
          "property": 0,
          "is_deleted": null,
          "remark": "柠檬",
          "deleted_at": null,
          "created_at": "2016-12-04T09:43:52.000Z",
          "updated_at": "2016-12-04T09:43:52.000Z",
          "category_id": 8
        },
        {
          "id": 25,
          "uuid": null,
          "store_id": null,
          "name": "新疆桑葚",
          "description": "新疆桑葚桑果干果野生无沙黑桑葚干做桑葚子膏酒茶",
          "detail": "2016年新货  手工采摘  精选无沙 250*2",
          "stock": 38324,
          "price": 138,
          "real_price": 36.8,
          "status": 0,
          "property": 0,
          "is_deleted": null,
          "remark": "进口蛇果",
          "deleted_at": null,
          "created_at": "2016-12-04T09:47:37.000Z",
          "updated_at": "2016-12-04T09:47:37.000Z",
          "category_id": 8
        },
        {
          "id": 16,
          "uuid": null,
          "store_id": null,
          "name": "美国嘎啦果",
          "description": "果皮光泽鲜艳  浓甜芳香",
          "detail": "进口嘎啦果4斤装",
          "stock": 841,
          "price": 89,
          "real_price": 89,
          "status": 0,
          "property": 0,
          "is_deleted": null,
          "remark": "苹果",
          "deleted_at": null,
          "created_at": "2016-12-04T07:25:24.000Z",
          "updated_at": "2016-12-04T07:25:24.000Z",
          "category_id": 8
        },
        {
          "id": 18,
          "uuid": null,
          "store_id": null,
          "name": "台湾菠萝",
          "description": "酸甜、爽脆多汁 ",
          "detail": "新鲜热带水果新鲜菠萝大菠萝包邮  2.5公斤/件",
          "stock": 2218,
          "price": 39.8,
          "real_price": 25.8,
          "status": 0,
          "property": 0,
          "is_deleted": null,
          "remark": "香水菠萝  菠萝罐头",
          "deleted_at": null,
          "created_at": "2016-12-04T08:58:22.000Z",
          "updated_at": "2016-12-04T08:58:22.000Z",
          "category_id": 8
        }
      ]
    }
  ]
}
```

## 查询所有商家
```
GET /api/v1/accounts/:account_id/stores/:store_id/products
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
## 查询单个账户
```
GET /api/v1/accounts/:account_id/stores/:store_id/products/:id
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
        "id": 17,
        "uuid": null,
        "store_id": null,
        "name": "美国嘎啦果",
        "description": "果皮光泽鲜艳  浓甜芳香",
        "detail": "进口嘎啦果4斤装",
        "stock": 841,
        "price": 89,
        "real_price": 89,
        "status": 0,
        "property": 0,
        "is_deleted": null,
        "remark": "苹果",
        "deleted_at": null,
        "created_at": "2016-12-04T07:55:56.000Z",
        "updated_at": "2016-12-04T07:55:56.000Z",
        "category_id": 8,
        "cagetory": "鲜果系",
        "pictures": [
            {
                "id": 1,
                "name": "img1.png",
                "url": "/images/huanqiubushou/products/apple/img1.png",
                "imageable_id": 17,
                "imageable_type": "Product",
                "remark": null,
                "is_deleted": null,
                "deleted_at": null,
                "created_at": "2016-12-04T08:07:40.000Z",
                "updated_at": "2016-12-04T08:07:40.000Z"
            }
        ]
    }
}
```

***

## 创建账户
```
POST /api/v1/accounts/:account_id/stores/:store_id/products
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
        ],
        "category_id": 1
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

## 修改账户
```
PUT /api/v1/accounts/:account_id/stores/:store_id/products/:id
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

## 删除账户
```
DELETE /api/v1/accounts/:account_id/stores/:store_id/products/:id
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