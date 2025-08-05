## 🎨 초기 데이터는 REST API로 실시간 업데이트는 WebSocket 통신

현재 주로 작업하는 페이지가 메인 페이지와 코인 상세 페이지이다.

- **REST API**: 초기 페이지에 접속하면 과거 데이터를 불러오게 된다. 예를 들어 체결내역을 보여주는 컴포넌트라면, 이전 체결내역 데이터 50개를 REST API로 요청한다.
- **WebSocket**: 체결내역에서 업데이트할 내용이 추가되면 실시간으로 보내준다. 하나씩 오게 되며 기존 과거의 체결내역에 더해서 데이터를 관리하게 된다.

**메인 페이지**

<img width="80%" alt="스크린샷 2025-08-04 오후 4 23 54" src="https://github.com/user-attachments/assets/1a182b0b-9bb1-4175-a020-69f5855eefea" />

좌측은 코인 목록이 있고 우측엔 체크포인트로 코인 동향과 모의투자 순위를 볼 수 있다.

**코인 상세 페이지**

<img width="80%" alt="스크린샷 2025-08-04 오후 4 24 24" src="https://github.com/user-attachments/assets/74aaceec-c4c7-448c-a249-7eae0116e5f4" />

특정 코인에 대한 차트와 체결내역 그리고 호가창과 해당 코인을 매매할 수 있는 창이 있다.

---

## 메인 페이지

### 1. 코인 목록과 체크포인트 부분을 분리하기

백엔드 측에서 코인 목록 API를 먼저 개발해서 데이터를 보내주고, 체크포인트 관련 API를 개발하던 중 체크포인트 관련 API를 여러개로 나누는 것이 아닌 코인 목록과 체크포인트 API를 2개만 만드는 제안을 했다.

- 여러 API가 생성되면 여러 요청이 가야하고 이는 오버헤드가 발생한다.
- 실제로 체크포인트 데이터는 여러 영역으로 나눠지지만 데이터 양은 그렇게 많지 않다. 
- 체크포인트에 필요한 데이터를 한 번에 보내주되 타입으로 나눠 프론트엔드에서 사용하는 것이 더 합리적인 선택이었다.

---

### 2. 필요한 데이터 정리하기

<img width="80%" src="https://github.com/user-attachments/assets/787dcabd-62c8-4eb2-922e-c666b7f2b321">

> 응답이 위에서 바로 배열로 나와있지만 실제로 백엔드에서 응답은 `data: 작성된 배열` 형태가 맞다. 메타 데이터가 추가될 수 있기 때문에 이와 같이 구성했다.

> 그림은 설계이기 때문에, 일부 data 필드의 세부 타입은 그림과 다를 수 있다. 흐름 정도가 이렇다는 것을 나타낸 것으로 보면 된다.

---

📋 **코인 목록**

> **REST API**
> 코인 목록을 처음 받아오기 위해서는 REST API 요청을 보낸다. `/api/coins`로 보내면 모든 코인 목록이 오게 된다.

`백엔드에서 보내주는 데이터 타입`
```
[
  {
    market: "KRW-BTC",
    koreanName: "비트코인",
    tradePrice: 75000000.0,
    change: "RISE",
    changePrice: 1500000.0,
    changeRate: 0.0211,
    accTradePrice24h: 385000000000.0,
  },
  ...
]
```

> **WebSocket**
> 특정 코인은 가격이 변동되고 거래량은 증가한다. 이러한 변화를 실시간으로 보내주는 역할을 WebSocket이 수행한다.

`클라이언트의 코인 목록 구독 메세지`
```
{ action: "subscribe", type: "coins" }
```
코인 목록을 구독하겠다는 구독 메세지를 전송하게 된다.

`백엔드에서 보내주는 메세지`

클라이언트가 구독하겠다는 것이 coins라면, 이를 구독하는 클라이언트에게 변경된 코인 정보를 전송해준다.

```
interface Data {
  market: string;
  koreanName: string;
  tradePrice: number;
  change: "RISE" | "FALL" | "EVEN";
  changePrice: number;
  changeRate: number;
  accTradePrice24h: number;
}
```

💥 **논의해볼 점**
> `{ data: [], ...메타데이터 }` 이런 형태로 보내는게 일반적인데 현재 백엔드 데이터는 메타데이터가 없기에 바로 배열로 보내어도 상관 없기 때문에 배열로 주고 있는데, 수정하는 것이 좋을지 논의해보면 좋을거 같다. 

---

☑️ **체크포인트**

체크포인트는 코인 목록과 다르게 여러 정보가 담겨있다. 요청하면 한 번에 보내주지만, 타입 구분이 필요하다.

> **REST API**
> 체크포인트 데이터를 처음 받아오기 위해서는 REST API 요청을 보낸다. `/api/coins/checkpoint`로 요청을 보낸다.

