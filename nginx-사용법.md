### nginx와 비교하며 만들기 위해 nginx 조작법을 익힙니다.

nginx 를 실행해봅시다. 

터미널에 아래와 같이 입력하면 nginx 가 실행됩니다.
그후 크롬이나, 브라우저에서 http://127.0.0.1:8080/로 접속해보면 nginx 가 들어가집니다. 

```
nginx
```

nginx를 다루기 위해 -s가 존재합니다. 

1. stop — 빠른 종료
2. quit — 정상 종료
3. reload — 구성 파일 다시 로드
4. reopen — 로그 파일 다시 열기

nginx confile을 수정한뒤 적용하려면, ningx를 껏다가 다시켜야합니다. nginx -s reload를 해주거나, 실행중인 nginx를 종료시키고 다시 켜서 적용시키세요.

* nginx는 구성 파일에 지정된 지시문에 의해 제어되는 모듈로 구성됩니다. 
* 디렉티브는 단순 디렉티브와 블록 디렉티브로 나뉩니다. 
* 단순 지시문은 공백으로 구분된 이름과 매개변수로 구성되며 세미콜론( ;)으로 끝납니다. 
* 블록 지시문(예: events , http , server 및 location )은 단순 지시문과 구조가 동일하지만 세미콜론 대신 중괄호( {및 })로 묶인 추가 명령 세트로 끝납니다. 
* 블록 지시문이 중괄호 안에 다른 지시문을 포함할 수 있는 경우 이를 컨텍스트라고 합니다


# nginx conf 파일 구조. 

### nginx의 구성 tree
nginx 의 파일을 tree로 출력해보면 nginx 는 여러개의 conf로 이루어집니다. 
제가 뜯어서 살펴본 결과, nginx.conf파일에서 include를 해서 다른 conf 파일을 불러오는 형태로 실행되고 있습니다. 
자 그럼 nginx.conf 파일이 어떤식으로 이루어져있는지 살펴봅시다. 

```
.
├── fastcgi.conf
├── fastcgi.conf.default
├── fastcgi_params
├── fastcgi_params.default
├── koi-utf
├── koi-win
├── mime.types
├── mime.types.default
├── nginx.conf
├── nginx.conf.default
├── scgi_params
├── scgi_params.default
├── servers
├── uwsgi_params
├── uwsgi_params.default
└── win-utf

1 directory, 15 files
```
### nginx.conf예제
```
events {
  worker_connections  4096;  ## Default: 1024
}
http {
 server {
   listen 80;
   listen [::]:80;

   server_name 10.x.x.x;

   location / {
       proxy_pass http://10.y.y.y:80/;
       proxy_set_header Host $host;
   }
 }
 include conf.d;
}
```

* nginx.conf는 event와 http 블록 또는 worker_connections, include 가장 먼저 와야합니다. server블록으로만 실행할 수 없습니다. 

>많은 사람들이 여기서 착각을 합니다. 일반적으로 conf 적용을 conf.d를 이용해서 nginx.conf에 적용하는데, 이는 기본적으로 제공하는 nginx.conf파일에서 http내부에서 conf.d가 include되도록 제공하기 때문입니다. 고로 conf.d는 http에서 불러오게되고, http없이 server만 작성해도 실행이 됩니다. 


1. worker_processes : 몇개의 워커 프로세스를 생성할 것인지 지정하는 지시어. 1이면 모든 요청을 하나의 프로세스로 실행하겠다는 뜻. CPU 멀티코어 시스템에서 1이면 하나의 코어만으로 요청을 처리하는 셈이다. auto로 놓는 경우가 많다.

>이와 같은 설정을 core 모듈 설정이라고 한다. nginx 설정값을 정하는 경우가 대부분 이에 해당한다.

2. events 블록 : 이벤트 블록은 네트워크 동작방법과 관련된 설정이다.
3. worker_connections : 하나의 프로세스가 처리할 수 있는 커넥션의 수=
>고로 최대 접속자수는 worker_processes X worker_connections가 됩니다. 

4. http 블록 : 하위에 server 블록, 그리고 location 블록을 갖는 루트 블록 이다. 여기서 선언된 값은 하위 블록에 상속된다. 서버의 기본값이 된다.
5. include : server 블록에서도 사용할 수 있다. conf.d 에 정의해놓은 파일들을 적용하는데 사용된다.
6. upstream 블록: origin 서버라고도 한다. 여기서는 WAS 를 의미하고, nginx는 downstream에 해당한다고 할 수 있다. 여러 서버를 지정해두고, weight 을 정할 수 있다.

>webserv는 이중 http내부의 server블록에 대해 구현하였습니다!


