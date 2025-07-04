## 🙂 Emotion은 무엇일까?
> `Emotion`은 CSS-in-JS 방식의 스타일링 라이브러리로, 자바스크립트 또는 타입스크립트 안에서 CSS를 작성하고 컴포넌트에 적용할 수 있게 해준다.

**주요 기능**
- styled API
- css 유틸 함수 (인라인 스타일처럼 사용)
- ThemeProvider, Global 스타일, keyframes
- 동적 스타일링, 조건부 스타일 지원

### ✨ Emotion을 사용하기로 결정한 이유
> 이전 프로젝트에서 styled-components와 Tailwind CSS를 사용했었다.

**styled-components**
- styled-components는 CSS-in-JS 라이브러리로 스타일 코드와 컴포넌트 코드를 분리해서 작성할 수 있는 점이 장점이었다.
- 런타임에 동작하기 때문에 동적인 스타일링이 가능하여 조건부 스타일링이나 props 기반 스타일을 적용하기 편리했다.
- SSR 환경에서 Hydration mismatch 문제가 발생하는 점과 더불어 번들 크기가 크고 런타임에 실행되어 렌더링이 느려진다는 단점이 있었다.

**Tailwind CSS**
- Tailwind CSS는 CSS-in-JS 라이브러리와 달리 className에 스타일을 작성해서 빠르게 디자인할 수 있다는 장점이 있었다.
- 많은 스타일이 추가되면 코드가 가로로 길어진다는 점과 세부적으로 스타일링하는 것이 필요하게 되면 복잡해진다는 점이 아쉬웠다.
- 동적 스타일링이 되지 않기 때문에 인라인 스타일을 통해 동적 스타일링을 적용해줘야 했다.

**Emotion을 선택한 이유**
- Emotion은 CSS-in-JS 라이브러리로 스타일 코드와 컴포넌트 분리가 가능하다.
- styled-components와 마찬가지로 동적인 스타일링이 가능하고, 정적인 스타일은 컴파일 타임에 생성되게 최적화가 가능하다.
- 타입스크립트 기반의 정확한 타입 추론이 가능하다.
- 스타일 캐시의 경우 styled-components는 컴포넌트 단위로 캐시하지만, Emotion은 스타일 자체로 캐시하기 때문에 캐시 성능이 뛰어나다.

### Emotion이 등장한 이유
- 기존 CSS/SASS의 한계
  - 클래스 중복이나 전역 오염
  - 컴포넌트 간 스타일 의존성
  - 조건부, 동적 스타일이 어려움
- 기존 CSS-in-JS 한계
  - styled-components의 느린 성능과 무거운 번들

> Emotion은 더 가볍고 빠르며, 유연하고 타입스크립트 친화적인 CSS-in-JS를 목표로 등장했다.

### Emotion의 스타일 캐싱
> 동일한 스타일이 여러 번 생성되지 않도록 해시 기반 className을 캐싱하고 재사용한다.

``` tsx
const Button = styled.button`
  background: blue;
`
```

```ts
.cache.insert('.css-abc123', 'background: blue;')
```

- Button의 `background: blue` 스타일을 해시하여 css-abc123이라는 className을 만든다.
- 해당 className을 기준으로 스타일이 삽입되었는지 확인한다.
- 전체 스타일 블록 단위로 해시(className)를 생성하고 캐싱하기 때문에, 스타일이 조금이라도 다르면 다른 className으로 생성된다.


> Emotion은 내부적으로 캐시 인스턴스를 관리하고 해당 캐시는 JS 메모리 내에 존재한다. 각 CSS 조각은 해시값인 className을 키로 저장된다. 

☑️ **캐시를 잘 활용하기 위해서 스타일 중복을 명시적으로 분리하면 좋다. 중복되는 스타일을 css 변수로 분리하고 재사용하면 캐시를 잘 활용할 수 있다.**

## ⚙️ Emotion 사용하기
``` bash
yarn add @emotion/react @emotion/styled
yarn add -D @types/react
```

