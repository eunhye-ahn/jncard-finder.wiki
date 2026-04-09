## ES 검색 동작 흐름

### 전체 흐름

```
클라이언트 요청
    → buildQuery() 로 NativeQuery 생성
    → elasticsearchOperations.search() 로 ES 서버에 HTTP 요청
    → ES가 인덱스에서 역색인으로 매칭 문서 탐색
    → 각 문서마다 _score 계산
    → SearchHits<StoreDocument> 로 결과 반환
    → hits.getSearchHits() 로 List<SearchHit> 꺼냄
    → 각 hit에서 getContent() 로 StoreDocument 꺼냄
    → DTO 변환 후 응답
```

### ES 내부에서 하는 일

| 단계 | 설명 |
|------|------|
| 역색인 탐색 | 검색어와 매칭되는 문서 찾기 |
| _score 계산 | 검색어와 얼마나 관련있는지 점수 산출 |
| doc_values 참조 | 정렬 · 집계에 사용 |
| 결과 반환 | 매칭된 문서를 hit 단위로 묶어서 반환 |

### 반환 구조

```java
SearchHits<StoreDocument>       // 전체 묶음
    └── List<SearchHit>         // hit 목록
            └── getContent()    // StoreDocument (실제 문서)
            └── getScore()      // _score (관련도 점수)
            └── getSortValues() // 정렬값 [score, storeId] → 커서에 사용
```