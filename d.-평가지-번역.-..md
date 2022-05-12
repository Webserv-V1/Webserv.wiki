#mandatory part
* homebrew로 공성 설치 시작
* HTTP서버에 대해 설명. 
* I/O Multiplexing
* select어떻게 동작하는지 대답.
* 만약 select만 사용햇으면, 어떻게 서버의 응답을 관리하는지. 그리고 클라이언트에 read/write어떻게 하는지. 
* select 는 main loop에서 read와 write를 같은 시간동안 체크하는지. 만약 다르다면 0점.
* 하나의 select 만있어야한다. 클라이언트 서버 각각
* 에러시 클라이언트  소켓또한 잘 지워주는지 확인해라. 
* read/recv/write/send의 리턴 벨류를 체크해라. 
* 만약 read/recv/write/send후에  errno검사를 하면  0점이다. 
* 쓰기 또는 읽길의 모든 파일스크립터는 select없이 들어오는걸 금지한다. 
* 이 프로젝트는 리링크 이슈 없이 사용해야한다. 
* point가 깨끗하지 않건나, flag를 사용하면 그것은 불완전한 일입니다. 

# configuration 
평가하는동안 아래의 룰에 따라 테스트하세요.
* HTTP response의 상태코드를 리스트를 인터넷에서 확인하고 이평가하는동안 어느하나라도 틀리면 이점수를 주지마세요. 
* 설정하라. 서로다른 포트
* 설치하라, 서로다른 호스트네임을.
* 설치하라. error_page를 ( 시도하시오. 404에러가 바뀌는지.)
* 클라이언트 바디를 제한해봐라. 
* 라우터에 서버의 다른 경로를 넣어봐라. 
* 기본 파일이 있는지 확인해봐라.
* 경로의 list를 뛰워 봐라.




# Basic checks 
telnet, curl을 사용해서 준비된 동작이 정상 작동하는지 확인해봐라. 
* GET요청 -> 작동해야한다. 
* POST요청 -> 작동해야한다. 
* DELETE requests -> 동작해야한다. 
* UNKNOWN requests -> 동작하면 안된다. 
* 모든 테스트는 statecode 가 good해야한다. 
* 어떤한 파일을 업로드 하고 back을 가진다. 



check with a browser 
* 팀에서 참조한 브라우저를 사용해라. 네트워크 파트를 열고, 서버랑 연결해본다. 
* 보라 요청해더를 그리고 응답해더를
* 완전히 정적인 웹사이트를 제공하려면 호환되어야 합니다.
* 잘못된 경로를 서버에 시도해봐라. 
* 리스트목록확인. 
* 리다이렉트 uRL
* 시도해봐라. 

# PORT issues 
* 설정팡리에 여러개의 포트를 지정하고, 브라우저에서 기대한대로 동작하는 지 확인하라. 
* 설정에서 같은 포트가 있으면 동작해서는 안된다. 
* launch multiple servers at the same time with different configurations but with common ports. Is it working? If it is working, ask why the server should work if one of the configurations isn't working. keep going (먼말인지 모르겟다.)



# siege & stress test
* siege를 사용해서 stress test해봐라. 
* 해당 페이지에 siege -b가 있는 빈 페이지에 대한 간단한 get의 경우 가용성이 99.5% 이상이어야 합니다.
* 메모리릭 안나야지. (프로세스 메모리 사용량을 모니터링하여 무기한으로 올라가서는 안 됩니다.)
* 매달린 연결이 없는지 확인하십시오.
* 너. 서버를 다시 시작하지 않고 무기한 포위 공격을 사용할 수 있어야 합니다.