## ES 저장 구조

### 내부 저장 방식

| 구조 | 용도 |
|------|------|
| 역색인 (Inverted Index) | 검색용 |
| doc_values | 정렬 · 집계용 |

### 필드 타입별 정렬 가능 여부

| 필드 타입 | doc_values | 정렬 |
|-----------|-----------|------|
| keyword / integer / float | O | O |
| _score | ES 내부 계산값 | O |
| text | X | X |
| _id | 메타필드 | X |

> `_score` 는 ES가 내부적으로 계산해서 doc_values에 올려두기 때문에 정렬 가능

### id 설계 결론

`_id` 는 정렬이 불가능하기 때문에, 커서 페이징의 보조 정렬키로 쓸 unique 필드가 별도로 필요함

| | 필드 | 역할 |
|--|------|------|
| ES | `_id` | ES 메타필드 (정렬 불가) |
| ES | `storeId` (keyword) | RDB 연결 + 정렬용 |
| RDB | `id` (PK) | storeId와 동일한 값 |