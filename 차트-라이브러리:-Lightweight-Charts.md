## 🪶 Lightweight Charts란 무엇일까?
TradingView의 Lightweight Charts 라이브러리는 Canvas 기반으로 구현되어 번들 크기가 작고 대량 데이터도 부드럽게 렌더링한다.

**설치**
``` bash
yarn add lightweight-charts
```

### 주요 기능

구분 | 기능 설명 | 관련 API/옵션
:-:|:-:|:-:
차트 타입|캔들스틱/바/라인/에어리어/베이스라인 등 기본 타입 제공|addCandlestickSeries()
히스토그램|거래량 등 막대형 차트|addHistogramSeries()
오버레이|여러 시리즈 겹치기(가격+지표)|여러 series 등록 후 resize·setData
다중 페인|독립 축을 가진 멀티/패널 레이아웃|v5부터 split() API 지원
커스텀 시리즈|플러그인 형태로 새로운 시리즈 타입 개발 가능|Series Plugin API
툴팁, 크로스헤어|교차선, 툴팁, 마우스 휠 줌, 스케일링 옵션|crosshair, timeScale
마커/가격선|특정 이벤트 지점 표시, 수평선 등|series.setMarkers(), chart.addPriceLine()
레이아웃, 테마|배경·격자·텍스트 색상, 라이트/다크 모드|chart.applyOptions({ layout…, grid… })
반응형, 터치 최적화|모바일 터치, 휠 확대/축소, 드래그 지원|기본 내장

## 사용 방법

### 기본 차트 만들기
``` tsx
export default function ChartBase() {
  const ref = useRef<HTMLDivElement>(null);
  const chartRef = useRef<IChartApi>();
  const candleRef = useRef<ISeriesApi<"CandleStick">>();
  const volumeRef = useRef<ISeriesApi<"Histogram">>();
  const maRef = useRef<ISeriesApi<"Line">>();

  useEffect(() => {
    if (!ref.current) return;

    // 1. 차트 생성
    // createChart: Canvas 기반 차트를 만들어주고 IChartApi 객체를 반환
    const chart = createChart(ref.current, {
      width: ref.current.clientWidth,
      height: 400,
      layout: { backgroundColor: "#fff", textColor: "#000" },
      grid: { vertLines: { color: "#eee" }, horzLines: { color: "#eee" } },
      rightPriceScale: { borderColor: "#ccc" },
      timeScale: { borderColor: "#ccc", timeVisible: true }
    });
    chartRef.current = chart;

    // 2. 캔들 시리즈
    // addCandllestickSeries: 캔들스틱 차트용 시리즈 추가
    // setData: 과거 데이터 세팅
    const candleSeries = chart.addCandlestickSeries({
      upColor: "", downColor: "", wickVisible: true
    });
    candleSeries.setData(candles);
    candleRef.current = candleSeries;

    // 3. 거래량(히스토그램)
    // priceFormat: { type: "volume" }: 거래량 전용 포맷
    if (volumes) {
      const hist = chart.addHistogramSeries({
        priceFormat: { type: "volume" },
        priceScaledId: "", // 메인 축 공유
        scaleMargins: { top: 0.8, bottom: 0 },
      });
      hist.setData(volumes);
      volumeRef.current = hist;
    }

    // 4. 이동평균선
    // addLineSeries: 선 차트용 시리즈 추가
    // maRef: 보관하여 나중에 maRef.current.update로 실시간 업데이트 가능
    if (maData) {
      const line = chart.addLineSeries({ lineWidth: 2 });
      line.setData(maData);
      maRef.current = line;
    }

    // 5. 리사이즈 대응
    const handleResize = () => {
      chart.applyOptions({ width: ref.current!.clientWidth });
    }; 
    window.addEventListener("resize", handleResize);

    return () => {
      window.removeEventListener("resize", handleResize);
      chart.remove();
    }
  }, [candles, volumes, maData]);

  return <div ref={ref} style={{ width: "100%" }} />
};
```

### 다중 페인 적용
> 페인이란 영역을 의미하고, 하나의 차트 안에 여러 페인을 만들 수 있다. 상단 영역은 캔들스틱 차트, 하단 영역에는 거래량 차트를 배치할 수 있는 것이다.

``` tsx
export default function MultiPaneChart({ candles, volumes }) {
  const ref = useRef<HTMLDivElement>(null);
  useEffect(() => {
    if (!ref.current) return;
    const chart = createChart(ref.current, { width: ref.current.clientWidth, height: 500 });

    // 상단 페인: 캔들스틱 차트
    const pane1 = chart.split(0.7);
    const cs = pane1.addCandlestickSeries();
    cs.setData(candles);

    // 하단 페인: 거래량
    const pane2 = chart.split(0.3);
    const vs = pane2.addHistogramSeries({ priceFormat: { type: "volume" } });
    vs.setData(volumes);

    return () => chart.remove();
  }, [candles, volumes]);
  return <div ref={ref} style={{ width: "100%" }}>
};
```
### 영역 나누고 캔들 차트와 이동평균선 합치기
기본 차트 만들기는 모든 것을 합쳐서 만드는 것이고, 다중 페인은 영역을 나눠 그리는 방식이었다.

> 차트를 두 영역으로 나누되, 상단은 캔들스틱 차트와 이동평균선을 합치고 아래 영역에는 거래량을 보여주는 차트를 만들 수도 있다.

