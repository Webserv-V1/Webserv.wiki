* webserv는 클라이언트와 소켓통신을 합니다.
* webserv는 nginx를 토대로 멀티플렉싱을 통한 소켓통신을 진행합니다.(다중스레드나 다중프로세스는 사용하지 않았습니다.)

소켓통신 하는 방법을 알아봅시다.

# 소켓통신 기본지식.
* 서버 소켓통신은 6가지의 순서로 진행됩니다. 같이 살펴 봅시다.

<img width="630" alt="스크린샷 2022-03-17 오후 7 52 22" src="https://user-images.githubusercontent.com/52343427/158794678-92eff47c-35ee-4b7f-bdbe-388efdbba07f.png">
>위와같은 순서로 통신이 이루어집니다. 


1. socket() 함수
* socket ()은 통신을 위한 끝점을 만들고 파일을 반환합니다.
* 소켓통신이 반환하는 값은, fd에 관한 번호입니다. 0, 1, 2를 제외한 사용가능한 fd중 가장 낮은 번호의 파일이 됩니다.
* 실패시 -1이 반환됩니다.
* domain : 인터넷을 통해 통신할 지, 같은 시스템 내에서 프로세스 끼리 통신할 지의 여부를 설정합니다.(webserv에서는 IPv4 인터넷 프로토콜을 사용하기 위해 PF_INET를 사용했습니다. , 주소 체계를 사용하실분은 AF를 사용하셔야합니다.)
* type : 데이터의 전송 형태 지정(webserv에서는 클라이언트와 서버간 양방향 통신을 하기 때문에, SOCK_STREAM을 사용합니다.순차적이고 안정적인 양방향 연결 기반 제공 바이트 스트림 입니다.)
* protocol : 통신에 있어 특정 프로토콜을 사용을 지정하기 위한 변수이며, 보통 0 값을 사용합니다.(webserv에서는 클라이언트와 서버간 소켓통신이 연결되어있습니다.)

형태
```
       #include <sys/socket.h>
       int socket(int domain, int type, int protocol);
```

webserv에서 사용한 socket
```
// 1. socket 하나를 생성한다.
if ((serv_sock = socket(PF_INET, SOCK_STREAM, 0)) == -1)
	error_handling("socket() error");
```

