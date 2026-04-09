## 전체 구조
```mermaid
flowchart TD
    N[NativeQuery]
    N --> W[withQuery\nbool / must / filter]
    N --> S[withSearchAfter\n커서 페이징]
    N --> O[withSort\n_score → storeId]
    N --> P[withPageable\nsize+1 hasNext 판별]
    W --> M[must\nAND 점수반영]
    W --> F[filter\nAND 빠름]
```

---

## 1. withQuery (bool 쿼리)

```
bool 쿼리
├── must   → score O → multiMatch → 여러 필드 키워드 검색
│   b.must(m->m.multiMatch(mm->mm
│       .query(request.getQ())
│       .fields("storeName","address","category")));
│
└── filter → score X → term → 정확히 일치 (형태소 분석 X)
    b.filter(f->f.term(t->t
        .field("sido")
        .value(request.getSido())));
```

| 구분 | score | 쿼리 | 특징 |
|------|-------|------|------|
| `must` | O | `multiMatch` | 여러 필드 키워드 검색 |
| `filter` | X | `term` | 정확히 일치, 형태소 분석 X |

---

## 2. withSearchAfter vs withPageable

| | 역할 |
|--|------|
| `withSearchAfter` | 어디서부터 가져올지 (cursor 위치) |
| `withPageable` | 몇 개 가져올지 (size 지정) |

### offset 페이징 (withPageable만)
```java
NativeQuery query = NativeQuery.builder()
    .withQuery(...)
    .withSort(...)
    .withPageable(PageRequest.of(page, size)) // 하나로 해결
    .build();
```

### 커서 페이징 (withSearchAfter + withPageable)
```java
NativeQuery query = NativeQuery.builder()
    .withQuery(...)
    .withSort(...)
    .withSearchAfter(lastStoreId) // 어디서부터
    .withPageable(PageRequest.ofSize(size)) // 몇 개
    .build();
```

---

## 3. 커서 페이징 처리 흐름

\```
1. withSearchAfter
   url에 커서 담겨있으면 → 디코딩 → 배열로 변환 (ES가 인식하기 위해) / 없으면 null(자동 처음위치부터)


2. withSort
   정렬 기준 지정
    Keyword, Integer, Float 타입만 가능
    Text, metaField 등 불가

3. withPageable
   PageRequest.of(0, request.getSize() + 1)
   → hasNextPage 판별을 위해 +1

[ 쿼리에 넣기 위한 계산로직들  ]
- hasNextPage 판별
   hasNext = hitList.size() > request.getSize()
- hitList 반환할 데이터 추출 : +1 제거
   hasNext == true → hitList = hitList.subList(0, request.getSize())
- nextCursor 추출
   lastHit = hitList.get(hitList.size() - 1)
   → 인코딩 → 문자열로 변환 → url로 전달 : nextCursor

---

## 4. 최종 반환 구조

```java
response.builder()
    .result(resultDtos)   // hitList → dto 변환 → List로 묶기
    .nextCursor(..)       // 마지막 위치 → 다음 요청에서 withSearchAfter에 사용
    .hasNext(..)          // 다음 페이지 여부
    .build();
```







