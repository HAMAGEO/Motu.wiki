## 👻 Jotai란 무엇일까?
> Jotai는 일본어로 원자(atom)를 뜻한다. 모든 상태를 독립적인 atom 단위로 정의하고 각 atom을 useAtom 훅으로 사용하면서 간단하고 선언적인 상태 관리를 제공한다.

## ⚙️ Jotai 사용하기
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

- `useAtom`: read/write
- `useSetAtom`: write
- `useAtomValue`: read


**atom 내부에는 set 함수를 정의해야할까?**

`atom 정의 방식`
- 기본 값만 있는 경우: atom(defaultValue)
- 읽기 전용: atom(get => ...)
- 읽기+쓰기: atom(get => ..., (get, set, value) => ...)


1. 읽기 전용인 경우에는 `useAtom` 훅이 아닌 `useAtomValue`만 사용 가능하다.
    - 읽기 전용은 읽기 기능만 지원하기 때문에 상태를 변경하는 set 함수가 없다.
    - useAtomValue로 상태 값을 읽어오는 것만 가능하다.
2. 기본 값만 있는 경우에는 `useAtom` 훅을 사용할 수 있다.
    - atom 내부에 상태 값만 넣어두고 set 함수가 없지만 Jotai 내부에서는 기본 setter를 자동으로 제공한다. 
    - set을 지정하지 않으면 Jotai가 내부적으로 default set인 (get, set, newValue) => set(exampleAtom, newValue)을 자동으로 만들어준다.
3. 읽기+쓰기로 정의하면 `useAtom` 훅을 사용할 수 있고 이때 set 함수는 커스텀 set 함수이다.
    - atom 내부에 상태 변경 함수를 커스텀해서 작성했다면 useAtom 훅을 사용할 때 set 함수는 커스텀한 set 함수를 사용하게 된다.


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

## 💥 Jotai의 단점 어떻게 해결할 수 있을까?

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

### 어떻게 store처럼 관리할 수 있을까?

1️⃣ **폴더별 구조화**
``` 
atoms/
  user/
    atoms.ts     // atom 모음
    actions.ts   // 쓰기용 atom 모음
    selectors.ts // 파생 atom 모음
```

2️⃣ **스코프 컨테이너 도입**

Provider scope를 사용하면 서브트리마다 독립된 상태 컨테이너를 구성할 수 있다.
``` ts
const countAtom = atom(0);
```
- 기본적으로 다음과 같이 atom을 정의하면 글로벌 상태이다.
- 그러나 컴포넌트 트리마다 고립된 상태가 필요할 수 있다.

예를 들어 같은 컴포넌트를 여러 곳에서 사용하고, 해당 컴포넌트마다 독립된 상태가 필요한 경우가 있다.

- 기본 Jotai에서는 글로벌 상태로 컴포넌트들이 상태를 공유하게 된다.
- 이 문제를 해결하기 위해 스코프 분리가 필요하다.

``` ts
import { createScope } from 'jotai';

export const formScope = createScope();
```
```tsx
import { Provider } from 'jotai';
import { formScope } from './scopes';

<Provider scope={formScope}>
  <Form/>
</Provider>
```

``` ts
import { atom } from 'jotai';
import { formScope } from './scopes';

export const countAtom = atom(0, { scope: formScope });
```

> formScope를 사용하는 컴포넌트는 Provider로 감싸주게 되고, formScope에서 사용하게 될 상태는 어떤 scope에 속하는지 명시해준다.

Context API처럼 Provider로 상태를 분리하지만, atom을 통해 더 작은 단위로 상태를 나누고, 어떤 Provider에 상태가 속할지를 scope로 지정해서 상태를 모듈화한다.

Provider로 scope를 지정해 컴포넌트를 감싸주고, 사용할 상태에 scope를 지정해주게 되면 각 컴포넌트는 독립된 상태 컨테이너 공간을 제공 받게 된다. 

``` tsx
import { Provider } from 'jotai';
import { formScope } from './scope';
import { Form } from './components/Form';

function App() {
  return (
    <>
      <Provider scope={formScope}>
        <Form /> 
      </Provider>
      <Provider scope={formScope}>
        <Form /> 
      </Provider>
    </>
  );
}
```

> 위 코드에서도 Form 컴포넌트는 2가지이지만, 두 컴포넌트는 상태를 공유하지 않고 독립된 상태 공간을 갖게 된다.

3️⃣ **커스텀 훅으로 인터페이스 제공**
```ts
export const useUser = () => {
  const [user, setUser] = useAtom(userAtom);
  const login = useSetAtom(loginAtom);
  return { user, login };
};
```
> 커스텀 훅을 통해 store처럼 보이도록 만들어 관리할 수 있다.

