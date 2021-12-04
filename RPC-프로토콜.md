## RPC (Remote Procedure Call, 원격 프로시져 호출)
* 마치 로컬에 있는 것처럼 원격 프로시져/프로그램을 호출하여 결과 만을 돌려받는 것
* IPC(inter-Process Communication)의 일종
* 네트워크에 대한 세부사항을 몰라도 분산 프로그램을 작성할 수 있게됨
* 대규모 적용이 어려운 성능 열화 문제, 호환성 미비, ~~보안 취약점~~을 가지는 등으로, 폐쇄적인 환경에서는 나름 쓸모가 있으나, 규모가 커지면 별로 쓰임 없음
    * gRPC의 경우 http/2 tls 위에서 작동하므로 보안 취약점을 가진다고는 할 수 없을것 같다.
    * 사실 RPC 프로토콜이 보안 취약점을 가진다는 글들은 많이 읽었는데, 정확하게 어떠한 보안 취약점을 가지는지 명확히 파악하지 못했다.
    * 막연하게 REST 방식이 프로시저를 직접 호출하는것보다 사용자가 실수하기 어려운 환경을 만들어 줄 수 있지 않을까? 하는 추측중
### IPC (inter-Process Communication 프로세스간 통신)
* 프로세스들 사이에 서로 데이터를 주고받는 행위 또는 그에 대한 방법이나 경로를 뜻한다.
* 주요 IPC 방식으로 파일, 소켓, 파이프, 세마포어 등이 있다.
#### 프로세스
* 프로세스(process)는 컴퓨터에서 연속적으로 실행되고 있는 컴퓨터 프로그램을 말한다.
## RPC의 종류
* XML RPC
    * 인코딩 형식 : XML
    * 전송 방식 : HTTP
    * 규약이 매우 간단
* JSON RPC
    * 인코딩 형식 : JSON
    * 전송 방식 : HTTP || TCP/IP
* gRPC
    * 인코딩 형식 : Protobuf
    * 전송 방식 : HTTP/2
## REST vs RPC
* REST
   * 리소스에 집중
   * 클라이언트의 컨텍스트를 서버쪽에 유지하지 않으므로 네트워크 문제에 상대적으로 안정적
   * ‘Last-modified’ 태그나 E-tag를 이용하여 캐시 구현 가능
   * URI로 지정한 리소스에 대한 조작을 통일되고 한정적인 인터페이스로 수행하는 아키텍처 스타일 의미
   * 매우 정형화 되어있기 때문에(URI를 이용한 리소스 표현, HTTP Mehotd를 이용한 리소스 상태 구분 등) 공개 API에 적합
* RPC
   * 액션에 집중
   * 고유 프로그램 개발에 집중 가능
   * 프로세스간 통신 기능을 비교적 쉽게 구현 가능
   * 다양한 언어를 가진 환경에서 쉽게 확장 가능
## 감상
* RPC 프로토콜 자체는 상당히 오래된 프로토콜이다.(HTTP : 1989년 / RPC : 1984년)
* 한동안 HTTP 기반의 REST API에 밀려 사용되지 않았음.
    * REST API에 비해 공개된 API에 사용하기 적합하지 않음.
* 모놀리식 아키텍처에서는 RPC를 별로 사용하지 않았던것 같음
    * 프로세스 내부에서 메서드를 호출하는게 굳이 원격으로 호출하는것보다 비용이 적기 때문
* 마이크로서비스 아키텍쳐가 각광받게 되면서, 서비스간 통신에 RPC 프로토콜을 사용하게 된것 같음
    * 마이크로서비스의 경우 각각의 서비스 구현에 다양한 언어/프레임워크를 사용
    * RPC의 경우 언어에 상관없이 서비스간 프로시저 호출을 가능하게 함
* 타다의 경우 모바일 앱과의 스트림 데이터 교환에 gRPC를 사용하고 있는데, 모바일 앱과의 통신이 내부 서비스간 통신만큼 ~~안전~~한지 잘 모르겠음
    * HTTP/2 TLS를 사용하는 만큼 안전하지 않다고 볼수는 없을것 같다.
* gRPC의 장점으로 성능에 대해 말하는데, 성능상의 이점이 RPC를 사용하기 때문에 오는것인지, Protobuf와 HTTP/2 ~~stream~~에서 오는것인지 잘 모르겠음
    * 잠정적으로 gRPC의 이점이 RPC가 아닌 Protobuf와 HTTP/2에서 오는것이라 판단하고 있음
* 타다의 경우 일부 HTTP/2 API를 사용 하고, 일부 gRPC를 사용하고 있는것으로 보인다. 왜 모두 gRPC를 사용하지 않는것일까?
* 모빌리티 서비스의 경우 주로 모바일 환경에서 사용하므로,Protobuf 사용에 이점이 있었을듯
    * Protobuf의 경우 JSON보다 적은 CPU파워로 빠르게 직렬화/역직렬화를 수행할 수 있음
## 참고
* [RPC 프로토콜](http://www.ktword.co.kr/test/view/view.php?m_temp1=1797)
* [RPC와 IPC의 차이](https://stackoverflow.com/questions/2161674/is-there-a-difference-between-rpc-and-ipc)
* [프로세스간 통신](https://ko.wikipedia.org/wiki/프로세스_간_통신)
* [프로세스](https://ko.wikipedia.org/wiki/프로세스)
* [RPC 보안 취약점](https://skynarciss.tistory.com/132)
* [RPC의 간략한 역사](https://speakerdeck.com/caitiem20/a-brief-history-of-distributed-programming-rpc?slide=12)
* [XML RPC](https://ko.wikipedia.org/wiki/XML-RPC)
* [JSON RPC](https://ko.wikipedia.org/wiki/JSON-RPC)
* [gRPC](https://ko.wikipedia.org/wiki/GRPC)
* [REST의 특징](https://meetup.toast.com/posts/92)
* [REST와 RPC의 차이1](https://www.quora.com/What-is-the-difference-between-REST-and-RPC)
* [REST와 RPC의 차이2](https://stackoverflow.com/questions/7410040/what-differentiates-a-rest-web-service-from-a-rpc-like-one)
* [REST와 RPC의 차이3](https://mindock.github.io/network/rest-rpc/)
* [REST vs GralhQL vs RPC](https://medium.com/devops-dudes/graphql-vs-rest-vs-grpc-411a0a60d18d)
* [마이크로 서비스 아키텍처의 통신](https://docs.microsoft.com/en-us/dotnet/architecture/microservices/architect-microservice-container-applications/communication-in-microservice-architecture)
* [gRPC](https://www.wallarm.com/what/the-concept-of-grpc)
* [REST와 gRPC 퍼포먼스 비교](https://medium.com/swlh/performance-comparison-on-spring-rest-vs-grpc-unary-and-stream-processing-4ea032777051)