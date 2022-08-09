
# < host & network byteorder funcs >
## htons, htonl, ntohs, ntohl

host의 byte order에서 network btye order로 바꿔주는 함수.

- byte order : big endian, little endian
- htons : host to network short(unsigned short int)
- htonl(unsigned long int)
- ntohs, ntohl 은 반대.



# < socket and relevants >
## socket

[man 2 socket](https://man7.org/linux/man-pages/man2/socket.2.html)
[man 7 socket](https://linux.die.net/man/7/socket)

`int socket (int domain, int type, int protocol);`

### int domain
* **AF_INET**      IPv4 Internet protocols <-이거 쓸 듯 ?       [ip(7)](https://man7.org/linux/man-pages/man7/ip.7.html)

다른 예시
* **AF_INET6**     IPv6 Internet protocols                    [ipv6(7)](https://man7.org/linux/man-pages/man7/ipv6.7.html) 
* **AF_UNIX**      Local communication                        [unix(7)](https://man7.org/linux/man-pages/man7/unix.7.html)
* **AF_LOCAL**     Synonym for AF_UNIX
* **AF_APPLETALK** AppleTalk                                  [ddp(7)](https://man7.org/linux/man-pages/man7/ddp.7.html)  

다른 옵션은 man page 참고.

### int type
* **SOCK_STREAM**   Provides sequenced, reliable, two-way, connection-based
              byte streams.  An out-of-band data transmission mechanism
              may be supported. (TCP)

* **SOCK_DGRAM**    Supports datagrams (connectionless, unreliable messages of
              a fixed maximum length). (UDP)

*  **SOCK_SEQPACKET**  Provides a sequenced, reliable, two-way connection-based
              data transmission path for datagrams of fixed maximum
              length; a consumer is required to read an entire packet
              with each input system call.

다른 옵션은 man page 참고.

### int protocol

/etc/protocols 참고.

### RETURN VALUE
* 성공 : 새로운 소켓 FD
* 실패 : -1, errno 


## inet_addr

[man 3 inet_addr](https://www.freebsd.org/cgi/man.cgi?query=inet_addr&apropos=0&sektion=0&manpath=FreeBSD+4.6-RELEASE&format=html)

`in_addr_t inet_addr(const char *ip);`

* 0.0.0.0 형식의 아이피 주소를 network byte order의 binary로 바꿔주는 함수.
* `typedef uint32_t in_addr_t;`


## bind

[man 2 bind](https://man7.org/linux/man-pages/man2/bind.2.html)

`int bind(int sockfd, const struct sockaddr *addr, socklen_t addrlen);`

### struct sockaddr* addr

```
typedef unsigned short int sa_family_t;

struct sockaddr
  {
    sa_family_t sa_family;        /* Common data: address family and length.  */
    char        sa_data[14];	  /* Address data.  */
 }; // 16 byte = 2byte + 14byte;
```
원래 위의 sockaddr구조체를 사용했지만, data부분에 포트와 아이피가 같이 붙어 있어서 매우 불편.
그래서 아래의 구조체로 편리성을 높이고, 함수에 인자로 대입할 때 형변환을 해주는 방식으로 사용함.
```
typedef uint16_t in_port_t;
typedef uint32_t in_addr_t;
struct in_addr{
    in_addr_t s_addr;
};

/* Structure describing an Internet socket address.  */
struct sockaddr_in{
    sa_family_t    sin_family;
    in_port_t      sin_port;	        /* Port number.  */
    struct in_addr sin_addr;		/* Internet address.  */

    /* Pad to size of `struct sockaddr'.  */
    unsigned char  sin_zero[sizeof (struct sockaddr)
			   - sizeof (sa_family)
			   - sizeof (in_port_t)
			   - sizeof (struct in_addr)];
}; // 16byte = 2byte + 2byte + 4byte + 8byte

```

### socklen_t addrlen

`typedef unsigned int socklen_t`

### RETURN VALUE
* 성공: 0
* 실패: -1, errno

### 사용예시

```
#include <arpa/inet.h>
#include <netinet/in.h>
#include <string.h>
#include <sys/socket.h>
#include <sys/types.h>

int main() {
  int sfd = socket(AF_INET, SOCK_STREAM, 0);

  struct sockaddr_in srv_addr;
  in_addr_t netaddr = inet_addr("127.0.0.1");

  memset(&srv_addr, 0, sizeof(srv_addr));
  srv_addr.sin_family = AF_INET;
  srv_addr.sin_port = htons(4000);
  srv_addr.sin_addr.s_addr = htonl(netaddr);

  bind(sfd, (struct sockaddr *)&srv_addr, sizeof(srv_addr));
}

```


## listen

[man 2 listen](https://man7.org/linux/man-pages/man2/listen.2.html)

`int listen(int sockfd, int backlog);`

### int sockfd
* 인자로 들어온 소켓을 passive socket으로 만들고, accept를 이용해 연결 요청을 받는 데에 사용됨.
* 소켓의 타입은 SOCK_STREAM, SOCK_SEQPACKET 중 하나.

### int backlog
* 연결을 기다리는 queue의 최대 사이즈.
* queue가 꽉 찼을 때 클라이언트가 연결 시도를 하면, 클라이언트에 ECONNREFUSED를 보냄. 프로토콜이 재송신 기능을 지원하면 그냥 무시.

### RETURN VALUE
* 성공: 0
* 실패: -1, errno


## accept

[man 2 accept](https://man7.org/linux/man-pages/man2/accept4.2.html)

`int accept(int sockfd, struct sockaddr *restrict addr, socklen_t *restrict addrlen);`

* connection-based socket types (SOCK_STREAM, SOCK_SEQPACKET)와 사용.
* 소켓이 듣고 있는, 연결을 기다리는 queue에서 첫 번째 요청을 꺼내서 새로운 소켓을 만들고 fd 리턴.
* 새로 생성된 소켓은 LISTEN상태가 아님.
* 원래 소켓은 이 함수 호출에 영향을 받지 않음.

### int sockfd
* socket() -> bind() -> listen()을 거친 socket fd

### struct sockaddr* restrict addr
* 구조체는 peer socket의 주소로 채워짐. ( peer socket: 서버 입장에선, 접속을 요청한 client 쪽 소켓 )
* addr로 리턴되는 데이터의 정확한 형식은 소켓의 address family에 따라 정해짐.
* NULL이면, 아무것도 채워지지 않음. 이 경우 addrlen도 NULL이어야함.

### socklen_t* restrict addrlen
* 입력값도 넣고, 반환값도 받는 인자.
* addr이 가리키는 구조체 변수의 크기가 담겨있어야함. peer address의 실제 크기 반환.
* 구조체의 크기가 작으면, 받은 주소가 짤려있음, 이 경우 addrlen은 호출 시의 입력값보다 큰 값을 리턴.
* 소켓이 BLOCK 상태에서 queue가 비어 있으면 accept는 프로그램을 blocking 상태로 기다리게 함.
* 소켓이 NON-BLOCK 상태에서 queue가 비어 있으면 accept는 EAGAIN 또는 EWOULDBLOCK를 리턴.

       In order to be notified of incoming connections on a socket, you
       can use   A readable event will
       be delivered when a new connection is attempted and you may then
       call accept() to get a socket for that connection.
       Alternatively, you can set the socket to deliver SIGIO when
       activity occurs on a socket; see [socket(7)](https://man7.org/linux/man-pages/man7/socket.7.html) for details.

### RETURN VALUE
* 성공: peer socket fd
* 실패: -1, errno, addrlen 안 바뀜

   Error handling
       Linux accept() (and accept4()) passes already-pending network
       errors on the new socket as an error code from accept().  This
       behavior differs from other BSD socket implementations.  For
       reliable operation the application should detect the network
       errors defined for the protocol after accept() and treat them
       like EAGAIN by retrying.  In the case of TCP/IP, these are
       ENETDOWN, EPROTO, ENOPROTOOPT, EHOSTDOWN, ENONET, EHOSTUNREACH,
       EOPNOTSUPP, and ENETUNREACH.





# < select and equivalents >

[man 2 select](https://man7.org/linux/man-pages/man2/select.2.html) <br>
[man 2 poll](https://man7.org/linux/man-pages/man2/poll.2.html)<br>
[man 7 epoll](https://man7.org/linux/man-pages/man7/epoll.7.html)<br>
[man 2 kevent](https://www.freebsd.org/cgi/man.cgi?query=kevent&apropos=0&sektion=0&manpath=FreeBSD+9.0-RELEASE&arch=default&format=html)<br>

This is I/O multiflexing

[https://applefarm.tistory.com/144](https://applefarm.tistory.com/144)

블로그에 거의 완벽하게 정리되어 있네요.. 참내

- select
- poll
- epoll(epoll_create, epoll_ctil, epoll_wait)
- kqueue(kqueue, kevent) → BSD 버젼의 epoll

poll은 내부적으로 select로 구현되어있다

select와 poll의 차이는 fd 최대 개수. 

select는 1024개로(대부분의 시스템에서) 하드코딩되어 있습니다.(/usr/include/sys/select.h, /usr/include/bits/typesizes.h에서 FD_SETSIZE로 검색)

epoll, kqueue에 비해 select와 poll은 구리다. fd를 하나하나 체크하냐, 아니냐의 차이. 

```java
select의 단점을 극복하기 위해 커널 레벨의 멀티플렉싱을 지원함. 
fd에 대한 루프를 돌지 않고, 커널에게 정보를 요청하는 함수를 호출할 때마다 전체 관찰 대상에 대한 정보를 넘기지도 않는다.
또한 epoll_wait함수를 호출하면 관찰 대상의 정보를 매번 전달할 필요가 없다.
이 부분을 직접 운영체제에서 담당하고, 관찰 대상의 저장소를 만들어달라고 OS에 요청하면 그 저장소에 해당하는 fd를 리턴해준다.
관찰 대상 범위가 달라지면 epoll_fd를 통해 확인을 한다. 따라서 전체 fd 리스트를 순회하면서 FD_ISSET을 하지 않아도 된다.
```

<img width="200" alt="스크린샷 2022-08-09 오전 10 45 24" src="https://user-images.githubusercontent.com/90166901/183548167-9c0fe722-a7e4-4173-bd23-278fb86b0ebb.png">


[https://monkey.org/~provos/libevent/libevent-benchmark.jpg](https://monkey.org/~provos/libevent/libevent-benchmark.jpg)

지수적으로 차이나는 성능..

KingGodGuitarist hyeonski님의 kqueue 강의

[https://hyeonski.tistory.com/9](https://hyeonski.tistory.com/9)



# < file descriptor control >

[https://reakwon.tistory.com/110](https://reakwon.tistory.com/110)

- fcntl
    
    열린 fd의 속성을 변경합니다. open이 없는데 fd를 어케 열죠? kqueue가 열어줍니다. close가 없는데 fd를 어떻게 닫죠? C ++98의 모든 함수가 허용되었다는 사실! open도 쓸 수 있었다… 아무튼 그럼
    
- flag - `F_SETFL, O_NONBLOCK`
    - F_SETFL
        
        파일 상태 속성들을 세번째 인수로 받아 설정합니다. **O_APPEND, O_NONBLOCK, O_SYNC, O_DSYNC, O_RSYNC, O_FSYNC, O_ASYNC 속성만 변경**
        할 수 있습니다. 읽기, 쓰기 관련 플래그(O_WRONLY, O_RDONLY, O_RDWR)은 조회할 수는 있지만 변경할 수 없음을 유의하세요.
        
    - O_NONBLOCK
        
        !<img width="862" alt="스크린샷 2022-08-09 오전 11 01 53" src="https://user-images.githubusercontent.com/90166901/183548096-3d81f518-cf23-498e-b516-752f4c976c5f.png">

        
        요지는(이쑤시개 아님) 입력 대기 없이 프로그램은 계속된다는 점
        
        BLOCK하지 않습니다