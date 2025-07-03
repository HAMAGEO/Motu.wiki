## 🏘️ Tanstack Router는 무엇일까?
> `Tanstack Router`는 라우팅 라이브러리로, 타입스크립트 기반, 데이터 중심, Tanstack Query에 친화적이다.

### ✨ Tanstack Router를 도입하기로 결정한 이유
> 이전 프로젝트에서 React Router를 썼었고 Tanstack Router의 존재만 알고 있었다.
- 이전 프로젝트에서 제대로 구현하지 못한 로직이 쿼리스트링의 유효성을 검증하는 로직이었다.
  - 생각해야 할 케이스가 많았고, 쿼리스트링을 검증하는 로직을 작성하려하니 고려해야하는 케이스도 많고 코드가 간결하지 않은 느낌이었다.
  - Tanstack Router는 zod와 함께 사용하며 쿼리스트링의 유효성을 검증하기 편리하다. 
- 데이터 prefetch가 가능하고 Tanstack Query를 사용하기에 결합해서 사용하기 쉽다.

**왜 등장했을까?**

기존에는 `react-router-dom`을 라우팅 라이브러리로 가장 많이 사용하고 있었다. react-router-dom의 한계를 보완하기 위해 등장했다.

`react-router-dom`의 한계
- useParams()를 사용하게 되면 string | undefined로 타입 추론하는 문제가 있다.
- 쿼리스트링을 검증하는 것이 어렵다. 파라미터에 대해 문자열로 수동 처리를 정밀하게 해야한다.
- Tanstack Query에서 사용할 수 있는 prefetch, fetchQuery, 캐시 등과 통합이 되지 않는다.
- <Route> 기반이라 조건부 조합이나 테스트, 분리 등이 어렵다.
- Suspense를 이용해서 지연 로딩을 구현할 수 있으나, fetch는 직접 처리해야한다.

이러한 react-router-dom의 한계를 극복하기 위해 Tanstack Router는 다음을 목표로 한다.
- 완전한 타입 안전성을 보장한다.
- Tanstack Query와 통합된 데이터 중심 라우팅을 제공한다.
- 라우트 구조를 JS 코드로 구성해 유연한 라우트 트리 조립을 가능하게 한다.
- loader, prefetch, deffered data, error boundary 등을 지원한다.
- zod 등과 통합하여 query param/schema 검증을 가능하게 한다.

### Tanstack Router 사용법

``` bash
yarn add @tanstack/react-router
```
**디렉토리 구조**
```
src/
  routes/
    root.tsx
    index.tsx
    post.tsx
  App.tsx
  main.tsx
```

> 디렉토리 구조의 일반적인 구조는 `routes` 폴더에 root, index를 정의하고 라우트 별로 폴더를 나누는 방식을 통해 파일을 정리할 수 있다. 예를 들어 post 라우트가 있다면 post 폴더를 만들어서 post 경로의 파일과 post 하위 경로 파일을 보관할 수 있다. 컴포넌트가 아닌 라우트 단위로 분리하는 것이다.

**기본 루트 구성**

`root.tsx`
``` tsx
import { createRootRoute } from '@tanstack/react-router'

export const rootRoute = createRootRoute({
  component: () => <div><Outlet /></div>,
})
```

**페이지 라우트 구성**

`index.tsx`
``` tsx
import { createRoute } from '@tanstack/react-router'
import { rootRoute } from './root'

export const indexRoute = createRoute({
  getParentRoute: () => rootRoute,
  path: '/',
  component: () => <h1>홈</h1>,
})
```
> indexRoute는 루트 경로에 해당하는 라우트이다.

`post.tsx`
``` tsx
import { createRoute } from '@tanstack/react-router'
import { rootRoute } from './root'
import { z } from 'zod'

export const postRoute = createRoute({
  getParentRoute: () => rootRoute,
  path: 'post/$postId',
  component: () => {
    const { postId } = useParams({ from: postRoute.id }) 
    return <div>Post ID: {postId}</div>
  },
  validateSearch: z.object({
    sortBy: z.enum(['asc', 'desc']).optional()
  }),
})
```

**라우터 생성 및 등록**

