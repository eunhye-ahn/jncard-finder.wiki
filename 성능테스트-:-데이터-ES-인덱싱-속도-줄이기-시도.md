```
데이터 색인
    ↓
메모리 버퍼에 쌓임 (아직 검색 불가)
    ↓
refresh (1초마다)
    ↓
세그먼트 생성 (이제 검색 가능)
    ↓
flush (주기적으로)
    ↓
디스크에 영구 저장
```
세그먼트 : es 내부 검색용 파일 -> 역색인 구조로 만들어지 파일
실시간 검색처럼 느껴지도록 1초마다 refresh


문제①: JPA saveAll 단건 INSERT 
  → JDBC batchUpdate로 해결
  → DB save 192초 → 3.5초 (54배)

문제②: ES 1초마다 자동 refresh로 segment merge 부하
  → refresh_interval 비활성화로 해결
  → 색인 중 불필요한 refresh 제거

문제③: 청크 사이즈 최적화
  → 1,000건 → 5,000건으로 조정
  → 네트워크 왕복 107번 → 22번
