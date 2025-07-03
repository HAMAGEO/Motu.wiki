## 🙂 Emotion은 무엇일까?
> `Emotion`은 CSS-in-JS 방식의 스타일링 라이브러리로, 자바스크립트 또는 타입스크립트 안에서 CSS를 작성하고 컴포넌트에 적용할 수 있게 해준다.

**주요 기능**
- styled API
- css 유틸 함수 (인라인 스타일처럼 사용)
- ThemeProvider, Global 스타일, keyframes
- 동적 스타일링, 조건부 스타일 지원

### Emotion이 등장한 이유
- 기존 CSS/SASS의 한계
  - 클래스 중복이나 전역 오염
  - 컴포넌트 간 스타일 의존성
  - 조건부, 동적 스타일이 어려움
- 기존 CSS-in-JS 한계
  - styled-components의 느린 성능과 무거운 번들

> Emotion은 더 가볍고 빠르며, 유연하고 타입스크립트 친화적인 CSS-in-JS를 목표로 등장했다.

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

## 🧤 Emotion 성능 최적화하기 

### Emotion의 동작 흐름
1. styled()나 css()를 호출한다.
2. 스타일을 JS 객체 또는 문자열로 해석한다.
3. 해시 기반 className을 생성한다. (ex. css-abc123)
4. `<style>` 태그를 동적으로 삽입한다.
5. DOM에 className을 적용해서 스타일을 적용한다.

> 이때 동일한 스타일은 캐시되어 중복 삽입을 방지한다.

**Emotion은 런타임에서 스타일을 처리한다.**

> **런타임에서 스타일을 처리한다는 것은?**
>
>