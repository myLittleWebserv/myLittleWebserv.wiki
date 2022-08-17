### Config
- 역할 : .conf 파일의 파싱 및 파싱 결과를 담고 있는 클래스


### Router
- 역할 : Config를 기반으로 VirtualServer를 생성 && Event 관리 && 요청을 각 VirtualServer로 라우팅 (서버소켓 보유)
- #### VirtualServer
  - 역할 : 라우팅 된 요청에 대해서 client 소켓 생성 && Read & Write Event 등록 

### HttpRequest
- 역할 : Http request 수신 관리(청크가 모두 들어왔는지 확인) 및 파싱된 정보 소유 && cgi 요청 수신 시 cgi 실행.
- #### HttpParser
  - 역할 : http 요청 파싱

### CgiResponse
- 역할 : Cgi 실행 결과를 받아 HTTP response의 생성이 용이하게 데이터 보관.

### HttpResponse
- 역할 : HTTP response 생성 -> HttpRequest 혹은 CgiResponse를 받아서 생성됨.


### Log
- 역할 : 프로그램 전반의 로그 파일 생성 및 관리하는 Singleton.