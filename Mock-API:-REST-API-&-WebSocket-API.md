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