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
```
{
    "code": "200",
    "desc": "OK"
}
```

## Wish Item
### /item/list
아이템 조회
* to : 페이지
* length : 한 페이지에 아이템 개수
```
/item/list.json?to=1&length=10
```
```
{
    "data": {
        "items": [{
            "id": 5,
            "created": "2014-12-03T00:00:00Z",
            "modified": "2014-12-03T00:00:00Z",
            "name": "노트북",
            "link": "http://itempage3.auction.co.kr/detailview.aspx?itemno=B213306012",
            "status": "W"
        }, {
            "id": 6,
            "created": "2014-12-20T00:00:00Z",
            "modified": "2014-12-20T00:00:00Z",
            "name": "쇼퍼백",
            "link": "http://www.parisandyou.co.kr/product/detail.html?product_no=142&cate_no=26&display_group=2",
            "status": "W"
        }, {
            "id": 7,
            "created": "2014-12-28T00:00:00Z",
            "modified": "2014-12-28T00:00:00Z",
            "name": "스피킹",
            "link": "http://www.ebslang.co.kr/event/eventFullScreen.ebs?event_id=2486",
            "status": "W"
        }]
    },
    "code": "200",
    "desc": "OK"
}
```
### /item/add.json
아이템 추가 (POST)
```
/item/add.json
```
```
{
    "code": "200",
    "desc": "OK"
}
```
### /item/{item_id}/delete
아이템 삭제
```
/item/1/delete.json
```
```
{
    "code": "200",
    "desc": "OK"
}
```

## Exceptions

로그인 요청
```
{
    "code": "401",
    "desc": "Authorize Error"
}
```

데이터 없음
```
{
    "code": "404",
    "desc": "Not Found"
}
```

잘못된 요청
```
{
    "code": "400",
    "desc": "Bad Request"
}
```


# for debug

## /user/home.bap
사용자 조회
```
/user/home.bap
```

## /item/list.bap
아이템 조회
```
/item/list.bap
```

## item/add.bap
아이템 추가
```
/item/add.bap
```
