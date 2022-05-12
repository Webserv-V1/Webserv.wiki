우리는 HTTP 요청을 보고, 클라이언트와 요청한 방법으로 통신하며 클라이언트가 원하는 파일을 응답해주어야한다.!!!!!!!!!!!
아래는 http 파일이다. 아래 예제를 보면서 http 요청을 파악해보자. (client는 크롬에서 진행했다.)

### 1. HOST
* Host 헤더의 필드는 모든 HTTP/1.1 요청 메시지 내에 포함되어 전송되어야 합니다. 
* Host: <host>:<port> 으로 들어오며, HOST: localhost 또는 localhost:100이런식으로 들어온다. 뒤에 포트 번호가 없으면 80이다. 

### 2. Connection
* Connection 일반 헤더는 현재의 전송이 완료된 후 네트워크 접속을 유지할지 말지를 제어합니다. 영속적인 연결을 가지는 것은 HTTP/1.1 요청의 경우 기본입니다. 
* 1.1에서 Connection 옵션이 없으면 keep-alive 로 유지됩니다. 
* Keep-Alive : 연결은 지속되고 끊기지 않으며, 동일한 서버에 대한 후속 요청을 수행할 수 있습니다.

### 3. User-Agent 
* 사용자의 운영 체제 및 버전, 장치 모델, 브라우저의 브랜드 및 정식 버전에 대한 정보 등 모바일 브라우저를 추론하기에 충분한 단서들 뿐만 아니라 기록 목적으로 유지되는 다른 다양한 브라우저 참조 정보도 포함됩니다.
* 가능한 값이 워낙 다양한 데다가 이러한 매개변수가 조합되면 User-Agent 문자열에 개별 사용자를 고유하게 식별할 수 있는 충분한 정보가 포함될 수 있음
* 그러나 은밀한 추적 방법으로부터 사용자의 개인정보를 보호하는 것도 중요하며 기본적으로 UA 정보를 보내는 것은 이러한 목표에 어긋납니다.
* 구조화되어 있지 않으므로 이를 구문 분석하면 불필요한 복잡성이 생겨나 사용자에게 피해를 주는 버그 및 사이트 호환성 문제의 원인
* 또한 웹 브라우저가 요청을 보낼 때 서버가 분석을 사용하고 응답을 사용자 지정할 수 있도록 여기에 브라우저와 해당 환경에 대한 정보가 포함됩니다. 
* 이를 해결하기 위해 새로운 User-Agent Client Hints 도입
* User-Agent Client Hints는 Client Hints API의 새로운 확장으로, 개발자가 개인정보를 보호하고 인체 공학적인 방식으로 사용자 브라우저에 대한 정보에 액세스할 수 있도록 합니다
* 기본적으로 모든 User-Agent 정보를 노출하는 대신 User-Agent Client Hints는 원하는 정보를 명시적으로 요청 가능한 방식으로 관리됩니다.

### 4. sec-ch-ua
* User-Agent Client Hints 중 하나
* 사용자 에이전트 정책에 의해 명시적으로 차단되지 않는 한 모든 요청에서 전송됩니다.
* Sec-CH-UA헤더는 쉼표로 구분된 목록에서 브라우저와 연결된 각 브랜드의 브랜드 및 중요 버전을 제공합니다 .
* 헤더에는 위치와 이름에 관계없이 "가짜" 브랜드가 포함될 수 있습니다. 이것은 서버가 알 수 없는 사용자 에이전트를 완전히 거부하여 사용자 에이전트가 브랜드 아이덴티티에 대해 거짓말을 하도록 하는 것을 방지하도록 설계된 기능입니다.

### 5. sec-ch-ua-mobile
* User-Agent Client Hints 중 하나
* 사용자 에이전트 정책에 의해 명시적으로 차단되지 않는 한 모든 요청에서 전송됩니다.
* 요청 헤더는 브라우저가 모바일 장치에 있는지 여부를 나타냅니다 .


### 6. sec-ch-ua-platform
* User-Agent Client Hints 중 하나
* 사용자 에이전트 정책에 의해 명시적으로 차단되지 않는 한 모든 요청에서 전송됩니다.
* 사용자 에이전트가 실행 중인 플랫폼 또는 운영 체제를 제공합니다. 

```
// 예제, 클라이언트가 서버로 아래와 같이 요청
GET /downloads HTTP/1.1
Host: example.site

Sec-CH-UA: "Chromium";v="84", "Google Chrome";v="84"
Sec-CH-UA-Mobile: ?0
```

```
// 요청을 받은 클라이언트가 더 필요한 정보가 있으면 추가로 요청
HTTP/1.1 200 OK
Accept-CH: Sec-CH-UA-Full-Version, Sec-CH-UA-Platform
```

```
// 클라이언트가 재요청
GET /downloads/app1 HTTP/1.1
Host: example.site

Sec-CH-UA: "Chromium";v="84", "Google Chrome";v="84"
Sec-CH-UA-Mobile: ?0
Sec-CH-UA-Full-Version: "84.0.4143.2"
Sec-CH-UA-Platform: "Android"
```

### 7. Upgrade-Insecure-Requests
* Upgrade-Insecure-Requests 는 사용자 에이전트에 URL 구성표를 다시 작성하여 HTTP를 HTTPS로 변경하도록 지시합니다. 이 지시문은 다시 작성해야 할 이전 URL이 많은 웹사이트를 위한 것입니다.
* 클라이언트가 서버에게 Secure 버전을 지원해달라고 요청
* 서버는 안전한 버전으로 redirect할수 있음



