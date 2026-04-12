# Analyzer 설계
analyzer = char_filter → tokenizer → token_filter
char_filter쪼개기 전 전처리HTML 태그 제거
tokenizer실제로 쪼개는 것nori_tokenizer
filter쪼갠 후 후처리조사 제거, 소문자 변환

filter 중 nori_part_of_speech 필터 역할 : 조사 제거

tokenizer 커스텀 정의
analyzer 안에 tokenizer를 인라인으로 정의할 수 없어서 반드시 분리해야 한다.

decompound_mode : 복합어를 어떻게 처리할지 결정하는 옵션
none쪼개지 않음
discard (기본값)쪼개고 원형 버림
mixed쪼개고 원형도 보존

discard 문제점 : 의도치않은 매칭 발생 가능성 있음
mixed 권장 상황 : 통합검색(여러필드 동시검색), 복합어가 많은 도메인, 검색 정확도가 중요한 서비스
> 트레이드오프: mixed는 토큰이 많아져서 역색인 크기가 커지고 색인 속도가 약간 느려진다.

토큰 매칭 흐름
색인할 때와 검색할 때 같은 analyzer를 써야 토큰이 일치한다.
```
# 1. 색인 시 (analyzer: nori_analyzer)
"삼성전자 스마트폰" → [삼성전자, 스마트폰]
                              ↓
                    역색인에 저장
                    삼성전자 → [문서1]
                    스마트폰 → [문서1]

# 2. 검색 시 (search_analyzer: nori_analyzer)
"삼성전자" → [삼성전자]
                 ↓
          역색인에서 조회 → 문서1 반환
```
