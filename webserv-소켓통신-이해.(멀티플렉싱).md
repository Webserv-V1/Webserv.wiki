* webserv는 클라이언트와 소켓통신을 합니다.
* webserv는 nginx를 토대로 멀티플렉싱을 통한 소켓통신을 진행합니다.(다중스레드나 다중프로세스는 사용하지 않았습니다.)

소켓통신 하는 방법을 알아봅시다.

# 소켓통신 기본지식.
* 서버 소켓통신은 6가지의 순서로 진행됩니다. 같이 살펴 봅시다.

<img width="630" alt="스크린샷 2022-03-17 오후 7 52 22" src="https://user-images.githubusercontent.com/52343427/158794678-92eff47c-35ee-4b7f-bdbe-388efdbba07f.png">

>위와같은 순서로 통신이 이루어집니다. 

# 소켓통신 1부 (입력대기상태 만들기 : socket(), bind(), listen())
1. socket() 함수
* 소켓통신을 하기위해선 먼저 소켓을 만들어야겠죠? socket함수를 이용해 원하는 특성을 가진 socket을 만듭니다.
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

2. bind() 함수
* 소켓을 생성했으니, 해당 소켓에 IP주소와 포트를 할당해 봅시다.
* sockfd 는 socket함수로 만든 fd를 넣어주면 된다.
* addr은 socket이 어떤 특성을 가지는지 sockaddr를 사용해서 부여한다. 
* addr에 4가지 항목중 sin_family = AF_INET(ipv4 사용), sin_addr = ip 주소 , sin_port = 포트
* addrlen는 sockaddr 주소 길이를 넣어줍니다.

https://ubiquitous4g.tistory.com/31

```
      #include <sys/socket.h>
       int bind(int sockfd , const struct sockaddr *addr , 
                socklen_t addrlen );
```

```
           struct sockaddr_in {
               sa_family_t sa_family;
               uint16_t sin_port;
               struct in_addr sin_addr;
               char sin_zero[14];
           }
```

```
	// 2. socket에 IP와 Port 번호를 할당한다.
	memset(&serv_adr, 0, sizeof(serv_adr));
	serv_adr.sin_family = AF_INET;
	serv_adr.sin_addr.s_addr = htonl(INADDR_ANY);
	serv_adr.sin_port = htons(atoi(argv[1]));
	if (bind(serv_sock, reinterpret_cast<struct sockaddr*>(&serv_adr), sizeof(serv_adr)) == -1)
		error_handling("bind() error");
```

3. listen
* 요청이 들어오면 받을 수 있도록 소켓을 대기 상태로 만듭니다. 
* s :  대기 상태로 만들 소켓의 fd
* backlog :  서버에서 해당 소켓으로 클라이언트가 순차적으로 15번의 요청이 넣는다고 가정해보자. 해당서버의 스레드는 요청이들어온 순서대로 요청을 처리해야하고,
* 요청이 들어왔을때 바로바로 처리하면 좋겠지만, 앞의 작업이 덜 끝났다면 수신받은 데이터를 어딘가에 저장해야한다. 이를 저장하는 공간이 바로 backlog이다. 
* 나는 10개의 대기열을 만들었다. 
https://velog.io/@techy-yunong/socket-programming-listen-API-backlog

* backlog는 연결이 대기할 수 있는 큐의 갯수이다. 만약 backlog에 연결이 모두 찬 상태에서 새로운 연결을 시도한다면, 클라이언트는 ECONNREFUSED 에러를 받게될 것이다. 만약 재전송을 지원하는 프로토콜을 사용한다면 에러를 무시하고 성공할 때까지 재시도를 하게 된다.


기본형태
```
#include <sys/socket.h>
int listen(int s, int backlog);
```

```
if (listen(serv_sock, 10) == -1) //몇 개의 대기열을 사용할지도?
error_handling("listen() error");
```

# 소켓통신 2부 (데이터 수신받기 : socket(), bind(), listen())
* 자 이제 입력대기인 상태까지 왔다. 
* 지금 상태는 하나의 프로세스에 소켓통신을 받으면 데이터를 받을 수 있도록 대기 해둔 상태다. 
* 그런데 만약 하나의 프로세스에서 소켓입력 대기가 하나가 아니라 여러개라면 어떻게 될까? 
* 앞의 요청을 끝내기전에 다른 요청을 해결해해주기전에 뒤에 들어온 요청들은 계속 기다리는 blocking상태가 되어있을거다. 
* 이 상황이라면, 내가 네이버를 쓰고 있으면 뒤에 누군가는 어느정도 대기해야하는 문제가 발생한다. 
* 이러한 하나의 프로세스로 여러 소켓에서 요청이 들어왔을때 문제를 해결해주는 방법이 바로 '멀티플렉싱'이라는 기술이다. 

4. accept
* 자 이제 listen까지하면서 연결대기열까지 만든 상태이다.
* 이제 클라이언트에서 요청이 들어오면 accept를 통해 수락하고 받아주면된다. 하지만!! 
* accept는 클라이언트의 요청이 모두 들어올때까지 대기하다고 요청이 들어온 순간 연결을 수락하고 입력을 받는 역활을 한다.
* 요청이 안들어온 클라이언트에서 accept를 해버리면 계속해서 기다려야하기때문에 accept를 하기전에 select함수를 통해 요청이 들어왔는지 확인하고 해당 요청들만 수락해준다.
* webserv에서는 이를 해결하기위해 멀티플렉싱을 사용했습니다.

# 멀티플렉싱
* listen을 통해 요청대기열 까지 만들었다. 
* 이제 accept를 하면 되지만, 클라이언트에서 요청들어오지 않은 소켓에서 accept를 하면 요청이 들어올때까지 무한정 기다려야한다. 
* 이러한 문제점을 해결하기위해 select를 사용해 accept하기전 요청이 들어온 소켓을 accept해주자.



1. FD_SET
* 요청은 fd를 통해 확인하는데, 이를 좀더 쉽게 관리하기위해 FD_SET이라는 메크로에 관리할 fd를 담아 관리합니다.
* 
<img width="480" alt="스크린샷 2022-03-18 오후 7 31 12" src="https://user-images.githubusercontent.com/52343427/158987125-a2f773cd-cf1a-4f0e-8d9d-581886cdb3a7.png">


https://www.joinc.co.kr/w/Site/system_programing/File/select
```
	FD_SET(serv_sock, &(sets.read_fds));
	//FD_SET(serv_sock, &(sets.write_fds));
	sets.fd_max = serv_sock;
	while (1)
	{
		sets.cpy_read_fds = sets.read_fds;
		sets.cpy_write_fds = sets.write_fds;
		timeout.tv_sec = 1;
		timeout.tv_usec = 0; //1초로 타임 제한
		if ((fd_num = select(sets.fd_max + 1, &(sets.cpy_read_fds), &(sets.cpy_write_fds), 0, &timeout)) == -1)
			error_handling("select() error");
		else if (!fd_num)
			continue ;
		for (int i = 0; i < sets.fd_max + 1; i++)
		{
			if (FD_ISSET(i, &(sets.cpy_read_fds)))
				handle_input(serv_sock, sets, i, rq);
			if (FD_ISSET(i, &(sets.cpy_write_fds)))
				handle_output(sets, i, rq);
		}
		while (!rq.empty())
			exec_method(rq, sets);

	}
```