### 2. atom 간 의존성이 많아질수록 흐름 추적이 어렵다.
> Jotai는 상태 변화가 명령형(set)과 선언형(atom)의 조합으로 사용되어 한 상태 변경이 어디까지 영향을 주는지 흐름이 눈에 잘 안 보이는 경우가 많다.

``` ts
const tokenAtom = atom('');
const userAtom = atom(async (get) => {
  const token = get(tokenAtom);
  return await fetchUser(token);
});
const isAdminAtom = atom((get) => get(userAtom).role === 'admin');
```
- tokenAtom을 set하면 userAtom도 재계산되고 isAdminAtom도 변경된다.
- 그러나 어디서 tokenAtom을 set하는지는 여러 곳에 흩어져 있을 수 있다.

### 어떻게 의존성 문제를 해결할 수 있을까?
- *Atom, *Selector, *Action 등으로 역할을 명확히 구분한다.
- 상태 범위를 Scope Provider를 사용해서 묶는다.
- jotai-devtools와 같은 비공식 플러그인을 사용해 DevTool을 도입한다.
- atom 조합을 단위 테스트로 검증하여 추적력을 확보한다.

**`*Atom`, `*Selector`, `*Action`으로 역할 구분하기**

**문제**
``` ts
export const userAtom = atom({ id: '', role: '', name: '' });
export const tokenAtom = atom('');

// loginAtom은 tokenAtom, userAtom 2가지를 변경
export const loginAtom = atom(null, async (get, set, loginInfo) => {
  const token = await loginApi(loginInfo);
  set(tokenAtom, token);

  const user = await fetchUser(token);
  set(userAtom, user);
});

// 파생 상태인 isAdminAtom은 user, token 둘 다 참조
export const isAdminAtom = atom((get) => {
  const user = get(userAtom);
  const token = get(tokenAtom);
  return token && user.role === 'admin';
});
```

- 상태, 액션, 파생 상태가 전부 같은 파일에 있다.
- 어떤게 원시 상태인지 어떤게 계산된 값인지 구분이 모호하다.
- loginAtom은 tokenAtom, userAtom 둘 다 수정한다.
- isAdminAtom은 userAtom, tokenAtom에 모두 의존하여, 의존 관계 파악이 어렵다.
- loginAtom이 어디까지 상태를 바꾸는지 알기 힘들어 테스트도 어렵다.

**개선**
> atom, selector, action으로 역할을 분리한다.

`user.atoms.ts`: 상태 정의
```ts
import { atom } from 'jotai';

export const tokenAtom = atom('');
export const userAtom = atom({ id: '', name: '', role: '' });
```

`user.selectors.ts`: 파생 상태
```ts
import { atom } from 'jotai';
import { tokenAtom, userAtom } from './user.atoms';

export const isAdminAtom = atom((get) => {
  return !!get(tokenAtom) && get(userAtom).role === 'admin';
});
```

`user.actions.ts`: 액션
``` ts
import { atom } from 'jotai';
import { tokenAtom, userAtom } from './user.atoms';

export const loginAtom = atom(null, async (get, set, loginInfo) => {
  const token = await loginApi(loginInfo);
  set(tokenAtom, token);

  const user = await fetchUser(token);
  set(userAtom, user);
});
```

> atom, selector, action으로 분리하게 되면 상태 변경은 action에서만 발생한다. 특정 상태가 언제/어디서 바뀌는지 action을 보면 된다.

**Jotai의 selector**
> Jotai는 공식적으로 selector라는 용어가 없다.
- atom(get => ...) 구조로 표현되고 읽기만 가능하다.
- Recoil에서는 selector가 공식적으로 있고 읽기, 쓰기가 가능하다.
- Jotai는 파생 상태를 사용할 때 atom(get => ...)으로 사용하지만, setter를 갖는 selector를 만드려면 atom(get, set)을 사용하면 된다.

> **selector를 읽기/쓰기 둘다 가능하게 하면 atom, selector, action으로 나누는 의미가 있을까?**
>
> atom, selector, action으로 나누어 action에서만 상태 변경이 일어나기에 흐름 추적을 쉽게 만들도록 설계한다. 그러나 파생 상태를 읽기만 아닌 쓰기도 가능하게 atom(get, set) 형태로 정의하게 되면 selector 부분에서도 상태 변경이 일어난다. Jotai에서 selector는 읽기 가능으로만 정의하도록 설계할 생각이다. 그 이유는 아래와 같다.
>
> 1. 쓰기 가능한 selector를 만들게 되면 추론하기 어렵다. 파생 값이 원본 atom을 변경하면 혼란스러워진다.
> 2. 상태 변경 위치가 분산되면 추적이 어려워진다. 특정 atom이 어디서 변경되는지 추적하기 위해 여러 파일을 확인해야한다.
 

