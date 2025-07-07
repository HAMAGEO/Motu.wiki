작성 중

## ↔️ WebSocket

## ➡️ SSE (Server-Sent Event)
> SSE는 클라이언트가 서버에 연결을 맺으면, 서버가 클라이언트에 실시간으로 데이터를 지속적으로 push하는 기술

- HTTP 기반의 단방향 실시간 통신
- 서버에서 클라이언트로의 전송만 가능하고, 클라이언트에서 서버로 요청은 불가능
- 기본적으로 텍스트 스트림(text/event-stream) 방식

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
sse.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log(data);
}
```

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

### SSE를 사용하면 좋은 곳
- 코인 실시간 체결 데이터: 백엔드가 실시간으로 체결 정보를 push
- 호가창 데이터: 실시간으로 수량, 가격 변경을 push
- 알림 시스템: 새로운 메세지, 알림, 경고 등을 실시간으로 표시
- 서버 상태 모니터링: 서버 CPU, 메모리, 상태 등 실시간으로 갱신
- 실시간 뉴스/이벤트: 뉴스 속보나, 속도가 중요할 때 간편하게 push