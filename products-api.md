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
            },
            {
              "id": 2,
              "name": "img2.png",
              "url": "/images/huanqiubushou/products/apple/img2.png",
              "imageable_id": 17,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T08:36:38.000Z",
              "updated_at": "2016-12-04T08:36:38.000Z"
            },
            {
              "id": 3,
              "name": "img3.png",
              "url": "/images/huanqiubushou/products/apple/img3.png",
              "imageable_id": 17,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T08:37:15.000Z",
              "updated_at": "2016-12-04T08:37:15.000Z"
            },
            {
              "id": 4,
              "name": "img4.png",
              "url": "/images/huanqiubushou/products/apple/img4.png",
              "imageable_id": 17,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T08:37:26.000Z",
              "updated_at": "2016-12-04T08:37:26.000Z"
            },
            {
              "id": 5,
              "name": "img5.png",
              "url": "/images/huanqiubushou/products/apple/img5.png",
              "imageable_id": 17,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T08:37:36.000Z",
              "updated_at": "2016-12-04T08:37:36.000Z"
            },
            {
              "id": 6,
              "name": "img6.png",
              "url": "/images/huanqiubushou/products/apple/img6.png",
              "imageable_id": 17,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T08:37:45.000Z",
              "updated_at": "2016-12-04T08:37:45.000Z"
            },
            {
              "id": 7,
              "name": "img7.png",
              "url": "/images/huanqiubushou/products/apple/img7.png",
              "imageable_id": 17,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T08:37:56.000Z",
              "updated_at": "2016-12-04T08:37:56.000Z"
            },
            {
              "id": 8,
              "name": "img8.png",
              "url": "/images/huanqiubushou/products/apple/img8.png",
              "imageable_id": 17,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T08:38:09.000Z",
              "updated_at": "2016-12-04T08:38:09.000Z"
            },
            {
              "id": 19,
              "name": "img8.png",
              "url": "/images/huanqiubushou/products/apple/img8.png",
              "imageable_id": 17,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:13:45.000Z",
              "updated_at": "2016-12-04T09:13:45.000Z"
            }
          ]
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
          "category_id": 8,
          "cagetory": "鲜果系",
          "pictures": []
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
          "category_id": 8,
          "cagetory": "鲜果系",
          "pictures": [
            {
              "id": 20,
              "name": "boluo_01.png",
              "url": "/images/huanqiubushou/products/apple/boluo_01.png",
              "imageable_id": 20,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:23:33.000Z",
              "updated_at": "2016-12-04T09:23:33.000Z"
            },
            {
              "id": 21,
              "name": "boluo_03.png",
              "url": "/images/huanqiubushou/products/apple/boluo_03.png",
              "imageable_id": 20,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:24:11.000Z",
              "updated_at": "2016-12-04T09:24:11.000Z"
            },
            {
              "id": 22,
              "name": "boluo_05.png",
              "url": "/images/huanqiubushou/products/apple/boluo_05.png",
              "imageable_id": 20,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:24:22.000Z",
              "updated_at": "2016-12-04T09:24:22.000Z"
            },
            {
              "id": 23,
              "name": "boluo_07.png",
              "url": "/images/huanqiubushou/products/apple/boluo_07.png",
              "imageable_id": 20,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:24:33.000Z",
              "updated_at": "2016-12-04T09:24:33.000Z"
            },
            {
              "id": 24,
              "name": "boluo_08.png",
              "url": "/images/huanqiubushou/products/apple/boluo_08.png",
              "imageable_id": 20,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:24:48.000Z",
              "updated_at": "2016-12-04T09:24:48.000Z"
            },
            {
              "id": 25,
              "name": "boluo_09.png",
              "url": "/images/huanqiubushou/products/apple/boluo_09.png",
              "imageable_id": 20,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:24:59.000Z",
              "updated_at": "2016-12-04T09:24:59.000Z"
            },
            {
              "id": 27,
              "name": "boluo_10.png",
              "url": "/images/huanqiubushou/products/apple/boluo_10.png",
              "imageable_id": 20,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:25:26.000Z",
              "updated_at": "2016-12-04T09:25:26.000Z"
            },
            {
              "id": 31,
              "name": "small.jpg",
              "url": "/images/huanqiubushou/products/apple/small.jpg",
              "imageable_id": 20,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:26:41.000Z",
              "updated_at": "2016-12-04T09:26:41.000Z"
            }
          ]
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
          "category_id": 8,
          "cagetory": "鲜果系",
          "pictures": [
            {
              "id": 26,
              "name": "shejiaguo_01.png",
              "url": "/images/huanqiubushou/products/shijiaguo/shejiaguo_01.png",
              "imageable_id": 21,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:25:11.000Z",
              "updated_at": "2016-12-04T09:25:11.000Z"
            },
            {
              "id": 28,
              "name": "shejiaguo_02.png",
              "url": "/images/huanqiubushou/products/shijiaguo/shejiaguo_02.png",
              "imageable_id": 21,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:25:30.000Z",
              "updated_at": "2016-12-04T09:25:30.000Z"
            },
            {
              "id": 29,
              "name": "shejiaguo_03.png",
              "url": "/images/huanqiubushou/products/shijiaguo/shejiaguo_03.png",
              "imageable_id": 21,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:26:05.000Z",
              "updated_at": "2016-12-04T09:26:05.000Z"
            },
            {
              "id": 30,
              "name": "shejiaguo_04.png",
              "url": "/images/huanqiubushou/products/shijiaguo/shejiaguo_04.png",
              "imageable_id": 21,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:26:13.000Z",
              "updated_at": "2016-12-04T09:26:13.000Z"
            },
            {
              "id": 32,
              "name": "shejiaguo_06.png",
              "url": "/images/huanqiubushou/products/shijiaguo/shejiaguo_06.png",
              "imageable_id": 21,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:27:22.000Z",
              "updated_at": "2016-12-04T09:27:22.000Z"
            },
            {
              "id": 33,
              "name": "shejiaguo_07.png",
              "url": "/images/huanqiubushou/products/shijiaguo/shejiaguo_07.png",
              "imageable_id": 21,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:27:35.000Z",
              "updated_at": "2016-12-04T09:27:35.000Z"
            },
            {
              "id": 34,
              "name": "shejiaguo_08.png",
              "url": "/images/huanqiubushou/products/shijiaguo/shejiaguo_08.png",
              "imageable_id": 21,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:27:42.000Z",
              "updated_at": "2016-12-04T09:27:42.000Z"
            },
            {
              "id": 35,
              "name": "shejiaguo_09.png",
              "url": "/images/huanqiubushou/products/shijiaguo/shejiaguo_09.png",
              "imageable_id": 21,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:27:57.000Z",
              "updated_at": "2016-12-04T09:27:57.000Z"
            },
            {
              "id": 36,
              "name": "shejiaguo_12.png",
              "url": "/images/huanqiubushou/products/shijiaguo/shejiaguo_12.png",
              "imageable_id": 21,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:28:04.000Z",
              "updated_at": "2016-12-04T09:28:04.000Z"
            },
            {
              "id": 37,
              "name": "shejiaguo_14.png",
              "url": "/images/huanqiubushou/products/shijiaguo/shejiaguo_14.png",
              "imageable_id": 21,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:28:09.000Z",
              "updated_at": "2016-12-04T09:28:09.000Z"
            },
            {
              "id": 46,
              "name": "sheguo_01.png",
              "url": "/images/huanqiubushou/products/sheguo/sheguo_01.png",
              "imageable_id": 21,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:40:29.000Z",
              "updated_at": "2016-12-04T09:40:29.000Z"
            },
            {
              "id": 48,
              "name": "sheguo_04.png",
              "url": "/images/huanqiubushou/products/sheguo/sheguo_04.png",
              "imageable_id": 21,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:40:46.000Z",
              "updated_at": "2016-12-04T09:40:46.000Z"
            },
            {
              "id": 50,
              "name": "sheguo_07.png",
              "url": "/images/huanqiubushou/products/sheguo/sheguo_07.png",
              "imageable_id": 21,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:40:55.000Z",
              "updated_at": "2016-12-04T09:40:55.000Z"
            },
            {
              "id": 51,
              "name": "sheguo_08.png",
              "url": "/images/huanqiubushou/products/sheguo/sheguo_08.png",
              "imageable_id": 21,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:41:02.000Z",
              "updated_at": "2016-12-04T09:41:02.000Z"
            },
            {
              "id": 52,
              "name": "sheguo_09.png",
              "url": "/images/huanqiubushou/products/sheguo/sheguo_09.png",
              "imageable_id": 21,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:41:12.000Z",
              "updated_at": "2016-12-04T09:41:12.000Z"
            },
            {
              "id": 53,
              "name": "sheguo_11.png",
              "url": "/images/huanqiubushou/products/sheguo/sheguo_11.png",
              "imageable_id": 21,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:41:39.000Z",
              "updated_at": "2016-12-04T09:41:39.000Z"
            },
            {
              "id": 54,
              "name": "sheguo_13.png",
              "url": "/images/huanqiubushou/products/sheguo/sheguo_13.png",
              "imageable_id": 21,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:41:48.000Z",
              "updated_at": "2016-12-04T09:41:48.000Z"
            },
            {
              "id": 55,
              "name": "sheguo_15.png",
              "url": "/images/huanqiubushou/products/sheguo/sheguo_15.png",
              "imageable_id": 21,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:41:57.000Z",
              "updated_at": "2016-12-04T09:41:57.000Z"
            }
          ]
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
          "category_id": 8,
          "cagetory": "鲜果系",
          "pictures": [
            {
              "id": 38,
              "name": "1_02.png",
              "url": "/images/huanqiubushou/products/apple/1_02.png",
              "imageable_id": 22,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:37:44.000Z",
              "updated_at": "2016-12-04T09:37:44.000Z"
            },
            {
              "id": 39,
              "name": "1_05.png",
              "url": "/images/huanqiubushou/products/apple/1_05.png",
              "imageable_id": 22,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:38:04.000Z",
              "updated_at": "2016-12-04T09:38:04.000Z"
            },
            {
              "id": 40,
              "name": "1_08.png",
              "url": "/images/huanqiubushou/products/apple/1_08.png",
              "imageable_id": 22,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:38:18.000Z",
              "updated_at": "2016-12-04T09:38:18.000Z"
            },
            {
              "id": 41,
              "name": "1_10.png",
              "url": "/images/huanqiubushou/products/apple/1_10.png",
              "imageable_id": 22,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:38:33.000Z",
              "updated_at": "2016-12-04T09:38:33.000Z"
            },
            {
              "id": 42,
              "name": "1_13.png",
              "url": "/images/huanqiubushou/products/apple/1_13.png",
              "imageable_id": 22,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:38:57.000Z",
              "updated_at": "2016-12-04T09:38:57.000Z"
            },
            {
              "id": 43,
              "name": "spic1.png",
              "url": "/images/huanqiubushou/products/apple/spic1.png",
              "imageable_id": 22,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:39:26.000Z",
              "updated_at": "2016-12-04T09:39:26.000Z"
            },
            {
              "id": 44,
              "name": "spic2.png",
              "url": "/images/huanqiubushou/products/apple/spic3.png",
              "imageable_id": 22,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:39:44.000Z",
              "updated_at": "2016-12-04T09:39:44.000Z"
            },
            {
              "id": 45,
              "name": "spic2.png",
              "url": "/images/huanqiubushou/products/apple/spic2.png",
              "imageable_id": 22,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:40:27.000Z",
              "updated_at": "2016-12-04T09:40:27.000Z"
            },
            {
              "id": 47,
              "name": "spic3.png",
              "url": "/images/huanqiubushou/products/apple/spic3.png",
              "imageable_id": 22,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:40:38.000Z",
              "updated_at": "2016-12-04T09:40:38.000Z"
            },
            {
              "id": 49,
              "name": "spic4.png",
              "url": "/images/huanqiubushou/products/apple/spic4.png",
              "imageable_id": 22,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:40:48.000Z",
              "updated_at": "2016-12-04T09:40:48.000Z"
            }
          ]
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
          "category_id": 8,
          "cagetory": "鲜果系",
          "pictures": [
            {
              "id": 56,
              "name": "sheguo_15.png",
              "url": "/images/huanqiubushou/products/sheguo/sheguo_15.png",
              "imageable_id": 23,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:43:39.000Z",
              "updated_at": "2016-12-04T09:43:39.000Z"
            },
            {
              "id": 57,
              "name": "sheguo_13.png",
              "url": "/images/huanqiubushou/products/sheguo/sheguo_13.png",
              "imageable_id": 23,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:43:48.000Z",
              "updated_at": "2016-12-04T09:43:48.000Z"
            },
            {
              "id": 58,
              "name": "sheguo_11.png",
              "url": "/images/huanqiubushou/products/sheguo/sheguo_11.png",
              "imageable_id": 23,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:43:54.000Z",
              "updated_at": "2016-12-04T09:43:54.000Z"
            },
            {
              "id": 59,
              "name": "sheguo_01.png",
              "url": "/images/huanqiubushou/products/sheguo/sheguo_01.png",
              "imageable_id": 23,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:44:04.000Z",
              "updated_at": "2016-12-04T09:44:04.000Z"
            },
            {
              "id": 60,
              "name": "sheguo_04.png",
              "url": "/images/huanqiubushou/products/sheguo/sheguo_04.png",
              "imageable_id": 23,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:44:10.000Z",
              "updated_at": "2016-12-04T09:44:10.000Z"
            },
            {
              "id": 61,
              "name": "sheguo_07.png",
              "url": "/images/huanqiubushou/products/sheguo/sheguo_07.png",
              "imageable_id": 23,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:44:19.000Z",
              "updated_at": "2016-12-04T09:44:19.000Z"
            },
            {
              "id": 62,
              "name": "sheguo_08.png",
              "url": "/images/huanqiubushou/products/sheguo/sheguo_08.png",
              "imageable_id": 23,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:44:24.000Z",
              "updated_at": "2016-12-04T09:44:24.000Z"
            },
            {
              "id": 63,
              "name": "sheguo_09.png",
              "url": "/images/huanqiubushou/products/sheguo/sheguo_09.png",
              "imageable_id": 23,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:44:32.000Z",
              "updated_at": "2016-12-04T09:44:32.000Z"
            }
          ]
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
          "category_id": 8,
          "cagetory": "鲜果系",
          "pictures": [
            {
              "id": 64,
              "name": "lemon_01.png",
              "url": "/images/huanqiubushou/products/apple/lemon_01.png",
              "imageable_id": 24,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:45:48.000Z",
              "updated_at": "2016-12-04T09:45:48.000Z"
            },
            {
              "id": 65,
              "name": "lemon_03.png",
              "url": "/images/huanqiubushou/products/apple/lemon_03.png",
              "imageable_id": 24,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:45:57.000Z",
              "updated_at": "2016-12-04T09:45:57.000Z"
            },
            {
              "id": 66,
              "name": "lemon_04.png",
              "url": "/images/huanqiubushou/products/apple/lemon_04.png",
              "imageable_id": 24,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:46:05.000Z",
              "updated_at": "2016-12-04T09:46:05.000Z"
            },
            {
              "id": 67,
              "name": "lemon_05.png",
              "url": "/images/huanqiubushou/products/apple/lemon_05.png",
              "imageable_id": 24,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:46:15.000Z",
              "updated_at": "2016-12-04T09:46:15.000Z"
            },
            {
              "id": 68,
              "name": "lemon_08.png",
              "url": "/images/huanqiubushou/products/apple/lemon_08.png",
              "imageable_id": 24,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:46:23.000Z",
              "updated_at": "2016-12-04T09:46:23.000Z"
            },
            {
              "id": 69,
              "name": "lemon_12.png",
              "url": "/images/huanqiubushou/products/apple/lemon_12.png",
              "imageable_id": 24,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:46:51.000Z",
              "updated_at": "2016-12-04T09:46:51.000Z"
            },
            {
              "id": 70,
              "name": "lemon_13.png",
              "url": "/images/huanqiubushou/products/apple/lemon_13.png",
              "imageable_id": 24,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:46:58.000Z",
              "updated_at": "2016-12-04T09:46:58.000Z"
            },
            {
              "id": 71,
              "name": "lemon_14.png",
              "url": "/images/huanqiubushou/products/apple/lemon_14.png",
              "imageable_id": 24,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:47:04.000Z",
              "updated_at": "2016-12-04T09:47:04.000Z"
            },
            {
              "id": 72,
              "name": "lemon_16.png",
              "url": "/images/huanqiubushou/products/apple/lemon_16.png",
              "imageable_id": 24,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:47:11.000Z",
              "updated_at": "2016-12-04T09:47:11.000Z"
            },
            {
              "id": 73,
              "name": "lemon_18.png",
              "url": "/images/huanqiubushou/products/apple/lemon_18.png",
              "imageable_id": 24,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:47:29.000Z",
              "updated_at": "2016-12-04T09:47:29.000Z"
            },
            {
              "id": 74,
              "name": "lemon_20.png",
              "url": "/images/huanqiubushou/products/apple/lemon_20.png",
              "imageable_id": 24,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:47:39.000Z",
              "updated_at": "2016-12-04T09:47:39.000Z"
            }
          ]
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
          "category_id": 8,
          "cagetory": "鲜果系",
          "pictures": [
            {
              "id": 75,
              "name": "sangshen.png",
              "url": "/images/huanqiubushou/products/sangshen/sangshen.png",
              "imageable_id": 25,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:48:36.000Z",
              "updated_at": "2016-12-04T09:48:36.000Z"
            },
            {
              "id": 76,
              "name": "sangshen_03.png",
              "url": "/images/huanqiubushou/products/sangshen/sangshen_03.png",
              "imageable_id": 25,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:48:59.000Z",
              "updated_at": "2016-12-04T09:48:59.000Z"
            },
            {
              "id": 77,
              "name": "sangshen_06.png",
              "url": "/images/huanqiubushou/products/sangshen/sangshen_06.png",
              "imageable_id": 25,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:49:12.000Z",
              "updated_at": "2016-12-04T09:49:12.000Z"
            },
            {
              "id": 78,
              "name": "sangshen_08.png",
              "url": "/images/huanqiubushou/products/sangshen/sangshen_08.png",
              "imageable_id": 25,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:49:19.000Z",
              "updated_at": "2016-12-04T09:49:19.000Z"
            },
            {
              "id": 79,
              "name": "sangshen_10.png",
              "url": "/images/huanqiubushou/products/sangshen/sangshen_10.png",
              "imageable_id": 25,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:49:31.000Z",
              "updated_at": "2016-12-04T09:49:31.000Z"
            },
            {
              "id": 80,
              "name": "sangshen_12.png",
              "url": "/images/huanqiubushou/products/sangshen/sangshen_12.png",
              "imageable_id": 25,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:49:38.000Z",
              "updated_at": "2016-12-04T09:49:38.000Z"
            },
            {
              "id": 81,
              "name": "sangshen_15.png",
              "url": "/images/huanqiubushou/products/sangshen/sangshen_15.png",
              "imageable_id": 25,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:49:45.000Z",
              "updated_at": "2016-12-04T09:49:45.000Z"
            }
          ]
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
          "category_id": 8,
          "cagetory": "鲜果系",
          "pictures": []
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
          "category_id": 8,
          "cagetory": "鲜果系",
          "pictures": [
            {
              "id": 9,
              "name": "boluo_01.png",
              "url": "/images/huanqiubushou/products/boluo/boluo_01.png",
              "imageable_id": 18,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:10:10.000Z",
              "updated_at": "2016-12-04T09:10:10.000Z"
            },
            {
              "id": 10,
              "name": "boluo_02.png",
              "url": "/images/huanqiubushou/products/boluo/boluo_02.png",
              "imageable_id": 18,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:10:51.000Z",
              "updated_at": "2016-12-04T09:10:51.000Z"
            },
            {
              "id": 11,
              "name": "boluo_03.png",
              "url": "/images/huanqiubushou/products/boluo/boluo_03.png",
              "imageable_id": 18,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:11:06.000Z",
              "updated_at": "2016-12-04T09:11:06.000Z"
            },
            {
              "id": 12,
              "name": "boluo_04.png",
              "url": "/images/huanqiubushou/products/boluo/boluo_04.png",
              "imageable_id": 18,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:11:14.000Z",
              "updated_at": "2016-12-04T09:11:14.000Z"
            },
            {
              "id": 13,
              "name": "boluo_05.png",
              "url": "/images/huanqiubushou/products/boluo/boluo_05.png",
              "imageable_id": 18,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:11:26.000Z",
              "updated_at": "2016-12-04T09:11:26.000Z"
            },
            {
              "id": 14,
              "name": "boluo_06.png",
              "url": "/images/huanqiubushou/products/boluo/boluo_06.png",
              "imageable_id": 18,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:11:39.000Z",
              "updated_at": "2016-12-04T09:11:39.000Z"
            },
            {
              "id": 15,
              "name": "boluo_07.png",
              "url": "/images/huanqiubushou/products/boluo/boluo_07.png",
              "imageable_id": 18,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:11:48.000Z",
              "updated_at": "2016-12-04T09:11:48.000Z"
            },
            {
              "id": 16,
              "name": "boluo_08.png",
              "url": "/images/huanqiubushou/products/boluo/boluo_08.png",
              "imageable_id": 18,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:12:03.000Z",
              "updated_at": "2016-12-04T09:12:03.000Z"
            },
            {
              "id": 17,
              "name": "boluo_10.png",
              "url": "/images/huanqiubushou/products/boluo/boluo_10.png",
              "imageable_id": 18,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:12:27.000Z",
              "updated_at": "2016-12-04T09:12:27.000Z"
            },
            {
              "id": 18,
              "name": "boluo_12.png",
              "url": "/images/huanqiubushou/products/boluo/boluo_12.png",
              "imageable_id": 18,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:12:44.000Z",
              "updated_at": "2016-12-04T09:12:44.000Z"
            }
          ]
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