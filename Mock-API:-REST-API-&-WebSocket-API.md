## MSW 사용하기

### 설치 및 세팅

``` bash
yarn
```

### Storybook에서 사용하기
``` bash
yarn add msw-storybook-addon
```

**preview.tsx 파일 수정하기**
``` tsx
import { initialize, mswDecorator } from 'msw-storybook-addon';

initialize();

const preview = {
  parameters: {
    ...
  },
  decorators: [mswDecorator]
};
```