`App.tsx`
``` tsx
import { createRouter, RouterProvider } from '@tanstack/react-router'
import { rootRoute } from './routes/root'
import { indexRoute } from './routes/index'
import { postRoute } from './routes/post'

const routeTree = rootRoute.addChildren([
  indexRoute,
  postRoute,
])

const router = createRouter({ routeTree })

export function App() {
  return <RouterProvider router={router} />
}
```

- Tanstack Router는 트리 구조로 라우트를 구성한다.
- routeRoute는 항상 최상위이고 모든 라우트는 명시적으로 부모를 가진다.
- 각 route에서 `getParentRoute()`를 통해 어느 부모 밑에 속하는지 명시해줘야 한다.
  - `getParentRoute()`를 통해 중첩 라우팅 구조를 명확히 나타낸다.
  - 라우트 간 계층적 context 전달, layout 구조가 가능하다.
  - 타입 추론이 부모로부터 전달되므로 컴파일 타임 타입 안전성을 높인다.

## 📁 Tanstack Router 구성하는 방식

### 1. Flat: 단일 파일 방식
```
src/
└── routes/
    ├── homeRoute.ts
    ├── postRoute.ts
    ├── postDetailRoute.ts
    └── userRoute.ts
```
- 파일 위치가 단순하고 명확하여 작은 앱에서 빠르게 시작 가능하다.
- 라우트 수가 많아지면 중첩 구조 파악이 어려워진다.
- 폴더 구조가 라우트 트리와 분리되고, 관련 라우트끼리 묶기 어렵다.

### 2. 폴더별 그룹화
```
src/
└── routes/
    ├── root/
    │   └── route.ts
    ├── home/
    │   └── route.ts
    ├── post/
    │   ├── route.ts    
    │   ├── detailRoute.ts   
    │   └── editRoute.ts 
```

- 라우트 그룹을 폴더로 나누고, 해당 경로의 기본 엔트리 라우트를 만든다.
- 중첩 구조인 경우 해당하는 라우트 그룹 폴더에 추가한다.
- 중첩 구조/계층이 폴더 구조로 명확하게 나타나고, 라우트 트리 파악이 쉽다.
- 너무 깊어지게 되면 import path가 복잡해지고, 작은 앱에서는 오버엔지니어링이 될 수 있다.

## 👀 react-router-dom과 무엇이 다를까?

### 1. 라우트 선언 방식 

**React Router**
``` ts
<Routes>
  <Route path="/" element={<Home />} />
  <Route path="/post/:id" element={<Post />} />
</Routes>
```
JSX 기반으로 직관적이다. 그러나 조건 분기, 배열 조립, 재사용이 어렵다.

**Tanstack Router**
``` ts
const postRoute = createRoute({
  getParentRoute: () => rootRoute,
  path: 'post/$postId',
  component: PostPage,
})
```
JS 객체 기반으로 조건부 조립, 플러그인 삽입, 트리 구성이 유리하다. 구조적이고 확장 가능하다.

### 2. 타입 안전성
**React Router**
```tsx
const { id } = useParams();
```
useParams()를 사용하면 id를 string | undefined로 추론한다. 오타나 실수가 있어도 컴파일 타임에 잡히지 않는다.

**Tanstack Router**
```tsx
const { postId } = useParams({ from: postRoute.id }); 
```
postRoute에서 정의한 $postId가 정확히 연결되어 타입 추론을 자동으로 해준다.

### 3. 쿼리스트링 검증

**React Router**
```ts
const searchParams = new URLSearchParams(location.search);
const page = parseInt(searchParams.get('page') ?? '1');
```

문자열 파싱을 수동으로 하고, 타입 검증이나 기본값 처리를 모두 개발자가 직접해야한다.

**Tanstack Router**
``` ts
validateSearch: z.object({
  page: z.coerce.number().min(1).default(1),
  sort: z.enum(['asc', 'desc']).optional(),
})

const { page, sort } = useSearch({ from: someRoute.id });
```

zod 기반으로 타입 추론과 유효성 검증 그리고 기본값 처리까지 한 줄에 가능하다. 타입스크립트도 자동 추론된다.

