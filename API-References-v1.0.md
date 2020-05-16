## Index

1. [Sample](#1-sample)

## 1. Auth

### Sample

### 특정 탭의 상품들을 가져오기

`GET /one-plus-one/products/:device?id=5e85840a9fd35c9a446c39a3&start=0&count=10`

**Input**

`params`

| name | type | description |
| :--: | :--: | :---------: |
| device | string | web 또는 android |

`query`

| name | type | description | etc |
| :--: | :--: | :---------: | :-: |
| id | string | 탭 id | _id |
| start | number | 시작 인덱스 | |
| count | number | 가져올 데이터의 수 | |

**Output**

`body`

| name | type | description |
| :--: | :--: | :---------: |
| items | object array | 상품 정보 리스트 |

```json
{
  "status": "success",
  "data": {
    "items": [
      {
        "discountRate": 73.71,
        "parentChannelId": 1109,
        "images": {
          "list": "https://images.studyship.com/image.jpg"
        }
      }
    ],
    "start": 0,
    "count": 1,
    "total": 1
  }
}
```
