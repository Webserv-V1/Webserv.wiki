# config file 작성 및 이해.
* 페이지 요약 : 서버 초기 설정을 위한 config file 이해하고  nginx와 webserv의 config파일을 기능을 명세합니다.
* [참고사이트 : nginx 정식홈페이지 예제](https://www.nginx.com/resources/wiki/start/topics/examples/full/#nginx-conf)
* [참고사이트 : nginx configuration 기초 개념!](https://gonna-be.tistory.com/20)

# Nginx 의 Configuration File 구조 및 Webserv의 구조
* NGINX의 기본 설정 파일 : nginx.conf 이며 다음 /usr/local/nginx/conf, /etc/nginx, or /usr/local/etc/nginx 경로 중 하나에 있습니다.
* Webserv의 기본 설정 파일 : webserv.conf 이며 argument경로 또는 Webserv(default) 중 하나에 있습니다. 

# nginx 기능 중 webserv가 사용할 수 있는 기능은 아래와 같습니다. 
1. 각 서버의 포트나 호스트를 선택.
2. server_names를 설정하기.
3. config file에서 첫 번째 서버로 오는 서버가 이 host:port의 디폴트 경로가 될 것입니다. (다른 어떤 서버에 속하지 않을 경우 이 서버가 응답)
4. 디폴트 에러 페이지를 설정하세요.
5. 클라이언트의 본문(body) 사이즈를 설정하세요.
6. 다음과 같은 규칙을 따라 하나 혹은 여러 개의 경로(route)를 설정하세요. (경로는 regexp를 사용하지 않음)
     * hoylee 추가 설명 : route는 location /example 할 경우 http::127.0.0.1::80/example URL에 형식을 정의해둔 location이다.
     * 경로에서 허용되는 HTTP 메소드의 리스트를 정의
     * HTTP redirection을 정의
     * 파일을 찾아야 하는 디렉터리 혹은 파일을 정의
        >예를 들어, url "/kapouet"가 "/tmp/www"로 root되어 있다면 url "/kapouet/pouic/toto/pouet"는 "/tmp/www/pouic/toto/pouet"을 의미합니다.

     * 디렉터리 리스팅을 on/off 할 수 있어야 합니다.
     * 요청이 디렉터리일 때 응답해줄 디폴트 파일이 있어야 합니다.
     * **특정 파일 확장자에 대해 CGI를 실행 (ex - .php)**
     ** CGI 는 아직 안봄. **
     * 경로(route)있는 파일이라면, 업로드된 파일을 수락할 수 있어야 하고. 해당 파일이 어디에 저장되야 하는지 구성해야 합니다.
7. 기본 베이직 파일부터 여러 특징들을 설명하는 여러 개의 configuration file을 함께 제출해서 평가 때 보여줘야 합니다.





# webserv에 구현된 config file 기능(example)
# nginx의 config file중, webserv에 구현된 config file 기능.

>webserv의 기능은 nginx의 일부 기능이 구현되었습니다. 구현된 기능은 굵은 글씨와 함게 마지막에 ##web을 포함합니다. 

### simple directive 예제
***
* webserv에서는 simple diretive를 구현하지 않았습니다.
* 아래는 nginx에서 만 구현된 기능. 공부할겸 살펴보기. 

```
user       www www;        ## Default: nobody
<u>worker_processes  5;    ## Default: 1, 작업자 프로세스가 동시에 사용할 수 있는 파일 수 
error_log  logs/error.log; ## 로그 설정.
pid        logs/nginx.pid; ## 로그 설정. NGINX pid가 적혀있는 파일입니다.
worker_rlimit_nofile 8192; ## 작업자 프로세스가 동시에 사용할 수 있는 파일 수를 정의합니다.
```
### block directive 예제
***
* 아래 내용은 nginx의 예제 입니다.
* webserv에서는 block diretive가 일부구현되어있습니다.
* 구현된 기능은 진한 글씨로 표시되며, 마지막에 ##web이라고 주석해놓았습니다.
```
events {
  worker_connections  4096;  ## Default: 1024
}

http {
  include    conf/mime.types;
  include    /etc/nginx/proxy.conf;
  include    /etc/nginx/fastcgi.conf;
  index    index.html index.htm index.php;

  default_type application/octet-stream;
  log_format   main '$remote_addr - $remote_user [$time_local]  $status '
    '"$request" $body_bytes_sent "$http_referer" '
    '"$http_user_agent" "$http_x_forwarded_for"';
  access_log   logs/access.log  main;
  sendfile     on;
  tcp_nopush   on;
  server_names_hash_bucket_size 128; # this seems to be required for some vhosts

    server { # php/fastcgi
    listen       80;
    server_name  domain1.com www.domain1.com;
    access_log   logs/domain1.access.log  main;
    root         html;

    location ~ \.php$ {
      fastcgi_pass   127.0.0.1:1025;
    }
  }

  server { # simple reverse-proxy
    listen       80;
    server_name  domain2.com www.domain2.com;
    access_log   logs/domain2.access.log  main;

    # serve static files
    location ~ ^/(images|javascript|js|css|flash|media|static)/  {
      root    /var/www/virtual/big.server.com/htdocs;
      expires 30d;
    }

    # pass requests for dynamic content to rails/turbogears/zope, et al
    location / {
      proxy_pass      http://127.0.0.1:8080;
    }
  }

  upstream big_server_com {
    server 127.0.0.3:8000 weight=5;
    server 127.0.0.3:8001 weight=5;
    server 192.168.0.1:8000;
    server 192.168.0.1:8001;
  }

  server { # simple load balancing
    listen          80;
    server_name     big.server.com;
    access_log      logs/big.server.access.log main;

    location / {
      proxy_pass      http://big_server_com;
    }
  }
}
```

```
1. 기본 규격

server {

key values ;

location PATH {

key values ;

}

}

servers {
host
port
server_name
error_page


locations / {
methods
root
auto_index
index
cgi_extension
cgi_path_info
return
*upload_enable
#del#upload_dir

*client_body_size
}
}

 

2. 괄호 쌍이 맞지 않으면 invalid
-> location의 괄호인 경우는 undefined

 

3. "server"가 무조건 와야 함
-> ser@ver{...}, server@{...} 는 모두 invalid
-> server {...}\n 123 server{...}같은 경우도 invalid

4. "location" 이어야 함
-> locati@on, location@ 같은 경우 유효하지 않음 -> 정확히는 undefined 임

5. location 이후에 path가 없으면 invalid
-> 있는데 공백이 포함되면 에러

6. key value; 이어야 함
-> data; 같은 경우 (띄어쓰기가 없는 경우) 에러임
-> 세미콜론 없으면 undefined

7. 기본 규격하에 공백은 어디에 넣어도 상관없음
-> server{key value; location PATH {key value;}} 가능
-> server { key value ;location PATH { key value; } }

 

8. 주석(#)뒤 줄은 무조건 무시


9. 키가 중복되면 undefined

-> 나중에 작성 된(뒤에 있는) key value가 유효함

 

10. Location에 유효하지 않은 key가 있는 경우 invalid

 

11. Server에 유효하지 않은 key가 있는 경우 invalid

 

12. Server가 없는 경우 (개수 0) invalid

 

13. Server들의 포트가 중복된 경우 invalid

 

14. Server들의 호스트가 중복된 경우 invalid

 

15. Server들의 서버네임이 중복된 경우 invalid

 

16. 한 서버의 Location의 경로가 중복된 경우 invalid

 

17. 한 서버의 Location이 없는 경우 (개수 0) invalid

 

18. 나머지 value가 이상하다면 *undefined*

 

19. 나머지 value가 이상하다면 *undefined*
20. 나머지 value가 이상하다면 *undefined*
```


# nginx 또는 webserv의 Config File 사용법.
* conf파일은 directives에 의해 제어됩니다.
* directives는 simple directive, block directive로 두가지로 나뉘어집니다.
* {}블록안에 들어간 명령들은 directives 입니다.




https://sarc.io/index.php/nginx/61-nginx-nginx-conf

http://www.tta.or.kr/tta/ttaSearchView.do?key=77&searchStandardNo=TTAS.IF-RFC2068&searchCate=TTAS