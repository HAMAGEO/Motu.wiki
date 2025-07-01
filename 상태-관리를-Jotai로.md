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

## Jotai의 단점 어떻게 해결할 수 있을까?

### 1. store 단위 관리가 어렵다.
> Jotai는 상태를 조각 단위로 정의하기 때문에 기능별로 묶거나 모듈화, 스토어 관리 단위가 느슨하다.
**zustand**
``` ts
const useUserStore = create((set) => ({
  user: { id: '', name: '' },
  login: (user) => set({ user })
}));
```

> zustand에서는 상태와 상태 변경 함수가 한 군데 있다.

**jotai**
``` ts
const userAtom = atom({ id: '', name: '' });
const isLoggedInAtom = atom((get) => !!get(userAtom).id);
const loginAtom = atom(null, (get, set, user) => set(userAtom, user));
```

> Jotai에서는 상태, 파생 상태, 액션이 흩어져있고 하나의 스토어처럼 보이지 않는다.

**어떻게 store처럼 관리할 수 있을까?**

1. 폴더별 구조화
``` 
atoms/
  user/
    state.ts     // atom 모음
    actions.ts   // 쓰기용 atom 모음
    selectors.ts // 파생 atom 모음
```

2. 스코프 컨테이너 도입

Provider scope를 사용하면 서브트리마다 독립된 상태 컨테이너를 구성할 수 있다.

3. 커스텀 훅으로 인터페이스 제공
```ts
export const useUser = () => {
  const [user, setUser] = useAtom(userAtom);
  const login = useSetAtom(loginAtom);
  return { user, login };
};
```