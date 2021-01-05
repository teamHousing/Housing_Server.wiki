###

| Figma |
| ------- |

### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /service/:idx | 서비스 상단 |

### ㅤ

| client |
| ------- |
|<img width="300" alt="client_banner" src="https://user-images.githubusercontent.com/45225513/101244012-408b2a80-3747-11eb-853a-601c0d279d29.png">|



### ㅤ

### 



### ㅤ


## Response Body

```
{
  "data" :{
	"id":"recommendId(number)",
	"title":"서비스 제목(string)",
	"star":"별점(number)",
	"review":"리뷰갯수(number)",
	"heart":"좋아요 갯수(number)",
	"price":"가격(number)",
	"layer":"서비스 카테고리 순서?(string)",
	"ServiceImgs:"[{
		"id":"서비스 디테일 이미지PK(number)",
		"img":"서비스 디테일 이미지(string)",
	},{"..."},{"..."}]
}

```
| 변수명 | 타입               |  설명               | 
| ------ | ------------------| ------------------|
| image  | image | 상단 사진 여러장.. |
| title  | string | 제목 |
| star  | int | 별점 |
| review  | int | 후기 수 |
| heart  | int | 좋아요 수 |
| price | int | 가격 |
| layer | string | 위에 디자인 > 로고 > ... |

### < Success >

- 데이터, 통신 오류 없을 시
```json
{
    "status": 200,
    "message": "서비스 상단 정보 불러오기 성공",
    "data": {
        "title": "사랑받는 디자이너로 성장하는 방법 알려드립니다.",
        "id": 1,
        "star": 5,
        "review": 0,
        "heart": 0,
        "price": 100000,
        "layer": "디자인 > 디자인",
        "ServiceImgs": []
    }
}
```

< Fail >
- 데이터 없을 시
```json
{
    "status": 200,
    "message": "서비스 상단 정보 불러오기 성공",
    "data": null
}
```

### 
#### ㅤ
-DB 오류, 통신오류
```json
{
  "status":500,
  "message":"추천리스트불러오기 실패"
}
```
   

### 