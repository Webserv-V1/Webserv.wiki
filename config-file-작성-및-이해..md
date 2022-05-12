이제 HTTP도 이해했고, 클라이언트와 서버간 통신도 연결해주었다. 이제 서버가 HTTP요청을 파싱하고 응답해주면 된다. 

하지만! 생각해보라! 서버가 몇번 포트로 클라이언트의 응답을 받을것이며, URL로 폴더 경로가 들어왔을때, 응답해줄 페이지가 없을때 대신응답할 에러페이지나, autoindex 같은 URL 경로별 설정을 해줄수 있어야 실용적인 서버라 할수있다. 

필자는 nginx를 이해하고 해당 프로젝트에 맞게 conf 파일을 설정할 수 있도록 개발하였다. 

**이 글은 웹서브 개발시 어떤식을 파싱하고 설정하도록 구현하면 되는지 궁금한 사람들이 보길 바란다.**
**nginx 서버 설정법이 궁금하다면 http://nginx.org/en/docs/beginners_guide.html 여기서 찾아보자!**


 웹서버와 HTTP를 이해하고 싶은 사람이라면 안봐도 된다. 

* 페이지 요약 : 서버 초기 설정을 위한 config file 이해하고  nginx와 webserv의 config파일을 기능을 명세합니다.
* [참고사이트 : nginx 정식홈페이지 예제](https://www.nginx.com/resources/wiki/start/topics/examples/full/#nginx-conf)
* [참고사이트 : nginx configuration 기초 개념!](https://gonna-be.tistory.com/20)

# Nginx 의 Configuration File 구조 및 Webserv의 구조 🚛
* 실제 nginx 의 모든 기능을 구현하는건 매우 많은 일을 요구합니다. 
* 저희는 명세서 중 필요한 기능을 구현하기위해, nginx.conf의 event와 http 블록 또는 worker_connections, include 기능 중 include와 http의 server에 대해 파싱과, 기능을 제공합니다. 
* NGINX의 config 파일은 nginx.conf 파일이며 다음 /opt/homebrew/etc/nginx 또는 /etc/nginx, or /usr/local/etc/nginx 경로 에서 볼 수 있습니다.
>(os마다 다르기 때문에, 혹시 해당 경로에 없다면 find . -name 'nginx.conf'를 이용해서 찾아보세요!)


# nginx 기능 중 webserv가 사용할 수 있는 기능은 아래와 같습니다. 🐹
1. 각 서버의 포트나 호스트를 선택. ✅
2. server_names 기능은 구현하지 않았습니다. ✅
3. config file에서 첫 번째 서버로 오는 서버가 이 host:port의 디폴트 경로가 될 것입니다. (다른 어떤 서버에 속하지 않을 경우 이 서버가 응답) ✅
4. 디폴트 에러 페이지를 설정하세요. ✅
5. 클라이언트의 본문(body) 사이즈를 설정하세요.(client max body size) ✅
6. 다음과 같은 규칙을 따라 하나 혹은 여러 개의 경로(route)를 설정하세요. (경로는 regexp를 사용하지 않음) ✅
     * hoylee 추가 설명 : route는 location /example 할 경우 http::127.0.0.1::80/example URL에 형식을 정의해둔 location이다. ✅
     * 경로에서 허용되는 HTTP 메소드의 리스트를 정의 ✅
     * HTTP redirection을 정의 ✅
     * 파일을 찾아야 하는 디렉터리 혹은 파일을 정의 ✅
        >예를 들어, url "/kapouet"가 "/tmp/www"로 root되어 있다면 url "/kapouet/pouic/toto/pouet"는 "/tmp/www/pouic/toto/pouet"을 의미합니다.

     * 디렉터리 리스팅을 on/off 할 수 있어야 합니다.✅
     * 요청이 디렉터리일 때 응답해줄 디폴트 파일이 있어야 합니다.✅
     * ** CGI 는 아직 안봄 : 특정 파일 확장자에 대해 CGI를 실행 (ex - .php)**
     * 경로(route)있는 파일이라면, 업로드된 파일을 수락할 수 있어야 하고. 해당 파일이 어디에 저장되야 하는지 구성해야 합니다.👹
7. 기본 베이직 파일부터 여러 특징들을 설명하는 여러 개의 configuration file을 함께 제출해서 평가 때 보여줘야 합니다.👹
8. Webserv의 기본 설정 파일 : webserv.conf 이며 argument경로 또는 Webserv(default) 중 하나에 있습니다. 👹



# webserv에 구현된 기능 세부명세 🙊
### 전체블록명세
1. 행 구분
     * 개행으로 다음행을 구분햇습니다. 
     * 세미클론은 없습니다.

### server 블록 내부

1. location
     * 경로가 올수 있습니다. 
     * 해당 경로는 root + 경로 또는 root가 없다면 경로만 사용 됩니다.
     * 127.0.0.1:8080/경로로 사용됩니다. 
     * index test.html 을 설정했다면, root/경로/test.html을 불러옵니다. 
     * location뒤에 인자가 두개이상이거나, 아무것도 없으면 에러가 발생합니다.

2. listen
     * ip주소 / 콤보포트 가 뒤에올 수 있습니다.
     * 만약 뒤에 아무 값이 없으면 ip의 기본값은 0.0.0.0입니다. 콤보포트는 80입니다.
     * 포트는 0 ~ 65535의 값들을 받지만, 
     * ip는 0 ~ 255 값들을 받을 수 있습니다. 
     * liten , liten 127.0.0.1, liten 80, liten 80 127.0.0.1 4가지 형식으로 올 수 있습니다.
     * 잘못 된 값들은 모두 에러를 뱉습니다. 

     >webserv에서는 포트는 0 ~ 49152 사용을 지향합니다. 49152 ~ 65535번는 실행은 하지만, 해당 포트는 동적 포트로 만약 넣고 사용하게 소켓통신에서 장애가 발생합니다.

     >nginx에서 제공하는 liten 127.0.0.1:80 은 사용할 수 없습니다.

3. error_page
     * 에러코드와 에러시 반환할 html이 올수 있습니다. 
     * root/경로/error_page_html 이 반환됩니다.
     * error_page는 여러개 설정할 수 있지만, 우선순위는  location 내부가 가장 높고, server블록에서는 위에있는 error_page부터 우선순위를 가집니다.
     * error_page 에는 숫자 300~599만 올수 있습니다.
 
4. location 블록 내부
     * server 블록내에서 location블록을 설정할수 있습니다. 
     * location 블록에서 설정할 수 있는 기능은 아래와 같습니다.
     * 만약 똑같은 설정이 두번 온다면, 마지막 설정을 적용합니다. (ex : error_page 404 /test.html 이 온뒤 같은 location블록에서 error_page 404 /test2.html이 온다면 test2.html 이 호출됩니다.

     4-1. error_page
          * server 의 error_page보다 우선순위를 가집니다. 
          * location의 error_page가 실행되면 server의 에러 페이지는 실행되지 않습니다. 

     4-2. allow_methods
          * 허용가능한 methods를 정합니다. 
          * 허용된 메소드가 아니면 403을 띄웁니다. 
          * GET,POST,DELETE 만 사용가능합니다. 
     4-3. client_max_body_size
          * 클라이언트로 보낼 body사이즈를 정할수 있습니다. 
          * 최소 1Mbyte 부터입니다. 정수를 입력하면  Mbyte단위입니다. 
          * client_max_body_size 1M로 사용할수 잇고, client_max_body_size 1로도 사용가능합니다. 

     4-4. root
          * root가 없으면 ./html_file으로 지정됩니다. 
          * server블록에서는 root를 지정할수 없고 location블록에서 사용가능합니다. 

     4-5. index
          * location url에서 열고자하는 파일의 이름입니다. 
          * 여러개 올수 있습니다. 

     4-6. auto_index
          * auto_index on 또는 auto_index off 를 사용할수 있으며, 요청한 index파일이 없으면 해당 폴더 리스트를 띄운다. 

7. cgi_extension
8. auth_key
9. client_body_buffer_size
10. upload_path
11. return



# webserv에 구현된 config file 기능(full example)
```
  5 server
  6 {
  7     server_name default_server
  8     listen 8180 127.0.0.1           # 7번라인 8번라인 반드시 연달아와야합니다, ip주소 없으면 1.2.3.4가 기본
  9
 10     #error_page 404 errors/404.html;  이것도 가능.
 11
 12     location /                      # / 로케이션은 반드시 존재해야합니다. (디폴트서버)
 13     {
 14         error_page 404 ./tests/www/error404.html
 15         error_pgee 405 ./tests/www/error405.html #이거 아마 오타인듯.
 16         allow_methods GET POST
 17         request_max_body_size   2048
 18         root ./tests/www/
 19         index index.html index2.html
 20         auto_index on
 21         cgi_extension .bla
 22         auth_key hyeonskizzangzzangman:1234
 23         #client_body_buffer_size 1000이렇게 올수도 있음.
 24         #upload_path /tmp/
 25         #return 301 https://www.naver.com 이건 리다이렉션할떄 올수 있음.
 26
 27
 28
 29         #cgi_path_info : 구현안됨. 말봉님 코드에는 있는데, nginx 공홈에는 없음.
 30     }














server
{
	server_name default_server
	listen 8180 127.0.0.1			# 7번라인 8번라인 반드시 연달아와야합니다.

	location /						# / 로케이션은 반드시 존재해야합니다. (디폴트서버)
	{
		error_page 404 ./tests/www/error404.html
		error_pgee 405 ./tests/www/error405.html
		allow_methods GET POST
		request_max_body_size	2048
		root ./tests/www/
		index index.html index2.html
		auto_index on
		cgi_extension .bla
		auth_key hyeonskizzangzzangman:1234
	}

	location /2/
	{
		root ./tests/www/
		index second.html
		auto_index on
		auth_key juyangzzangzzangman:1234
	}

	location /virtual/
	{
		root ./tests/www/
		cgi_extension .bla
		auth_key kileezzangzzangman:1234
	}

	location /post/
	{
		allow_methods GET POST PUT DELETE
		root ./tests/www/tmp/
		client_body_buffer_size 1000
		auth_key jayunzzangzzangman:1234
	}

	location /post/tmp/
	{
		allow_methods POST PUT
		root ./test/www/tmp/
		upload_path /tmp/
		auth_key hyeonski_zzang:1234
	}

	location /index/
	{
		root ./tests/www/
		auth_key awesome_hyeonski
		return 301 https://www.naver.com
	}
}

```

### 파싱세부 사항 정리 🐣
```
1. 기본예제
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




# nginx 예제
* 아래 내용은 webserv와 상관없습니다. nginx의 기능을 보기위해 정리해두었습니다.
* 아래 예제는 nginx 공홈 full example 입니다.

### simple directive 예제
***

```
user       www www;        ## Default: nobody
<u>worker_processes  5;    ## Default: 1, 작업자 프로세스가 동시에 사용할 수 있는 파일 수 
error_log  logs/error.log; ## 로그 설정.
pid        logs/nginx.pid; ## 로그 설정. NGINX pid가 적혀있는 파일입니다.
worker_rlimit_nofile 8192; ## 작업자 프로세스가 동시에 사용할 수 있는 파일 수를 정의합니다.
```
### block directive 예제
***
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



# nginx 또는 webserv의 Config File 사용법.
* conf파일은 directives에 의해 제어됩니다.
* directives는 simple directive, block directive로 두가지로 나뉘어집니다.
* {}블록안에 들어간 명령들은 directives 입니다.




https://sarc.io/index.php/nginx/61-nginx-nginx-conf

http://www.tta.or.kr/tta/ttaSearchView.do?key=77&searchStandardNo=TTAS.IF-RFC2068&searchCate=TTAS