# Anchovy Server APIs

## User

### /user/info
사용자 정보 조회
```
/user/info.json
```
```
{
    "data": {
        "profile": {
            "id": 1,
            "profile_image_url": "http://pbs.twimg.com/profile_images/1166236216/jaeman_normal.jpg"
        }
    },
    "code": "200",
    "desc": "OK"
}
```
### /user/logout
로그아웃
```
/user/logouot
```

## Wish Item
### /item/list
아이템 조회
```
/item/list.json
```
### /item/add.json
아이템 추가
```
/item/add.json
```
### /item/{item_id}/delete
아이템 삭제
```
/item/1/delete.json
```

# for debug

### 