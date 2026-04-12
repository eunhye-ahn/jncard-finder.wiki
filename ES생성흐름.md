# 인덱스 생성 구조

```
PUT /my_index
{
  "settings": {
    "analysis": {
      "tokenizer": { ... },
      "analyzer":  { ... }
    }
  },
  "mappings": {
    "properties": {
      "필드명": { "type": "..." }
    }
  }
}
```

## 매핑이란?
> ES가 문서를 색인할 때 이 필드는 어떤 타입이고, 어떤 analyzer로 분석할지를 정의해놓은 설계도

## 필드타입 선택 기준
전문 검색 (형태소 분석)text
정확 일치 필터, 정렬, 집계keyword
검색 + 필터/집계 둘 다keyword + fields.text 멀티필드

### keyword가 정렬/집계가 되는 이유
- text는 형태소 분석으로 토큰을 쪼개 저장하기 때문에 원본 값이 없어진다.
- keyword는 원본 문자열 그대로 저장하기 때문에 정렬/집계가 가능하다.


# 색인과 역색인
## 색인
> 데이터를 검색 가능한 형태로 변환해서 저장하는 것
```
"삼성전자의 스마트폰" → nori 분석 
→ [삼성전자, 스마트폰] 으로 쪼개서 저장
```

## 역색인
> 토큰을 키로, 해당 토큰을 가진 문서를 값으로 저장
- RDBMS (like '%스마트폰%')
→ 문서 전체를 순차적으로 스캔

- ES (text + nori)
→ 역색인에서 토큰 키로 바로 조회 → 빠름


# Analyzer 설계
analyzer = char_filter → tokenizer → token_filter
char_filter쪼개기 전 전처리HTML 태그 제거
tokenizer실제로 쪼개는 것nori_tokenizerfilter쪼갠 후 후처리조사 제거, 소문자 변환