**성능 최적화 작업에 쓰일 Babel 플러그인 설치**
```bash
yarn add -D @emotion/babel-plugin
```
`babel.config.js`
```jsonc
{
  "plugins": [@emotion]
}
```

### 1. Emotion으로 스타일링하기
```
Button/
  Button.tsx
  Button.styles.ts
```
컴포넌트 코드와 컴포넌트 스타일 코드를 분리하여 작성하는 구조다.

`button.styles.ts`
```tsx
import styled from '@emotion/styled'

export const Wrapper = styled.button`
  padding: 10px;
  background: coral;
`
```

`Button.tsx`
``` tsx
import * as Button from './Button.styles'

export function Button({ children }) {
  return <Button.Wrapper>{children}</Button.Wrapper>
}
```

### 2. 동적 스타일링

``` tsx
const Button = styled.button<{ primary?: boolean }>`
  background-color: ${(props) => (props.primary ? 'blue' : 'gray')};
`
```
- props에 따라 CSS가 동적으로 결정된다.
- 조건부 스타일링, 테마 연동, 상태 기반 표현이 가능하다.

## 🌀 Emotion의 동작 흐름
1. styled()나 css()를 호출한다.
2. 스타일을 JS 객체 또는 문자열로 해석한다.
3. 해시 기반 className을 생성한다. (ex. css-abc123)
4. `<style>` 태그를 동적으로 삽입한다.
5. DOM에 className을 적용해서 스타일을 적용한다.

> 이때 동일한 스타일은 캐시되어 중복 삽입을 방지한다.

**Emotion은 런타임에서 스타일을 처리한다.**

> **런타임에서 스타일을 처리한다는 것은?**
>
> 컴포넌트가 실행되고 렌더링되는 시점에서 자바스크립트 코드가 스타일을 생성하고 적용한다는 의미이다. 빌드(컴파일)할 때 스타일이 완성되어있는게 아니라 실행될 때 스타일이 해석되고 className과 style 태그가 만들어진다.

**Tailwind, Panda CSS는 어떻게 처리할까?**
> Tailwind, Panda CSS는 빌드 타임에 스타일을 적용한다.

- 미리 정의된 CSS 클래스를 사용하고, 정적 .css 파일이 미리 생성된다.
- 미리 생성하기 때문에 자바스크립트 코드를 실행해서 동적으로 스타일을 적용하는 것은 불가능하다.
- Tailwind, Panda CSS는 정적 스타일링 시스템으로, 이미 빌드 시점에 클래스가 생성된다.

정적 스타일링으로 런타임에 CSS를 생성하지 않으므로 JS 실행 비용이 존재하지 않지만, 복잡한 동적 표현이 어렵고 props 기반 조건부 스타일도 제한된다.

## 💅 Emotion이 styled-components보다 좋은 점

### 컴파일 타임 해석
> styled-components는 런타임 비용이 더 크고 번들 크기가 더 크다. 주로 런타임 기반 구조, 의존성 크기, 컴파일 타임 최적화 부족 때문이다.

Emotion은 Babel 플러그인으로 컴파일 타임에 스타일 해석이 가능하다. 그러나 styled-components는 무조건 런타임에 스타일을 해석한다.

### 번들 크기와 의존성
> srtyled-components는 기본 번들 크기가 10~15KB이지만, Emotion은 5~8KB이다. 또한 Emotion은 트리 쉐이킹 최적화가 styled-components보다 좋다.

Emotion은 보다 모듈화된 구조이고 필요한 기능만 import할 수 있어 트리 쉐이킹 효과가 크다.

### 캐시와 삽입 방식
> styled-components는 태그 단위로 해시되지만, Emotion은 스타일 단위로 세분화하여 캐싱한다. styled-components는 중복된 스타일의 일부만 처리하지만 Emotion은 정교하게 처리한다.

- styled-components는 컴포넌트 태그 단위로 해시한다. 컴포넌트마다 새 className을 가지고 중복도 컴포넌트 단위로 확인한다.
- Emotion은 스타일 문자열 단위로 해시한다. 스타일 문자열이 같으면 재사용한다.

