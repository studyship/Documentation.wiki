## Index

1. [Study](#1-Study)
- `GET` /studies

## 1. Study

### 스터디 목록 가져오기

`GET /studies`

**Input**

`params`

| name | type | description |
| :--: | :--: | :---------: |
| - | - | - |


`query`

| name | type | description | etc |
| :--: | :--: | :---------: | :-: |
| - | - | - | - |

**Output**

`body`

| name | type | description |
| :--: | :--: | :---------: |
| studies | object array | 스터디 목록 |

```json
{
  "status": "success",
  "data": {
    "studies": [
      {
        "id": 3,
        "title": "왕초보 리액트 스터디",
        "description": 1109,
        "goal": "리액트 맛보기",
        "level": "입문",
        "place": "서초동",
        "captain": {
           "id": 1,
           "username": "김수민",
           "thumbnail": null
        },
        "thumbnail": null
      }
    ],
    "start": 0,
    "count": 1,
    "total": 1
  }
}
```