`체크포인트에 필요한 데이터`
- **비트코인/이더리움 차트 관련 데이터**: 각 코인의 주봉 캔들 데이터, 각 코인의 현재가+전일대비 등락률
- **체결강도 Top5**: 매수 체결 강도가 높은 코인 5개와 매도 체결 강도가 높은 코인 5개
- **모의투자 순위**: 수익률이 가장 높은 5명의 사용자 
- **주간 상승률/하락률**: 일주일 간 가장 많이 상승한 코인과 가장 많이 하락한 코인 5개

> 4가지 영역 데이터를 한 번에 보내주기 때문에 타입 구분이 필요하다.

- **비트코인/이더리움 차트 관련 데이터**: coinTrend
- **체결강도 Top5**: tradeStrength
- **모의투자 순위**: tradeRank
- **주간 상승률/하락률**: weeklyChangeRate

`백엔드에서 보내주는 데이터 타입`

**비트코인/이더리움 데이터**
```
interface Candle {
  candleDateTimeKst: string;
  openingPrice: number;
  highPrice: number;
  lowPrice: number;
  tradePrice: number;
  timestamp: number;
  candleAccTradePrice: number;
  candleAccTradeVolume: number;
  firstDayOfPeriod: string;
}

interface CoinInfo {
  market: string;
  tradePrice: number;
  change: "RISE" | "FALL" | "EVEN";
  changeRate: number;
  candle: Candle[];
}

interface CoinTrend {
  type: "coinTrend";
  data: CoinInfo[];
}
```

**체결강도 데이터**
> Strength는 매수 체결강도와 매도 체결강도 2가지로, buy, sell로 구분한다.
```
interface Strength {  
  rank: number;
  market: string;
  koreanName: string;
  strength: number; 
}

interface TradeStrength {
  type: "tradeStrength";
  data: {
    buy: Strength[]; 
    sell: Strength[];
  };
}
```

**모의투자 순위**
```
interface UserInfo {
  rank: number;
  userName: string;
  returnRate: number;
  returnSign: "RISE" | "FALL" | "EVEN";
}

interface TradeRank {
  type: "tradeRank";
  data: UserInfo[];
}
```

**주간 상승률/하락률**
```
interface CoinInfo {
  rank: number;
  market: string;
  koreanName: string;
  weeklyChangeRate: number;
}

interface WeeklyChangeRate {
  type: "weeklyChangeRate";
  data: {
    rise: CoinInfo[],
    fall: CoinInfo[]
  }
}
```

`체크포인트 전체 응답 타입`
```
interface Checkpoint {
  data: (CoinTrend | TradeStrength | TradeRank | WeeklyChangeRate)[];
}
```

`프론트엔드에서 사용 중인 체크포인트 Mock 데이터`
``` typescript
const checkpointData = {
  data: [
    {
      type: "coinTrend",
      data: [
        {
          market: "KRW-BTC",
          tradePrice: 163141000,
          change: "RISE",
          changeRate: 0.0040496544,
          candle: [ ... ]
        },
        {
          market: "KRW-ETH",
          tradePrice: 3000000,
          change: "RISE",
          changeRate: 0.005,
          candle: [ ... ]
        },
      ],
    },
    {
      type: "tradeStrength",
      data: {
        buy: [{
          rank: 1;
          market: "KRW-BTC";
          koreanName: "비트코인";
          strength: 342.43; 
        }, { ... }, { ... } ],
        sell: [{
          rank: 1;
          market: "KRW-ETH";
          koreanName: "이더리움";
          strength: 202.43; 
        }, { ... }, { ... } ]
      }
    },
    {
      type: "tradeRank",
      data: [
        {
          rank: 1;
          userName: "드뮤미";
          returnRate: 43243.22;
          returnSign: "RISE";
        },
        ...
      ]
    },
    {
      type: "weeklyChangeRate",
      data: {
        rise: [ {
          rank: 1;
          market: "KRW-BTC";
          koreanName: "비트코인";
          weeklyChangeRate: 232.32;
        }, ... ],
        fall: [ {
          rank: 1;
          market: "KRW-EHT";
          koreanName: "이더리움";
          weeklyChangeRate: 23.32;
        }, ... ],
      }
    }
  ],
};
```

---

## 코인 상세 페이지

코인 상세 페이지에서 볼 수 있는 기능은 다음과 같다.
- 해당 코인의 차트 (기본적으로 캔들과 거래량)
- 해당 코인의 체결내역
- 해당 코인의 호가창
- 해당 코인의 매매창

### 1. 차트 데이터와 호가창+체결내역 분리하기
코인 상세 페이지의 차트, 체결내역, 호가창 데이터를 한 번에 보내주는 것으로 하고 타입으로 나누는 것으로 메인 페이지처럼 구상하려했으나, 차트 데이터의 경우 일봉인지, 주봉인지 다양한 캔들 타입을 요청할 수 있기 때문에 따로 분리하는게 맞다 판단했다.

