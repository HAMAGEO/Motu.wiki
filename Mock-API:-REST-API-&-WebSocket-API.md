## MSW 사용하기

### MSW란?

### 설치 및 세팅

``` bash
yarn add msw@1.3.1
```
현재 v2까지 나왔지만, v2보다 v1이 Storybook이나 테스트 시 더 안정적이기 때문에 v1을 설치했다.

**서비스 워커 파일 생성**
``` bash
npx msw init public/ --save
```
실제 브라우저에서 사용하는 mockServiceWorker.js를 public 폴더에 생성한다.

**MSW 핸들러 작성**
``` ts
export const coinHandlers = [
  rest.get("/api/coins", (_, res, ctx) => {
    return res(
      ctx.status(200),
      ctx.json(데이터)
    );
  }),
];
```
테스트할 api 엔드포인트를 작성하고, 상태 코드와 데이터를 넣을 수 있다.

**browser.ts**

``` ts
import { setupWorker } from "msw";
import { coinHandlers } from "./handlers/coins";

export const worker = setupWorker(...coinHandlers);
```
위에서 만든 핸들러를 등록하기 위해 setupWorker에 넣어준다.

**MSW 작동**

`main.tsx`
```
if (import.meta.env.DEV) {
  const { worker } = await import("./mocks/browser");
  worker.start();
}
```
main.tsx 파일에 개발 환경에서 MSW가 작동될 수 있도록 코드를 작성한다.


### Storybook에서 사용하기
``` bash
yarn add msw-storybook-addon@1.10.0
```

**.storybook/main.ts 파일 수정**
``` ts
const config = {
  addons: [
    ...,
    "msw-storybook-addon"
  ]
}
```

**.storybook/preview.tsx 파일 수정**
``` tsx
import { initialize, mswDecorator } from "msw-storybook-addon";

if (typeof global.process === "undefined") {
  worker.start(); 
}

initialize();

const preview = {
  parameters: {
    ...,
    msw: {
      handlers: coinHandlers
    },
  },
  decorators: [mswDecorator]
};
```

## 💥 한계
로컬 환경에서는 MSW, WebSocket 서버를 띄우기 때문에 문제 없이 Storybook에서 API를 통해 받아온 데이터를 확인할 수 있다. 그러나 Storybook을 배포하게 되면, Storybook은 정적 배포되었기 때문에 Mock API는 동작하지 않는다. 
- MSW는 Storybook 배포 시 mockServiceWorker.js를 포함해서 배포하면 동작할 수 있다.
- WebSocket API의 경우 해당 서버를 별도로 배포해야 동작 가능하다.
  - 그러나 추후 Mock API가 아닌 실제 배포된 API 서버와 통신하게 되므로 배포된 Storybook에서 문제가 없을거라 생각된다.