### 4. 데이터 prefetch + Suspense + Tanstack Query
**React Router**
- lazy()와 Suspense는 코드 분할에만 사용된다.
- 데이터는 직접 useEffect(fetch) 방식으로 처리해야 한다.
- prefetch도 수동으로 작성해야한다.

**Tanstack Router**
``` ts
loader: ({ params }) =>
  queryClient.fetchQuery({
    queryKey: ['post', params.postId],
    queryFn: () => fetchPost(params.postId),
  })
```
- 페이지 컴포넌트 진입 전에 데이터를 자동으로 fetch하고 캐시한다.
- router.prefetch() 또는 `<Link preload="intent">`로 prefetch 가능하다.

> **Tanstack Router에서 prefetch 하는 방법**
>
> 1. `<Link preload="intent">`를 사용하면 마우스 hover, focus 시 prefetch를 수행한다. 내부적으로 loader에 있는 fetch 요청을 queryClient.prefetchQuery로 실행한다.
> 2. 코드에 명시적으로 router.prefetch()를 작성하고 마우스 hover 감지 없이도 prefetch 시킬 수 있다. Tanstack Query 기반이기에 캐싱도 함께 적용된다.
> 3. prefetch에 Suspense와 Loader를 통합할 수 있다. createRoute에 loader 옵션에 요청 로직을 작성하고, pendingComponent에는 로딩 컴포넌트를 errorComponent에는 에러 컴포넌트를 넣어준다. prefetch가 되면 loader가 호출되고 캐시에 데이터가 쌓인다. 페이지에 진입하면 다시 요청 안하고 캐시를 사용해 즉시 렌더링된다.

React Router는 prefetch 기능이 공식적으로 내장되어있지는 않다.
- `<Link>` 컴포넌트에 preload 같은 옵션이 없다.
- loader 기능은 있지만 prefetch와 연결되어있지 않다.
  - React Router의 loader는 페이지로 진입할 때 필요한 데이터를 로딩하는 함수이다.
  - `<Route path="" element={} loader={() => fetch()}>`로 작성할 수 있고, 사용자가 해당 페이지에 진입하면 loader가 실행되고 useLoaderData()가 접근 가능한 데이터를 제공해준다.
  - React Router의 loader는 진입할 때만 실행되고 자동으로 캐시되지는 않기 때문에, 사용자가 진입하기 전 loader를 먼저 실행하거나 캐시하는 방법은 없다.
- 직접 fetch() 또는 Tanstack Query 등을 이용해서 수동으로 구현해야한다.

```tsx
import { useQueryClient } from '@tanstack/react-query'

const queryClient = useQueryClient()

const handleHover = () => {
  queryClient.prefetchQuery({
    queryKey: ['post', postId],
    queryFn: () => fetchPost(postId),
  })
}

return (
  <Link to={`/post/${postId}`} onMouseEnter={handleHover}>
    게시글 보기
  </Link>
)
```

onMouseEnter를 통해 사용자가 마우스를 감지하고 수동으로 prefetch한다. loader와 별도로 관리해야해서 코드 중복이 발생한다.

### 5. 중첩 라우트 구조
**React Router**
```tsx
<Route path="/post" element={<Outlet />}>
  <Route path=":id" element={<Detail />} />
</Route>
```

JSX 중첩으로 표현할 수 있지만 코드 구조가 분산된다.

**Tanstack Router**
``` ts
const postRoute = rootRoute.createRoute({...});
const postDetailRoute = postRoute.createRoute({...});

const routeTree = rootRoute.addChildren([
  postRoute.addChildren([
    postDetailRoute,
  ])
]);
```
- 명시적으로 중첩 구조를 addChildren()으로 구성한다.
- 트리 구조가 명확하게 보이고 유지보수가 쉽다.

### 6. 조건부 라우트 조립
**React Router**
```tsx
{isAdmin && <Route path="/admin" element={<Admin />} />}
```
JSX에서 라우트 트리 조건 분기 시 복잡하고 직관적이지 않다.

**Tanstack Router**
```ts
const routes = rootRoute.addChildren([
  homeRoute,
  ...(isAdmin ? [adminRoute] : [])
])
```

JS 배열로 라우트 조건 조립이 자연스럽고 깔끔하다.