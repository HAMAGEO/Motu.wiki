## 👻 Jotai란 무엇일까?
> Jotai는 일본어로 원자(atom)를 뜻한다. 모든 상태를 독립적인 atom 단위로 정의하고 각 atom을 useAtom 훅으로 사용하면서 간단하고 선언적인 상태 관리를 제공한다.

## Jotai 사용하기
### 설치
``` bash
yarn add jotai
```

### 단일 상태 사용

``` ts
import { atom } from 'jotai';

export const countAtom = atom(0);
```

``` tsx
import { useAtom } from 'jotai';
import { countAtom } from './atoms';

export function Counter() {
  const [count, setCount] = useAtom(countAtom);

  return (
    <>
      <h1>{count}</h1>
      <button onClick={() => setCount((c) => c + 1)}>+1</button>
    </>
  );
}
```

> useAtom(atom)만으로 읽고 쓰기가 가능하다.

### 파생 상태
``` ts
export const doubleAtom = atom((get) => get(countAtom)*2);
```
```tsx
const DoubleValue = () => {
  const [double] = useAtom(doubleAtom);
  return <p>{double}</p>;
}
```

## Zustand와 다른 점은 무엇일까?