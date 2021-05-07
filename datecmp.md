## 요약
text1, text2 두 파일의 수정 날짜(월/일)를 서로 비교하는 함수

## 기능
text1과 text2 두 파일의 수정 시간 month와 date를 서로 비교하여 어느 쪽이 더 이른지 혹은 서로 같은 날짜에 수정되었는지를 출력한다.   
month는 struct tm의 tm_mon, date는 struct tm의 tm_mday이다.

## 결과 예시
```
date compare
text1 is early
```
