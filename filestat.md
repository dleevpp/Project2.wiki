## 정의
#include <sys/types.h> 

#include <sys/stat.h> 

#include <unistd.h>

int stat(const char *path, struct stat *buf);
## 파라미터
path - 파일 명 또는 파일에 대한 상대 경로 또는 절대 경로
buf  - 파일의 상태 및 정보를 저장할 buf 구조체
## 활용
파일의 크기, 권한, 생성일시, 최종 변경일 등, 파일의 상태나 파일의 정보를 얻는 함수입니다.