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
};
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
};
```

> 파생 상태 또한 읽기와 쓰기가 동시에 가능하다.

``` ts
export const doubleAtom = atom(
  (get) => get(countAtom)*2,
  (get, set, newValue) => set(countAtom, newValue/2)
);
```

```tsx
const DoubleEditor = () => {
  const [double, setDouble] = useAtom(doubleAtom);
  return <input value={double} onChange={(e) => setDouble(+e.target.value)} />;
};
```

### 비동기 상태
``` ts
export const userAtom = atom(async () => {
  const res = await fetch('/api/user');
  return await res.json();
});
```

``` tsx
function userInfo() {
  const [user] = userAtom(userAtom);
  return <div>{user.name}</div>;
};
```

> 비동기 atom은 Suspense를 기본으로 활용 가능하다.

### Jotai의 장점
- 2KB의 크기로, 매우 가볍고 간단하다.
- atom(get => ...)을 사용해 선언형으로 파생 상태를 관리한다.
- API 요청도 atom으로 관리 가능하도록 비동기 상태를 지원한다.
- atom 별로 구독되어 리렌더링이 최적화된다.
- 상태를 조합하고 전달하는 React 방식을 그대로 유지한다.

### Jotai 단점
- 공식 시각화 도구가 없어 디버깅이 어렵다.
- atom 간의 의존성이 많아지면 복잡해져서 상태 흐름 추적이 어렵다.
- store 단위 관리가 불편할 수 있다.

## 