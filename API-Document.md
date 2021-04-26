# API Document

## Category API

### Category Read

- Description : 모든 카테고리목록 조회

- Request

```http
GET /main
```

- Response

```json
[
    {
        "categoryId": 17011000,
        "name": "풍성한 고기 반찬",
        "items": [
            {
                "detailHash": "H9882",
                "image": "https://cdn.bmf.kr/_data/product/H077F/f2a7b4df359c850b1a9eb57e17ddf6fc.jpg",
                "alt": "[소중한식사] 경상도 한상차림",
                "deliveryType": [
                    "새벽배송 전국택배"
                ],
                "title": "[소중한식사] 경상도 한상차림",
                "description": "경상도 명물 요리 세 가지를 한 상에!",
                "normalPrice": 39000,
                "salePrice": 31200,
                "badge": [
                    "이벤트특가"
                ]
            }
        ]
    },
    {
        "categoryId": 17011100,
        "name": "바다향가득 반찬",
        "items": [
            {
                "detailHash": "H9883",
                "image": "https://cdn.bmf.kr/_data/product/H9881/f2a7b4df359c850b1a9eb57e17ddf6fc.jpg",
                "alt": "[소중한식사] 경상도 한상차림",
                "deliveryType": [
                    "새벽배송 전국택배"
                ],
                "title": "[소중한식사] 경상도 한상차림",
                "description": "경상도 명물 요리 세 가지를 한 상에!",
                "normalPrice": 39000,
                "salePrice": 31200,
                "badge": [
                    "론칭특가",
                    " 이벤트특가"
                ]
            }
        ]
    },
    {
        "categoryId": 17011200,
        "name": "할인특가 세트 상상상",
        "items": [
            {
                "detailHash": "H9881",
                "image": "https://cdn.bmf.kr/_data/product/H9881/f2a7b4df359c850b1a9eb57e17ddf6fc.jpg",
                "alt": "[소중한식사] 경상도 한상차림",
                "deliveryType": [
                    "새벽배송 전국택배"
                ],
                "title": "[소중한식사] 경상도 한상차림",
                "description": "경상도 명물 요리 세 가지를 한 상에!",
                "normalPrice": 39000,
                "salePrice": 31200,
                "badge": [
                    "이벤트특가"
                ]
            }
        ]
    }
]
```

---

## Item API

### Item Read

- Description : 특정 아이템을 가져옴

- Request

```http
GET /detail/{categoryId}/{hash}
```

- Response

```json
{
    "detailHash": "H9881",
    "topImage": "https://cdn.bmf.kr/_data/product/HDF4C/954b78f9111bbef54ede9fdcdf1298d8.jpg",
    "thumbImages": [
        "https://cdn.bmf.kr/_data/product/H9881/910a01a81c49cb75414edb759237501f.jpg",
        " https://cdn.bmf.kr/_data/product/H9881/910a01a81c49cb75414edb759237501f.jpg"
    ],
    "productDescription": "경상도 명물 요리 세 가지를 한 상에!",
    "point": 312,
    "deliveryInfo": "서울 경기 새벽배송 / 전국택배 (제주 및 도서산간 불가) [화 · 수 · 목 · 금 · 토] 수령 가능한 상품입니다.",
    "deliveryFee": "2,500원 (40,000원 이상 구매 시 무료)",
    "prices": [
        "39000"
    ],
    "detailSection": [
        "http://public.codesquad.kr/jk/storeapp/data/detail/H602F/670e7deefe1d84a4f4e058655fbd4d7c.jpg",
        " http://public.codesquad.kr/jk/storeapp/data/detail/H602F/1898cda038e92454395b8ffca8cd4393.jpg",
        " http://public.codesquad.kr/jk/storeapp/data/detail/H602F/49516d302dad870fbdd75cf98a01eae4.jpg",
        " http://public.codesquad.kr/jk/storeapp/data/detail/H602F/c1bb6fe4f72fcea27ea989ae48c61c86.jpg",
        " http://public.codesquad.kr/jk/storeapp/data/detail/H602F/49afed8d3ec417b39ce8de456fc6661c.jpg",
        " http://public.codesquad.kr/jk/storeapp/data/detail/H602F/e62762e63f3e12dc2857a065badf1eea.jpg",
        " http://public.codesquad.kr/jk/storeapp/data/detail/H602F/31103ab946bff52b709ec6891e768c05.jpg",
        "  http://public.codesquad.kr/jk/storeapp/data/detail/H602F/f84dc16f4f6d97661bd13d587a72d6b1.jpg",
        " http://public.codesquad.kr/jk/storeapp/data/detail/H602F/fd3f49614f731a0610a5409c0deb3c60.jpg"
    ]
}
```

## Order API

### Order by POST

- Description : 특정 아이템을 주문

- Request

```http
POST /detail/{categoryId}/{hash}
```
- Request Body

```json
{
    "orderCount" : int
}
```

- Response

```json
no response body
```

- History의 create는 서버에서 모든 api가 호출될 때 마다 호출되도록 구현
- History의 update/delete는 불가능하도록 구현
---

## References

### REST API design with Spring
- https://spring.io/guides/gs/rest-service/
- https://spring.io/guides/tutorials/rest/

### RESTful URL design
- https://restfulapi.net/resource-naming/
- https://digitalbourgeois.tistory.com/54
- https://sanghaklee.tistory.com/57
- https://apiguide.readthedocs.io/en/latest/build_and_publish/use_RESTful_urls.html

### API Documentation
- https://learning.postman.com/docs/publishing-your-api/documenting-your-api/
- https://swagger.io/resources/articles/documenting-apis-with-swagger/
- https://stripe.com/docs/api/expanding_objects