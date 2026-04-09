## 쿼리 실행 방식 비교

### QueryDSL (JPA)

| 레이어 | 역할 |
|--------|------|
| Repository 인터페이스 구현체 | 쿼리 빌드 |
| Service | 비즈니스 로직 + 쿼리 실행 |

역할이 명확하게 분리됨

JPA와 같은 DB를 바라보기 때문에 혼선을 줄이려고
**한 Repository에 다중 상속**시켜서 처리

### Elasticsearch

| 레이어 | 역할 |
|--------|------|
| Service | 쿼리 빌드 + 쿼리 실행 혼재 |

`ElasticsearchOperations` 가 쿼리 실행기 역할을 하는데,
`buildQuery()` (쿼리 빌드) 와 `.search()` (쿼리 실행) 를 Service 안에서 같이 처리함

```java
NativeQuery query = buildQuery(request);   // 빌드
elasticsearchOperations.search(query, StoreDocument.class);  // 실행
```

ES는 DB가 아닌 **인덱스**를 바라보기 때문에
굳이 Repository로 통일시킬 필요 없이 Service에서 처리해도 무방