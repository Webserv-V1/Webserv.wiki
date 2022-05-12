[http 1.1 요약본](https://hochan049.gitbook.io/cs-interview/web/rfc-7321-http-1.1/4.-request-methods)
[http 1.1 번역](https://roka88.dev/105?category=830369)

# 전체명세 중 http 관련부분
1. 서버는 선택한 웹 브라우저와 호환되어야 합니다.
2. nginx는 HTTP 1.1을 준수하며 헤더 및 응답 동작을 비교하는 데 사용할 수 있습니다.
3. none이 제공되면, 당신의 서버에는 기본 오류 페이지가 있어야합니다.
4. 완전히 정적인 웹사이트를 제공할 수 있어야 합니다. 
5. 클라이언트가 파일을 업로드 할 수 있어야한다
6. HTTP 응답 status codes 는 정확해야 합니다.
7. 최소한 GET, POST 및 DELETE 메소드 필요합니다.

# 크롬에서 요청했을때 예제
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
# GET메서드

* GET의 경우 body가 없다. 
* GET 메서드는 특정 리소스의 표시를 요청합니다. GET을 사용하는 요청은 오직 데이터를 받기만 합니다.
* BODY가 빈상태로 보내진다.
* GET에서 만약 데이터를 보내야한다면, 클라이언트의 데이터를 URL뒤에 붙여서 보낸다. 

```
get 으로 아이디와 페스워드를 보내는 예제
www.example.com?id=mommoo&pass=1234 (예시로 쓴 URL입니다. 존재하지 않습니다.)
```


# POST 메서드 
* GET방식은 URL에 데이터를 붙여서 보내는 반면, POST방식은 URL에 붙여서 보내지 않고 BODY에다가 데이터를 넣어서 보낸다.  
* POST 방식은 GET 방식과 달리, 데이터 전송을 기반으로 한 요청 메서드이다.
* 따라서, 헤더필드중 BODY의 데이터를 설명하는 Content-Type이라는 헤더 필드가 들어가고 어떤 데이터 타입인지 명시한다.