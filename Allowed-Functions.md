

## htons, htonl, ntohs, ntohl

host의 byte order에서 network btye order로 바꿔주는 함수.

- byte order : big endian, little endian
- htons : host to network short(unsigned short int)
- htonl(unsigned long int)
- ntohs, ntohl 은 반대.


## socket

[man socket](https://man7.org/linux/man-pages/man2/socket.2.html)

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
* 성공 : 소켓 FD
* 실패 : -1, errno 


## inet_addr

[man inet_addr](https://www.freebsd.org/cgi/man.cgi?query=inet_addr&apropos=0&sektion=0&manpath=FreeBSD+4.6-RELEASE&format=html)

`in_addr_t inet_addr(const char *ip);`

* 0.0.0.0 형식의 아이피 주소를 network byte order의 binary로 바꿔주는 함수.
* `typedef uint32_t in_addr_t;`


## bind

[man bind](https://man7.org/linux/man-pages/man2/bind.2.html)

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

[man listen](https://man7.org/linux/man-pages/man2/listen.2.html)

`int listen(int sockfd, int backlog);`

### int sockfd
* 인자로 들어온 소켓을 passive socket으로 만들고, accept를 이용해 연결 요청을 받는 데에 사용됨.
* 소켓의 타입은 SOCK_STREAM, SOCK_SEQPACKET 중 하나.

### int backlog

       The backlog argument defines the maximum length to which the
       queue of pending connections for sockfd may grow.  If a
       connection request arrives when the queue is full, the client may
       receive an error with an indication of ECONNREFUSED or, if the
       underlying protocol supports retransmission, the request may be
       ignored so that a later reattempt at connection succeeds.

### RETURN VALUE
* 성공: 0
* 실패: -1, errno




