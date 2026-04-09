
역색인 : 검색용
doc_value : 정렬, 집계용

keyword, integer, float 정렬가능
text, _id : 정렬불가

score는 ES에서 내부적으로 계산하여 doc_value에 올라와 있으므로 정렬가능
_id는 메타필드에 매핑되므로 
별도의 정렬을 위한 unique가 보장된 storeId 필요