### 8. Accept
* 클라이언트에서 처리할 수 있는 자료형을 알려줍니다. 
* 클라이언트로 보낼수 있는 파일 보내줌.. 보낼려는 파일이 아래 파일 자료형에 들어가면 보내면 될듯!
text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,im    age/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.9
text/html <-- html, htm
application/xhtml+xml <-- XHTML

### 9. Accept-Encoding
* HTTP 헤더는, 보통 압축 알고리즘인, 클라이언트가 이해 가능한 컨텐츠 인코딩이 무엇인지를 알려줍니다.
* 컨텐츠 협상을 사용하여, 서버는 제안된 내용 중 하나를 선택하고 사용하며 Content-Encoding 응답 헤더를 이용해 선택된 것을 클라이언트에게  알려줍니다.

### 10 .Accept-Language

* 국가별로 다른 페이지를 보여주려고 한다.
* https://ohgyun.com/69



* Chrome 82, 83 (2020.05) - User-Agent Client Hints 부터 생겨났다.
* 크롬에만 있는 헤더이며, User-agent 의 일부이다. 
* 
* 헤더는 쉼표로 구분된 목록에서 브라우저와 연결된 각 브랜드의 브랜드 및 중요 버전을 제공합니다 .
* 

보통 HTTP 요청 에러가 발생했을 때 요청을 보낸 사용자 환경을 알아보기 위해 사용한다.



### 

```
GET / HTTP/1.1
Host: localhost
Connection: keep-alive
sec-ch-ua: " Not A;Brand";v="99", "Chromium";v="99", "Google Chrome";v="99"
sec-ch-ua-mobile: ?0
sec-ch-ua-platform: "macOS"
Upgrade-Insecure-Requests: 1
User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/99.0.4844.51 Safari/537.36
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.9
Sec-Fetch-Site: none
Sec-Fetch-Mode: navigate
Sec-Fetch-User: ?1
Sec-Fetch-Dest: document
Accept-Encoding: gzip, deflate, br
Accept-Language: ko-KR,ko;q=0.9,en-US;q=0.8,en;q=0.7
```

# mime type 

```
types {
    text/html                                        html htm shtml;
    text/css                                         css;
    text/xml                                         xml;
    image/gif                                        gif;
    image/jpeg                                       jpeg jpg;
    application/javascript                           js;
    application/atom+xml                             atom;
    application/rss+xml                              rss;

    text/mathml                                      mml;
    text/plain                                       txt;
    text/vnd.sun.j2me.app-descriptor                 jad;
    text/vnd.wap.wml                                 wml;
    text/x-component                                 htc;

    image/avif                                       avif;
    image/png                                        png;
    image/svg+xml                                    svg svgz;
    image/tiff                                       tif tiff;
    image/vnd.wap.wbmp                               wbmp;
    image/webp                                       webp;
    image/x-icon                                     ico;
    image/x-jng                                      jng;
    image/x-ms-bmp                                   bmp;

    font/woff                                        woff;
    font/woff2                                       woff2;

    application/java-archive                         jar war ear;
    application/json                                 json;
    application/mac-binhex40                         hqx;
    application/msword                               doc;
    application/pdf                                  pdf;
    application/postscript                           ps eps ai;
    application/rtf                                  rtf;
    application/vnd.apple.mpegurl                    m3u8;
    application/vnd.google-earth.kml+xml             kml;
    application/vnd.google-earth.kmz                 kmz;
    application/vnd.ms-excel                         xls;
    application/vnd.ms-fontobject                    eot;
    application/vnd.ms-powerpoint                    ppt;
    application/vnd.oasis.opendocument.graphics      odg;
    application/vnd.oasis.opendocument.presentation  odp;
    application/vnd.oasis.opendocument.spreadsheet   ods;
    application/vnd.oasis.opendocument.text          odt;
    application/vnd.openxmlformats-officedocument.presentationml.presentation
                                                     pptx;
    application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
                                                     xlsx;
    application/vnd.openxmlformats-officedocument.wordprocessingml.document
                                                     docx;
    application/vnd.wap.wmlc                         wmlc;
    application/wasm                                 wasm;
    application/x-7z-compressed                      7z;
    application/x-cocoa                              cco;
    application/x-java-archive-diff                  jardiff;
    application/x-java-jnlp-file                     jnlp;
    application/x-makeself                           run;
    application/x-perl                               pl pm;
    application/x-pilot                              prc pdb;
    application/x-rar-compressed                     rar;
    application/x-redhat-package-manager             rpm;
    application/x-sea                                sea;
    application/x-shockwave-flash                    swf;
    application/x-stuffit                            sit;
    application/x-tcl                                tcl tk;
    application/x-x509-ca-cert                       der pem crt;
    application/x-xpinstall                          xpi;
    application/xhtml+xml                            xhtml;
    application/xspf+xml                             xspf;
    application/zip                                  zip;

    application/octet-stream                         bin exe dll;
    application/octet-stream                         deb;
    application/octet-stream                         dmg;
    application/octet-stream                         iso img;
    application/octet-stream                         msi msp msm;

    audio/midi                                       mid midi kar;
    audio/mpeg                                       mp3;
    audio/ogg                                        ogg;
    audio/x-m4a                                      m4a;
    audio/x-realaudio                                ra;

    video/3gpp                                       3gpp 3gp;
    video/mp2t                                       ts;
    video/mp4                                        mp4;
    video/mpeg                                       mpeg mpg;
    video/quicktime                                  mov;
    video/webm                                       webm;
    video/x-flv                                      flv;
    video/x-m4v                                      m4v;
    video/x-mng                                      mng;
    video/x-ms-asf                                   asx asf;
    video/x-ms-wmv                                   wmv;
    video/x-msvideo                                  avi;
}
```
