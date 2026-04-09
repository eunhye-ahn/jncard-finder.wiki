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