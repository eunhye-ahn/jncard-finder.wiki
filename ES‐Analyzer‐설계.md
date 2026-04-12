# ES-Analyzer 설계
 
## Analyzer 구조
 
```
analyzer = char_filter → tokenizer → token_filter
```
 
| 단계 | 역할 | 예시 |
|------|------|------|
| `char_filter` | 쪼개기 전 전처리 | HTML 태그 제거 |
| `tokenizer` | 실제로 쪼개는 것 | nori_tokenizer |
| `filter` | 쪼갠 후 후처리 | 조사 제거, 소문자 변환 |
 
---
 
## filter - nori_part_of_speech
 
조사, 어미, 접속사 같은 불필요한 품사를 제거하는 필터
 
```
"삼성전자의 스마트폰" 입력 시
 
filter 없음 → [삼성전자, 의, 스마트폰]
filter 있음 → [삼성전자, 스마트폰]   // "의" 제거
```
 
---
 
## tokenizer 커스텀 정의
 
> analyzer 안에 tokenizer를 인라인으로 정의할 수 없어서 반드시 분리해야 한다.
 
```json
// 불가능
"analyzer": {
  "nori_analyzer": {
    "type": "custom",
    "tokenizer": {
      "type": "nori_tokenizer",
      "decompound_mode": "mixed"
    }
  }
}
 
// 분리해서 이름으로 참조
"tokenizer": {
  "nori_tokenizer": {
    "type": "nori_tokenizer",
    "decompound_mode": "mixed"
  }
},
"analyzer": {
  "nori_analyzer": {
    "type": "custom",
    "tokenizer": "nori_tokenizer",
    "filter": ["nori_part_of_speech"]
  }
}
```
 
---
 
## decompound_mode
 
복합어를 어떻게 처리할지 결정하는 옵션
 
| 모드 | 동작 | 결과 |
|------|------|------|
| `none` | 쪼개지 않음 | 삼성전자 → [삼성전자] |
| `discard` (기본값) | 쪼개고 원형 버림 | 삼성전자 → [삼성, 전자] |
| `mixed` | 쪼개고 원형도 보존 | 삼성전자 → [삼성전자, 삼성, 전자] |
 
### discard 문제점
 
```
"삼성전자" 색인 → [삼성, 전자]   // 원형 없음
 
"전자제품" 검색 → [전자, 제품]
역색인에 "전자" 있음 → 의도치 않은 문서 매칭 발생 가능
```
 
### mixed 권장 상황
 
- 통합검색 (여러 필드 동시 검색)
- 복합어가 많은 도메인 (의료, 법률, 쇼핑몰 등)
- 검색 정확도가 중요한 서비스
 
> **트레이드오프**: mixed는 토큰이 많아져서 역색인 크기가 커지고 색인 속도가 약간 느려진다.
 
---
 