---

### 2. 필요한 데이터 정리하기

<img width="80%" src="https://github.com/user-attachments/assets/151f36a6-09a3-480f-a2d1-91fe3e0876be" />

<img width="80%" src="https://github.com/user-attachments/assets/d1fbde29-2b29-4f57-a8f3-59cf7235e4cc" />

> 그림에는 누락됐지만, timestamp도 함께 넣어 전달하는 것이 좋을거 같다.

---

### 3. 차트 영역

- **초기 요청**: REST API를 통해 원하는 기간의 캔들을 받아온다.
- **이후 업데이트**: 가격은 계속 변동되기 때문에 WebSocket으로 ticker를 구독하여 가격 변동을 확인하며 캔들을 그린다.

**REST API endpoint**
```
/api/coins/:market/candles/:period
```

- 위와 같이 요청할 수 있고, period의 값으로 전달될 수 있는 것은 minutes, hours, days, weeks, months, years가 있다.
- period가 minutes, hours일 때는 몇 분, 몇 시간인지도 받아야하기 때문에 쿼리 파라미터로 unit=5를 전달해 5분봉 캔들을 요청할 수 있다.
- 추가적으로 쿼리 파라미터로 count도 전달해 필요한 캔들 개수를 지정할 수 있다. (기본적으로 200개씩 요청할 예정)

**차트 데이터 타입**
```
interface Candle {
  candleDateTimeKst: string;
  openingPrice: number;
  highPrice: number;
  lowPrice: number;
  tradePrice: number;
  timestamp: number;
  candleAccTradeVolume: number;
  candleAccTradePrice: number;
}
```

캔들 타입이 위와 같고, 캔들 200개를 배열로 보내주면 해당 데이터의 타입은 `{ data: Candle[] }`이 된다.

---

### 4. 체결내역+호가창

> 초기 요청 시 체결내역 데이터와 호가창 데이터는 한꺼번에 보내준다.

**REST API endpoint**
```
/api/coins/:market
```

위로 요청하게 되면 응답으로 반환하는 데이터 타입은 다음과 같다.
- ticker
- tradeHistory
- orderBook

**체결내역**

- **초기 요청**: REST API를 통해 과거 체결내역 50개를 불러온다.
- **이후 업데이트**: WebSocket으로 tradeHistory를 구독하여 실시간으로 체결이 발생하면 체결내역을 하나씩 받아와 업데이트하고, 이전 데이터를 지우고 새로운 데이터를 채워 50개로 맞춘다.

`데이터 타입`
```
interface Trade {
  price: number;
  volume: number;
  timestamp: number;
  side: "ask" | "bid";
}

interface TradeHistory {
  type: "tradeHistory";
  data: Trade[]
}
```
**호가창**

호가창에는 15단계 레벨의 가격대와 매물 정보를 업비트 API에서 제공해준다.

이 데이터로 호가창을 만들 수 있지만, 실시간으로 체결되는 가격을 표시하기 위해서는 tradeHistory로 가장 최근 체결된 가격 정보로 표시를 해줘야하고 호가창에서 각 가격대가 전일 대비 몇퍼센트 변화가 있는지 알기 위해서는 ticker 데이터를 받아와 openingPrice를 기준으로 얼마나 변했는지 구할 수 있다.

따라서 정리하면 호가창에 필요한 데이터는 다음과 같다.
- 호가창 데이터: 15레벨로 이루어진 가격대와 매물 사이즈
- 체결내역 데이터: 가장 최근 체결내역을 구독해 호가창에서 체결되는 가격에 효과 주기 (WebSocket 통신을 통해 받아온다.)
- ticker 데이터: 오늘을 기준으로 시작한 가격인 시가를 통해 호가창에 있는 가격대가 전일대비 얼마나 변동있는지 %로 표시 (REST API로 요청해서 시가만 참고하면 된다.)

호가창 데이터도 마찬가지로 초기 요청은 REST API를 통해 데이터를 받아오고, 이후 업데이트는 WebSocket을 통해 받아온다.

`데이터 타입`
```
interface Order {
  askPrice: number;
  bidPrice: number;
  askSize: number;
  bidSize: number;
}

interface OrderBook {
  type: "orderBook";
  data: Order[];
}
```

`ticker 데이터 타입`
```
interface TickerInfo {
  tradePrice: number;
  openingPrice: number;
  highPrice: number;
  lowPrice: number;
  change: "RISE" | "FALL" | "EVEN";
  changePrice: number;
  changeRate: number;
}

interface Ticker {
  type: "ticker";
  data: TickerInfo[];
}
```

따라서 `/api/coins/:market`으로 데이터를 요청하면 받게되는 응답 데이터 타입은 다음과 같다.

``` 
interface CoinDetailData {
 data: (Ticker | TradeHistory | OrderBook)[];
}
```