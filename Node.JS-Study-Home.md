Welcome to the study_nodejs wiki!

# 개요
## Node.JS 란?
Node.js® is a JavaScript runtime built on Chrome's V8 JavaScript engine. Node.js uses an event-driven, non-blocking I/O model that makes it lightweight and efficient. Node.js' package ecosystem, npm, is the largest ecosystem of open source libraries in the world.

Node.js®는 Chrome의 V8 자바 스크립트 엔진 에 기반한 자바 스크립트 런타임 입니다. Node.js는 가볍고 효율적인 이벤트 구동 비 블로킹 I / O 모델을 사용합니다. Node.js의 패키지 에코 시스템 인 npm 은 전 세계 오픈 소스 라이브러리 중 가장 큰 생태계입니다.

## Node.JS 에 대해서
As an asynchronous event driven JavaScript runtime, Node is designed to build scalable network applications. In the following "hello world" example, many connections can be handled concurrently. Upon each connection the callback is fired, but if there is no work to be done, Node will sleep.

비동기 이벤트 구동 JavaScript 런타임 인 ​​Node는 확장 가능한 네트워크 응용 프로그램을 개발하도록 설계되었습니다. 다음 "hello world"예제에서 많은 연결을 동시에 처리 할 수 ​​있습니다. 각 연결시 콜백이 시작되지만 수행 할 작업이 없으면 노드는 잠자기 상태가됩니다.

```javascript
const http = require('http');

const hostname = '127.0.0.1';
const port = 3000;

const server = http.createServer((req, res) => {
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/plain');
  res.end('Hello World\n');
});

server.listen(port, hostname, () => {
  console.log(`Server running at http://${hostname}:${port}/`);
});
```

This is in contrast to today's more common concurrency model where OS threads are employed. Thread-based networking is relatively inefficient and very difficult to use. Furthermore, users of Node are free from worries of dead-locking the process, since there are no locks. Almost no function in Node directly performs I/O, so the process never blocks. Because nothing blocks, scalable systems are very reasonable to develop in Node.

이는 OS 스레드가 사용되는 오늘날의보다 일반적인 동시성 모델과는 대조적입니다. 스레드 기반 네트워킹은 상대적으로 비효율적이며 사용하기가 어렵습니다. 또한, 노드의 사용자는 잠금이 없으므로 프로세스를 데드 록 (dead-locking) 할 걱정이 없습니다. Node에서 함수가 I / O를 직접 수행하지 않으므로 프로세스가 결코 차단되지 않습니다. 블록이 없으므로 확장 가능한 시스템은 노드에서 개발하는 것이 매우 합리적입니다.

If some of this language is unfamiliar, there is a full article on Blocking vs Non-Blocking.

이 언어 중 일부가 익숙하지 않은 경우 Blocking vs Non-Blocking 에 대한 전체 기사가 있습니다.

Node is similar in design to, and influenced by, systems like Ruby's Event Machine or Python's Twisted. Node takes the event model a bit further. It presents an event loop as a runtime construct instead of as a library. In other systems there is always a blocking call to start the event-loop. Typically behavior is defined through callbacks at the beginning of a script and at the end starts a server through a blocking call like EventMachine::run(). In Node there is no such start-the-event-loop call. Node simply enters the event loop after executing the input script. Node exits the event loop when there are no more callbacks to perform. This behavior is like browser JavaScript — the event loop is hidden from the user.

Node는 Ruby의 Event Machine 이나 Python의 Twisted 와 같은 시스템과 디자인이 비슷하며 영향을받습니다 . 노드는 이벤트 모델을 조금 더 사용합니다. 그것은 선물 이벤트 루프 런타임 구조로 대신 라이브러리로합니다. 다른 시스템에서는 이벤트 루프를 시작하기 위해 항상 블로킹 호출이 있습니다. 일반적으로 동작은 스크립트의 시작 부분에 콜백을 통해 정의되며 마지막에는 다음과 같은 블로킹 호출을 통해 서버가 시작됩니다 EventMachine::run(). Node에는 이러한 이벤트 시작 루프 호출이 없습니다. 노드는 입력 스크립트를 실행 한 후 이벤트 루프를 입력하기 만하면됩니다. 수행 할 콜백이 더 이상 없을 때 Node는 이벤트 루프를 종료합니다. 이 동작은 브라우저 JavaScript와 유사합니다. 이벤트 루프는 사용자에게 표시되지 않습니다.

HTTP is a first class citizen in Node, designed with streaming and low latency in mind. This makes Node well suited for the foundation of a web library or framework.

HTTP는 스트리밍과 낮은 대기 시간을 염두에두고 설계된 Node의 일급 시민입니다. 따라서 Node는 웹 라이브러리 또는 프레임 워크의 기반으로 적합합니다.

Just because Node is designed without threads, doesn't mean you cannot take advantage of multiple cores in your environment. Child processes can be spawned by using our child_process.fork() API, and are designed to be easy to communicate with. Built upon that same interface is the cluster module, which allows you to share sockets between processes to enable load balancing over your cores.

노드가 스레드없이 설계 되었기 때문에 사용자 환경에서 여러 코어를 사용할 수 없다는 것을 의미하지는 않습니다. 하위 프로세스는 child_process.fork()API 를 사용하여 생성 할 수 있으며 의사 소통이 쉽도록 설계되었습니다. 동일한 인터페이스를 기반으로 구축 된이 cluster모듈을 사용하면 프로세스간에 소켓을 공유하여 코어에서로드 균형을 조정할 수 있습니다.

# 기초

# 심화