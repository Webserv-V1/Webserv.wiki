자 이제 post요청을 알아볼까!!!? 

이걸 잘 알아두면, form을 실행하기 위해서는 post요청이 가능해야한다. post 요청을 좀더 파해쳐보자!

<img width="1155" alt="스크린샷 2022-04-18 오후 3 31 17" src="https://user-images.githubusercontent.com/52343427/163765850-fe834f3d-140b-4881-b656-97b1a0ec30d1.png">
html로 간단한 post 요청을 만들어 보았다. 

길지만 내용은 간단하다. 
form 데이터로 감싸고 있는 내용을 method post로 /send로 보낸다. 

```
<!DOCTYPE html>
<html>
<body>
    <link rel="stylesheet" href="css/post.css">
    <script type="text/javascript">
        //auto expand textarea
        function adjust_textarea(h) {
            h.style.height = "20px";
            h.style.height = (h.scrollHeight)+"px";
        }
        </script>
    <div>
   <form class="form-style-4" action="/send" method="post">
    <label for="field1">
    <span>Enter Your Name</span><input type="text" name="name" required="true" />
    </label>
    <label for="field2">
    <span>Email Address</span><input type="email" name="email" required="true" />
    </label>
    <label for="field3">
    <span>Short Subject</span><input type="text" name="subject" required="true" />
    </label>
    <label for="field4">
    <span>Message to Us</span><textarea name="message" onkeyup="adjust_textarea(this)" required="true"></textarea>
    </label>
    <label>
    <span> </span><input type="submit" value="Send Letter" />
    </label>
    </form>
    </div>
</body>
</html>
```
자 요청을 보내고 나면 클라이언트가 아래처럼!! 짜잔. 헤더와 바디를 만들어서 보내준다. 
>클라이언트는 chrom을 사용했다! 😆 (이런 이모티콘 쓰면 초보처럼 보이지만! 난 이모티콘 쓰면서 고수까지 갈거야!)

```
POST /send HTTP/1.1
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.9
Accept-Encoding: gzip, deflate, br
Accept-Language: ko-KR,ko;q=0.9,en-US;q=0.8,en;q=0.7,lb;q=0.6
Cache-Control: max-age=0
Connection: keep-alive
Content-Length: 56
Content-Type: application/x-www-form-urlencoded
Host: localhost:8083
Origin: http://localhost:8083
Referer: http://localhost:8083/
Sec-Fetch-Dest: document
Sec-Fetch-Mode: navigate
Sec-Fetch-Site: same-origin
Sec-Fetch-User: ?1
Upgrade-Insecure-Requests: 1
User-Agent: Mozilla/5.0 (Linux; Android 6.0; Nexus 5 Build/MRA58N) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/100.0.4896.60 Mobile Safari/537.36
sec-ch-ua: " Not A;Brand";v="99", "Chromium";v="100", "Google Chrome";v="100"
sec-ch-ua-mobile: ?1
sec-ch-ua-platform: "Android"

name: sdf
email: sdf@sadfae.com
subject: sdf
message: asdf
```

상당히 길지만 post 요청을 실질적으로 어떤식으로 처리할지 판단하기 위해 눈여겨 볼 부분은 두가지다.
Content-Type: application/x-www-form-urlencoded 로 되어있는데, application/x-www-form-urlencoded는 form에서 default로 사용하기에 form타입으로 들어왔다. 해당 요청을 form데이터 요청을 처리하기만된다. 

만약, 파일을 업로드를 위해 post 메소드로 multipart/* 이런식으로 들어온면, body의 데이터는 파일을 업로드하는데 사용된다. 
다양한 타입들이 있지만, 오늘 포스팅은 post에대해 공부이므로 type은 다음번에 더 포스팅하도록 하겠다!

자 그럼 form데이터로 들어온 post요청은 어떤식으로 처리하는가!
