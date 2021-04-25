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
{"categoryId":17011000,
"name":"풍성한 고기 반찬",
"items": 
[{"detailHash":2,"image":"https://cdn.bmf.kr/_data/product/H077F/f2a7b4df359c850b1a9eb57e17ddf6fc.jpg","alt":"[소중한식사] 경상도 한상차림","deliveryType":"새벽배송 전국택배","title":"[소중한식사] 경상도 한상차림","description":"경상도 명물 요리 세 가지를 한 상에!","normalPrice":39000,"salePrice":31200,"badge":"이벤트특가"}]},
{"categoryId":17011100,
"name":"바다향가득 반찬",
"items":[{"detailHash":3,"image":"https://cdn.bmf.kr/_data/product/H9881/f2a7b4df359c850b1a9eb57e17ddf6fc.jpg","alt":"[소중한식사] 경상도 한상차림","deliveryType":"새벽배송 전국택배","title":"[소중한식사] 경상도 한상차림","description":"경상도 명물 요리 세 가지를 한 상에!","normalPrice":39000,"salePrice":31200,"badge":"이벤트특가"}]},
{"categoryId":17011200,
"name":"할인특가 세트 상상상",
"items":[{"detailHash":1,"image":"https://cdn.bmf.kr/_data/product/H9881/f2a7b4df359c850b1a9eb57e17ddf6fc.jpg","alt":"[소중한식사] 경상도 한상차림","deliveryType":"새벽배송 전국택배","title":"[소중한식사] 경상도 한상차림","description":"경상도 명물 요리 세 가지를 한 상에!","normalPrice":39000,"salePrice":31200,"badge":"이벤트특가"}]}]
```

---

## Item API

### Item Read

- Description : 특정 아이템을 가져옴

- Request

```http
GET /api/item/{columnId}
```

- Response

```json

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