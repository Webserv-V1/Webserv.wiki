# config file 작성 및 이해.
* 페이지 요약 : 서버 초기 설정을 위한 config file 이해하고  nginx와 webserv의 config파일을 기능을 명세합니다.
* [참고사이트 : nginx 정식홈페이지 예제](https://www.nginx.com/resources/wiki/start/topics/examples/full/#nginx-conf)
* [참고사이트 : nginx configuration 기초 개념!](https://gonna-be.tistory.com/20)

# Nginx 의 Configuration File 구조 및 Webserv의 구조
* NGINX의 기본 설정 파일 : nginx.conf 이며 다음 /usr/local/nginx/conf, /etc/nginx, or /usr/local/etc/nginx 경로 중 하나에 있습니다.
* Webserv의 기본 설정 파일 : webserv.conf 이며 argument경로 또는 Webserv(default) 중 하나에 있습니다. 

# nginx 또는 webserv의 Config File 사용법.
* conf파일은 directives에 의해 제어됩니다.
* directives는 simple directive, block directive로 두가지로 나뉘어집니다.
* {}블록안에 들어간 명령들은 directives 입니다.
>webserv의 기능은 nginx의 일부 기능이 구현되었습니다. #web이라고 주석이 된 부분은 webwerv에서도 사용가능합니다.

### simple directive 예제
* webserv에서는 simple diretive를 구현하지 않았습니다.
```
user       www www;        ## Default: nobody
worker_processes  5;       ## Default: 1, 작업자 프로세스가 동시에 사용할 수 있는 파일 수 
error_log  logs/error.log; ## 로그 설정.
pid        logs/nginx.pid; ## 로그 설정. NGINX pid가 적혀있는 파일입니다.
worker_rlimit_nofile 8192; ## 작업자 프로세스가 동시에 사용할 수 있는 파일 수를 정의합니다.
```
### block directive 예제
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




https://sarc.io/index.php/nginx/61-nginx-nginx-conf

http://www.tta.or.kr/tta/ttaSearchView.do?key=77&searchStandardNo=TTAS.IF-RFC2068&searchCate=TTAS