> `Recoil`은 selector를 단순 계산용이 아닌 계산과 상태 수정이라는 양방향 흐름을 지원하는 구조로 설계했다. 그러나 `Jotai`는 단방향 상태 흐름을 기본으로 하기 때문에 관습적으로 selector의 역할이 읽기만 가능하도록 하는 것을 지향한다. 
>
> 파생 상태를 수정 가능한 구조로 설계하는 것은 Recoil이 더 간단하지만, 그만큼 상태 흐름이 복잡해질 위험이 존재하게 된다.

## 🔍 Jotai vs Recoil vs Zustand
- `Jotai`: atom 단위로 쪼개어 상태 관리
- `Recoil`: Flux에 가까운 명확한 상태 흐름 구조
- `Zustand`: store 단위로 상태와 액션을 함게 관리

### Recoil
> Recoil은 Flux 기반의 명시적 상태 흐름을 가지는 라이브러리다.
- 상태와 파생 상태가 명확히 분리된다.
- 상태 간 의존성이 명확하다.

**Jotai와 어떻게 다를까?**
- Recoil은 Flux 기반 상태 흐름을 가진다.
  - 컴포넌트는 atom을 읽고 setRecoilState로만 상태를 변경한다. 
  - Jotai는 Flux 기반이 아닌 React Hooks 기반 철학을 따르며, useAtom으로 읽고 쓰기가 다 가능하다.
- Recoil에서는 상태 간 관계를 selector가 명시적으로 보여준다.
  - selector를 정의하면 해당 selector가 어떤 상태를 사용하는지 알 수 있다.
  - Recoil Devtool에서도 의존성 트리가 시각적으로 보인다.
  - Jotai는 selector를 흉내낼 수 있으나 상태인지, 파생 상태인지 명확하게 드러나지는 않는다.

> `Recoil`은 atom, selector가 존재한다. selector는 특정 atom을 변경시키지만 selector 자체는 상태를 가지지 않고 set이 있다면 변경하는 역할만 한다. 따라서 상태 저장소는 항상 atom에만 존재한다. selector는 값을 계산하거나 atom을 업데이트하는 것이지 자신의 상태를 바꾸는 개념이 아니다.
>
> 반면 `Jotai`는 atom() 하나로 상태, 파생 상태, 상태 변경 액션을 다 넣을 수 있다. 그렇기 때문에 상태를 소유한 소유자와 상태 변강자가 동일한 단위에 존재하게 된다. 상태와 변경이 분리되어 있지 않다. 분리하기 위해서는 읽기 전용으로 만들어 export하고 상태 변경은 action을 통해서만 가능하도록 설계할 수 있다.

```
atoms.ts      →  countAtom (읽기 전용)
selectors.ts  →  derivedCountAtom (파생 상태)
actions.ts    →  setCountAtom, incrementAtom (변경만 담당)
```
이렇게 설계하게 되면 Flux 패턴으로 사용할 수 있다. 상태는 항상 action에서 바꾸고 개발자가 실수로 상태를 바꾸는 것도 막을 수 있다.

### Zustand
> Zustand는 store 기반 상태 관리 라이브러리다.
- 상태와 변경 로직인 액션이 한 곳에 있다.
- 컴포넌트에서 store 내부의 특정 상태만 구독해서 불필요한 리렌더링을 막을 수 있다.
- store 내부의 상태 변경 함수를 호출해 상태 변경을 하기 때문에 상태 변경을 코드에서 바로 추적할 수 있다.

**Jotai와 어떻게 다를까?**
- Zustand는 store 전체를 한 번에 선언하여, 상태와 변경 함수가 같은 위치에 있다.
  - 상태와 상태 변경 함수가 함께 있기 때문에 역할 분리가 되지 않아 코드 추적이 어렵고 테스트도 불편하다.
  - 상태가 복잡해질 수록 하나의 store가 거대해지고 store 안에서 어떤 상태가 어떤 상태를 바꾸는지 추적이 어려워진다.
  - 상태와 로직을 분리하기 위해서 상태 정의만 create로 하고 액션은 따로 추출할 수 있지만, 타입 추적이나 리렌더링 제어 등이 복잡해질 수 있다.
  - Jotai는 atom으로 상태를 읽기 전용, 쓰기 전용, 읽기+쓰기 전용으로 구성할 수 있기 때문에 상태와 상태 변경 함수 분리가 쉽다.
- 다른 스토어의 상태를 변경해야하거나 참조하게 된다면 store 간 의존성이 생기는 문제가 있다.
  - Jotai는 다른 atom을 참조하는 경우 직접 코드에 드러나기 때문에 의존성이 명시적이다.
  - Jotai는 내부적으로 순환 참조를 감지하여 실행 중 오류로 알려준다.
