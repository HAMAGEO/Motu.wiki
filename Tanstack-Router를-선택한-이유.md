## 🏘️ Tanstack Router는 무엇일까?
> `Tanstack Router`는 라우팅 라이브러리로, 타입스크립트 기반, 데이터 중심, Tanstack Query에 친화적이다.

**왜 등장했을까?**

기존에는 `react-router-dom`을 라우팅 라이브러리로 가장 많이 사용하고 있었다. react-router-dom의 한계를 보완하기 위해 등장했다.

`react-router-dom`의 한계
- useParams()를 사용하게 되면 string | undefined로 타입 추론하는 문제가 있다.
- 쿼리 스트링을 검증하는 것이 어렵다. 파라미터에 대해 문자열로 수동 처리를 정밀하게 해야한다.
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


## 👀 react-dom-router와 무엇이 다를까?