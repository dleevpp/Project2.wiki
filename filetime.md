## 요약
text1, text2 두 파일의 시간 정보를 가져오는 함수이다.

## 기능
text1과 text2 두 파일의 last modification time인 stat.st_mtime 을 localtime() 함수를 통해 struct tm 형태로 가져온다.
localtime() 함수는 내부에 static buffer를 두고 이 값에 대한 포인터나 실패 시 NULL 을 반환하기 때문에 반환값을 포인터로 받아오고 NULL인지 검사하고 통과하면 포인터가 가리키는 값을 time1 또는 time2에 저장한다.
만약 파일의 last modification time 이 NULL 일 경우 exit 해준다.

## 결과 예시
```
실패시
time1 / time 2 is null 
```