``` tsx
const Button = styled.button`
  color: red;
`

const Title = styled.h1`
  color: red;
`
```

- styled-components는 Button, Title이 각각 다른 컴포넌트 이름이기 때문에 똑같은 스타일이라도 서로 다른 해시(className)로 처리된다. 
- Emotion은 두 스타일의 문자열이 완전히 동일하면 내부적으로 같은 해시값을 부여하고 재사용한다. 스타일 내용을 기준으로 해시/캐싱하기 때문에 중복 제거가 더 정밀하다.

### 타입 추론
> Emotion은 처음부터 타입스크립트로 개발된 라이브러리이며, 내부 타입 구조가 정교하게 설계되어 props 기반 스타일 추론이 뛰어나다.

- styled-components는 자바스크립트로 개발되고 타입 정의는 따로 @types/styled-components에서 제공된다.
  - 타입스크립트와 자바스크립트 사이의 동기화가 느리고 완전하지 않다.
  - `styled(Component)<Props>()` 같은 제네릭 추론에 약하다.
- Emotion은 처음부터 타입스크립트로 작성되었다.
  - 라이브러리의 모든 styled, css, ThemeProvider, jsx 등이 타입스크립트 기반 추론으로 작동한다.
  - 타입스크립트 컴파일러가 Emotion 코드 내부까지 직접 타입을 추적할 수 있기 때문에 정확한 추론이 가능하다.

## 🧤 Emotion 성능 최적화하기
> 자바스크립트를 실행할 때 styled(), css()가 해석되기 때문에 성능 문제가 발생할 수 있다.

### 플러그인으로 컴파일 타임 최적화

- 스타일을 미리 추출하고 className을 미리 생성한다.
- 런타임 비용을 줄이고 `<style>` 삽입도 간소화한다.
- Emotion을 정적 CSS처럼 사용 가능하게 변환해준다.

> 플러그인을 통해 미리 생성된 className을 사용하고 번들 사이즈도 줄어 렌더링 속도가 빨라진다. 가능한 정적인 부분만 빌드 시점에 스타일로 변환해주기 때문에, 동적 스타일링이 필요한 부분은 런타임에 실행할 수 있다.

**extractStatic: true 설정하기**

``` bash
yarn add -D vite-plugin-babel
```
`vite.config.ts`
``` ts
import { defineConfig } from 'vite'
import babel from 'vite-plugin-babel'

export default defineConfig({
  plugins: [
    babel({
      babelConfig: {
        plugins: [['@emotion', { sourceMap: true, extractStatic: true }]],
      },
    }),
  ],
})
```

- `extractStatic: true`로 설정하여 가능한 정적 스타일을 별도 CSS로 추출하도록 한다.
- 정적인 스타일은 추출 가능하고, 동적인 것은 런타임에 남아 실행된다.

**css 추출하기**
``` bash
yarn add -D vite-plugin-emotion-css
```
Emotion + Vite에서 정적 CSS 파일이 추출 가능한 실험적 플러그인이다.

`vite.config.ts`
```ts

export default defineConfig({
  plugins: [
    react(),
    emotion({
      // output: 'dist/emotion.css'
    }),
  ],
})
```
- 이 플러그인은 정적 스타일만 추출한다.
- 추출한 결과물은 기본적으로 dist/emotion.css로 생성되고, 이 css 파일을 index.html에 연결해줘야 한다.

**동작 흐름**

1. Babel 플러그인 실행 
2. 스타일 템플릿 리터럴 내부 분석
3. props, 함수 호출 등 정적으로 평가 불가능한 부분은 런타임에 남김
4. 나머지는 className + CSS로 변환하여 미리 추출

정적인 스타일은 css 파일로 미리 추출하고, 런타임 시 Emotion의 캐시가 정적인 스타일을 자동으로 회피한다.
> vite-plugin-emotion-css는 Emotion의 내부 캐시 코드에 패치를 걸어서 추출된 정적 스타일에 대해서는 이미 캐시에 존재한다고 자동 처리한다.