``` tsx
export default function CombinedPaneChart({ candles, volumes, maData }: Props) {
  const ref = useRef<HTMLDivElement>(null);
  const chartRef = useRef<IChartApi>();
  const mainSeriesRef = useRef<ISeriesApi<"Candlestick">>();
  const maRef = useRef<ISeriesApi<"Line">>();
  const volumeRef = useRef<ISeriesApi<"Histogram">>();

  useEffect(() => {
    if (!ref.current) return;

    // 1. 차트 컨테이너 생성 
    const chart = createChart(ref.current, { width: ref.current.clientWidth, height: 500 });
    chartRef.current = chart;

    // 2. 상단 페인: 70% 영역
    const pane1 = chart.split(0.7);
    const candleSeries = pane1.addCandlestickSeries({
      upColor: "#26a69a", downColor: "#ef5350", wickVisible: true
    });
    candleSeries.setData(candles);
    mainSeriesRef.current = candleSeries;

    // 3. MA(이동평균선)를 겹쳐 그리기
    if (maData) {
      const maSeries = pane1.addLineSeries({ lineWidth: 2 });
      maSeries.setData(maData);
      maRef.current = maSeries;
    }

    // 4. 하단 페인: 30% 영역
    const pane2 = chart.split(0.3);
    const volSeries = pane2.addHistogramSeries({
      priceFormat: { type: "volume" },
      priceScaleId: "",
      scaleMargins: { top: 0.1, bottom: 0 }
    });
    volSeries.setData(volumes);
    volumeRef.current = volSeries;

    // 5. 리사이즈 대응
    const handleResize = () => {
      chart.applyOptions({ width: ref.current!.clientWidth });
    };
    window.addEventListener("resize", handleResize);

    return () => {
      window.removeEventListener("resize", handleResize);
      chart.remove();
    };
  }, [candles, volumes, maData]);

  return <div ref={ref} style={{ width: "100%" }} />;
}
```

## 데이터

### 캔들스틱 차트 데이터

```ts
interface Candle extends CandlestickData {
  time: UTCTimestamp;
  open: number;  // 시가
  high: number;  // 고가
  low: number;   // 저가
  close: number; // 종가
}
```

### 거래량 데이터
``` ts
interface Volume extends HistogramData {
  time: UTCTimestamp;
  value: number; // 거래량
}
```

## 이동평균선 구현하기
> `이동평균`에서 이동은 날짜의 창이 한 칸씩 옆으로 움직인다는 뜻이다. 평균은 그 창에 있는 숫자들의 합을 개수로 나눈 값이다. 즉, n일 동안의 평균을 계속해서 계산하는 방법이다.

``` ts
interface MAData {
  time: UTCTimestamp;
  value: number; // 이동평균 값
}
```

예를 들어, 3일 이동 평균을 구한다면 5일동안 종가가 주어져있다고 가정한다. 3일 이동 평균이기에 1, 2번째 날은 3일 치의 데이터가 없으므로 넘어가고, 3일차부터 3일 이동 평균을 구할 수 있다.
- 3일차의 이동 평균: 1, 2, 3일의 데이터를 평균낸 값
- 4일차의 이동 평균: 2, 3, 4일의 데이터를 평균낸 값
- 5일차의 이동 평균: 3, 4, 5일의 데이터를 평균낸 값

이동평균은 데이터가 오르락내리락할 때 단기적인 등락을 줄여, 전반적인 추세를 한 눈에 보기 위해 사용한다.

1. `종가`를 담은 배열을 가져온다.
2. 해당 종가 배열을 통해 n일 이동평균 값을 구하기 위해 특정 날짜로부터 앞으로 가서 n일차까지의 종가를 계산해 평균을 계산한다.
3. 계산한 이동평균 값 배열을 setData로 넘겨준다.

``` ts
const maSeries = chart.addLineSeries({ lineWidth: 2 });
maSeries.setData(maData);
```

## 사용자와의 상호작용
### 1. 차트 스크롤
``` ts
chart.applyOptions({
  timeScale: {
    rightOffset: 1, // 차트가 최신 데이터에 고정되지 않도록 허용
    lockVisibleTimeRangeOnResize: true, // 마우스 드래그 활성화 여부
    visible: true, // 스크롤바 보이기/숨기기
  }
});
```

### 2. 차트 확대/축소
``` ts
chart.applyOptions({
  timeScale: {
    barSpacing: 10, // 바 너비 조절
    minBarSpacing: 2,
    maxBarSpacing: 50,
  }
});

chart.timeScale().fitContent(); // 특정 시간 범위만큼 보이도록 자동 맞춤
```

### 3. 마커 기능
**Markers: 도형**
``` ts
series.setMarker([
  {
    time: UTCTimestamp,
    position: "belowBar" // 마커 위치: "aboveBar"(캔들 위) | "belowBar"(캔들 아래) | "inBar"(캔들 안) 
    color: "blue",
    shape: "arrowUp", // "circle" | "square" | "arrowUp" | "arrowDown"
    text: "BUY" // 마커 옆 표시할 라벨
  }
]);
```

**Price Lines: 수평선**
``` ts
chart.addPriceLine({
  price: currentPrice,
  color: "orange",
  lineWidth: 1,
  lineStyle: 2, // 0 = solid, 1 = Dashed, 2 = Dotted
  axisLabelVisible: true,
  title: "현재가"
});
```