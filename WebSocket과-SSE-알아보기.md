## ↔️ WebSocket
![image](https://github.com/user-attachments/assets/eb868cf9-bf0e-4ef4-99b6-bc8ea96652b9)


> WebSocket은 브라우저와 서버 간의 양방향 통신을 지속적으로 유지할 수 있는 프로토콜

- HTTP와 다르게 클라이언트와 서버가 연결을 하면 계속 유지하며 양쪽이 자유롭게 데이터를 주고 받음
- 연결 후에는 요청/응답 없이도 데이터 전달 가능

### WebSocket의 등장 이유
- 기존의 HTTP는 요청-응답 구조로 서버는 클라이언트가 요청해야만 응답이 가능했다.
- 실시간성이 필요할 때 기존 HTTP는 매번 폴링해야 해서, 네트워크 낭비와 지연이 발생한다.
- 한 번 요청으로 양방향으로 자유롭게 통신이 가능한 방식이 필요했다.

### 전체 흐름
**1. 클라이언트가 서버에 WebSocket 연결 요청**
```ts
const socket = new WebSocket('wss://example.com/ws');
```

**2. 서버가 응답을 보내 연결 승인**

``` ts
const server = http.createServer();
const wss = new WebSocket.Server({ server });

server.listen(3000, () => {
  console.log('서버 실행 중');
});
```

**3. 연결이 성립되면 WebSocket 통신 시작하며 양방향 송수신**

`클라이언트`
```ts
socket.onopen = () => {
  socket.send('hello server');
};

socket.onmessage = (event) => {
  console.log(event.data);
};

socket.onclose = () => {
  console.log('연결 종료');
};
```

`서버`
```ts
wss.on('connection', (ws, req) => {
  console.log('클라이언트 연결');

  ws.on('message', (message) => {
    console.log('클라이언트로부터 받은 메세지', message.toString());
    ws.send('서버 응답');
  });

  ws.on('close', () => {
    console.log('클라이언트 연결 종료');
  });
});
```

### 어떻게 실시간 통신이 가능할까?
> 한 번 연결을 맺고 연결을 끊지 않고 유지하는 것이 핵심이다. 연결이 유지되는 동안 서버는 클라이언트에게 자유롭게 메세지를 보낼 수 있다.

- WebSocket은 TCP 기반이며, 내부적으로 프레임 단위로 메세지를 주고 받는다.
- TCP 연결이 끊기지 않는 이상 실시간 전송이 가능하다.
- ping/pong 프레임으로 연결 유지를 지속적으로 확인한다.

### WebSocket의 단점
- 연결을 끊지 않고 유지하므로 메모리 사용량이 많다.
- 여러 서버 간 클라이언트 연결 상태를 공유하게 되면 Redis Pub/Sub, sticky session, load blancer 설정이 필요하다.

### WebSocket을 사용하면 좋은 곳
- 실시간 채팅/메시징 시스템: 양방향으로 즉시 전달 필요
- 멀티 플레이어 게임: 유저들의 행동(이동, 공격 등)을 서버가 빠르게 동기화
- 금융 매수/매도 요청: 매수/매도 요청 시 서버가 결과를 실시간 반영
- 실시간 협업/공동 편집 툴: 여러 사용자가 동시에 작업할 때 양방향 상태 전파
- 알림 시스템: 단순 push가 아닌 사용자가 답하는 상호작용 알림일 때 알림 전송
- 실시간 위치 추적 시스템: 클라이언트 위치를 서버로 전송하고 다른 유저에게 전달

## ➡️ SSE (Server-Sent Event)
![image](https://github.com/user-attachments/assets/77c1a13c-4d39-4fc9-9dc6-5968712d065f)


> SSE는 클라이언트가 서버에 연결을 맺으면, 서버가 클라이언트에 실시간으로 데이터를 지속적으로 push하는 기술

- HTTP 기반의 단방향 실시간 통신
- 서버에서 클라이언트로의 전송만 가능하고, 클라이언트에서 서버로 요청은 불가능
- 기본적으로 텍스트 스트림(text/event-stream) 방식

> SSE는 HTTP의 청크 인코딩을 활용하여 단일 HTTP 요청으로 지속적인 연결을 유지한다. 서버는 text/event-stream 형태로 데이터를 전송하고, 클라이언트는 EventSource API를 통해 이를 수신한다. 일반적인 HTTP 요청과 달리 SSE는 서버가 응답을 완료하지 않고 계속해서 데이터를 전송할 수 있다.

### SSE의 등장 이유
- 기존의 HTTP는 요청-응답 1회성 구조로 실시간 통신이 불가능했다.
- WebSocket은 풀 양방향 통신과 복잡한 연결 관리로 무겁다.
- 서버에서 클라이언트로 알림을 주기 위한 가벼운 실시간 통신 방식이 필요했다.

> 실시간으로 정보를 push하여 필요한 곳에서 간편하고 효율적으로 사용 가능하다.

### 전체 흐름

**1. 클라이언트에서 EventSource로 연결**
``` ts
const sse = new EventSource('/stream/trades');
```
서버에 연결을 요청한다.

**2. 서버는 Content-Type: text/event-stream으로 응답**
``` ts
res.setHeader('Content-Type', 'text/event-stream');
res.write('data: {"price": 50000, "volume": 1.2}\n\n');
```

**3. 이후 서버는 원하는 타이밍에 데이터를 계속 push**
``` ts
setInterval(() => {
  res.write(`data: ${JSON.stringfy(data)}\n\n`);
}, 1000);
```

**4. 클아이언트에서는 메세지를 수신하여 UI 업데이트**

``` ts
sse.onopen = (event) => {
  console.log('SSE 연결 성공', event);
  setConnectionStatus('connected');
};

sse.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log(data);
}
```

**연결 흐름 정리**

1. 클라이언트: EventSource 객체를 생성해 서버에 연결 요청 
2. 서버: 요청을 받아 해당 클라이언트와의 연결 유지

**서버가 각 클라이언트 연결을 고유하게 식별하는 방법**
- URL 파라미터나 헤더를 통해 사용자 ID를 전달한다. 
- 세션이나 쿠키를 활용해 사용자를 구분한다.

> 각 클라이언트에게 맞는 데이터를 보내기 위해 서버는 일반적으로 연결된 클라이언트 목록을 메모리에 저장하고, 각 클라이언트의 정보(사용자 ID 등)를 함께 보관한다. 데이터를 전송할 때는 이 정보를 기반으로 해당 클라이언트에게만 관련 데이터를 전송한다.


### 서버가 실시간 데이터를 어떻게 push할 수 있을까?
예를 들어 코인 체결 내역을 실시간으로 SSE로 클라이언트에 push하는 상황을 생각해볼 수 있다.

**서버**
- 백엔드가 업비트와 WebSocket 연결을 유지한다.
  - 업비트에 WebScoket으로 연결하여 체결 내역을 계속 수신한다.
- 수신 받은 데이터를 SSE를 통해 사용자에게 push한다.
  - 클라이언트는 SSE로 백엔드에 연결한다. (/sse/trade)
  - 서버는 받은 체결 데이터를 각 SSE에 연결된 유저에게 전달한다.

```ts
업비트_websocket.on('message', (data) => {
  sseClients.forEach(client => {
    client.res.write(`data: ${data}\n\n`);
  });
});
```
- 서버는 실시간 데이터를 외부에서 수신한다.
- SSE로 클라이언트에게 push한다.

### SSE의 단점
- 단방향 통신만 가능하기 때문에 클라이언트가 서버로 요청을 보내고 싶다면 별도의 HTTP 요청이 필요하다.
- IE 브라우저는 지원하지 않고, 일부 브라우저는 동시 연결 수를 도메인 당 6개로 제한한다.
- 네트워크가 끊기면 클라이언트가 다시 연결을 시도해야한다.

### SSE를 사용하면 좋은 곳
- 코인 실시간 체결 데이터: 백엔드가 실시간으로 체결 정보를 push
- 호가창 데이터: 실시간으로 수량, 가격 변경을 push
- 알림 시스템: 새로운 메세지, 알림, 경고 등을 실시간으로 표시
- 서버 상태 모니터링: 서버 CPU, 메모리, 상태 등 실시간으로 갱신
- 실시간 뉴스/이벤트: 뉴스 속보나, 속도가 중요할 때 간편하게 push

## ☑️ WebSocket과 SSE의 차이

항목 | WebSocket | SSE
:-:|:-:|:-:
통신 방향 | 양방향 | 단방향 (서버 → 클라이언트)
기반 프로토콜 | TCP (wss/ws) | HTTP (text/event-stream)
브라우저 지원 | 거의 모든 브라우저 | IE 지원 안 됨
용도 | 복잡한 실시간 상호작용 | 단순 알림/데이터 푸시
연결 수 | 제한 없음 | 브라우저 제한 있음 (~6개)

### 성능 비교

항목 | WebSocket | SSE
:-:|:-:|:-:
연결 수 관리 | 복잡 (커넥션 유지됨) | 비교적 단순
수천~수만 연결 | 서버 부하 관리 중요<br/>(Node.js: 클러스터+Redis Pub/Sub 필요) | 브라우저가 제한하는 연결 수 문제
서버 리소스 | 메모리 지속 사용 | 상대적으로 적음 (HTTP 커넥션 재활용)


