하나의 거대한 bundle 파일을 나누는 것이다.

bundler로 모듈을 합쳐서 하나의 bundle 파일을 만들었는데, 그 크기가 너무 커서 다시 적당한 크기의 chunk로 나누는 것이다.

chunk는 code splitting의 결과로 생성된 js 파일 조각이다.

## 필요성

### bundling의 필요성

- 개발할 때는 모듈 단위로 파일을 나누어서 편하게 개발한다.
- 오래된 웹브라우저는 모듈을 지원하지 않고, 웹브라우저가 서버로 보내는 요청 수를 줄이기 위해 bundler를 이용해 모듈을 합쳐 하나의 bundle 파일을 만든다.

### code splitting의 필요성

- 애플리케이션이 복잡해지고 코드가 추가되면서 bundle 파일의 크기가 커진다.
- bundle 파일의 크기가 커지면, 사용자는 bundle 파일을 가져올 때까지 오래 기다려야 한다.
- 사용자가 bundle 파일에 있는 모든 기능을 사용하지 않는데, 처음부터 안 쓰는 기능도 포함된 하나의 커다란 bundle 파일을 가져오는 것은 부담이 될 수 있다.
- 이러한 문제점들을 해결하기 위해 bundle 파일을 여러 개의 chunk로 나눈다.
- React 문서는 Route를 기반으로 나누는 방법을 소개한다.
  - 블로그 포스트 상세 페이지를 사용할 때, 계정 설정 페이지 코드는 필요없다.
  - 나중에 계정 설정 페이지로 이동해서 계정 설정 페이지 코드가 필요할 때 요청하고 가져온다.

## Route-based code splitting

- `import()`와 React가 제공하는 `lazy`, `Suspense`를 활용한다.
- `import()` 표현식은 모듈을 읽고, 모듈이 export 하는 것을 모두 포함하는 객체를 resolve 하는 Promise를 반환한다.
  - 런타임에 동적으로, 비동기적으로 모듈을 불러올 수 있다.
- webpack은 `import()`을 만나면 별도의 `chunk`로 분리한다.
- `lazy` 함수를 호출해 `지연 로드된 컴포넌트`(lazy-loaded React component)를 선언할 수 있다.
  
  ```tsx
  import { lazy } from "react";

  const Login = lazy(() => import("./pages/Login"));
  ```

  - `import`가 아닌, `import()`를 써서 Login 페이지 컴포넌트를 가져왔기 때문에 webpack은 별도의 chunk를 만든다.
  - `lazy(load)`를 호출해 Login이라는 `지연 로드된 컴포넌트`를 선언했다. `지연 로드된 컴포넌트`는 일반 컴포넌트와 마찬가지로 rendering 할 수 있다.
  - `지연 로드된 컴포넌트`가 처음으로 rendering 될 때, 컴포넌트의 코드를 가져온다.
  - 매개변수 `load`는 `Promise를 반환하는 함수`이다.
    - lazy가 반환하는 `지연 로드된 컴포넌트`가 처음으로 rendering 되기 전까지, React는 load 함수를 호출하지 않는다.
    - 유저가 로그인 폼 페이지를 방문해서 lazy가 반환하는 `지연 로드된 컴포넌트`가 처음으로 rendering 되어야 할 때, load를 호출하고 Promise가 resolve 되길 기다렸다가, resolve 되면 그 값을(React 컴포넌트) rendering 한다.
    - load는 `1` 번만 호출된다.
    - Promise가 reject 되면, React는 가장 가까운 ErrorBoundary가 처리할 수 있도록 에러를 던진다.
    - `Suspense`를 이용해 컴포넌트 코드를 가져오는 동안 loading indicator를 표시할 수 있다.

## Route-based code splitting 구현 코드

```tsx
import { lazy, Suspense } from "react";
import { Route, Routes } from "react-router-dom";

import { pageKeyword } from "./utils/page";
import GlobalErrorBoundary from "./components/GlobalErrorBoundary";
import LazyPageLoadingMessage from "./components/LazyPageLoadingMessage";
import NotFound from "./pages/NotFound";
import RootLayout from "./pages/RootLayout";
import Home from "./pages/Home";

/*
  라우터를 기반으로 code splitting 했다.
  SignUp, Login, Blogs, Posts, Settings 컴포넌트가 필요할 때, 가져온다.
*/
const SignUp = lazy(
  () => import(/* webpackChunkName: "sign-up" */ "./pages/SignUp")
);
const Login = lazy(
  () => import(/* webpackChunkName: "login" */ "./pages/Login")
);
const Blogs = lazy(
  () => import(/* webpackChunkName: "blogs" */ "./pages/blogs/Blogs")
);
const Posts = lazy(
  () => import(/* webpackChunkName: "posts" */ "./pages/posts/Posts")
);
const Settings = lazy(
  () => import(/* webpackChunkName: "settings" */ "./pages/settings/Settings")
);

export default function App() {
  return (
    <GlobalErrorBoundary>
      <Routes>
        <Route path="/" element={<RootLayout />}>
          <Route index element={<Home />} />
          <Route
            path={pageKeyword.signUp}
            element={
              <Suspense fallback={<LazyPageLoadingMessage />}>
                <SignUp />
              </Suspense>
            }
          />
          <Route
            path={pageKeyword.login}
            element={
              <Suspense fallback={<LazyPageLoadingMessage />}>
                <Login />
              </Suspense>
            }
          />
          <Route
            path={`${pageKeyword.blogs}/:username/*`}
            element={
              <Suspense fallback={<LazyPageLoadingMessage />}>
                <Blogs />
              </Suspense>
            }
          />
          <Route
            path={`${pageKeyword.posts}/*`}
            element={
              <Suspense fallback={<LazyPageLoadingMessage />}>
                <Posts />
              </Suspense>
            }
          />
          <Route
            path={`${pageKeyword.settings}/*`}
            element={
              <Suspense fallback={<LazyPageLoadingMessage />}>
                <Settings />
              </Suspense>
            }
          />
        </Route>
        <Route path="*" element={<NotFound />} />
      </Routes>
    </GlobalErrorBoundary>
  );
}
```

- Suspense를 이용해 컴포넌트 코드를 가져올 동안 표시할 UI를 정했다.
  
  ```tsx
  <Suspense fallback={<LazyPageLoadingMessage />}>
    <Login />
  </Suspense>
  ```

- chunk 파일의 이름 정하기
  - chunk 파일의 이름을 정하지 않으면, `[id].js` 형태의 chunk 파일이 생성된다.
    - chunk id는 숫자 형태
    - `857.js` 형태의 chunk 파일이 생성된다.
  - `import()`를 작성할 때, 주석을 통해 webpack에게 chunk file이름을 알려준다.

    ```tsx
    const Login = lazy(
      () => import(/* webpackChunkName: "login" */ "./pages/Login")
    );
    ```

  - webpack의 `output.chunkFilename` 옵션을 설정한다.

    ```js
    output: {
      filename: "[name].js",
      chunkFilename: "[name].chunk.js",
    },
    ```

  - `857.js` 이름을 가진 chunk 파일 대신, `login.chunk.js` 이름을 가진 chunk 파일이 생성된다.

## Route-based code splitting 결과

- code splitting 전: `866`kb의 하나의 bundle 파일(main.js)

- code splitting 후: `549`kb의 main.js파일과 나머지 chunk 파일들

- main.js 파일의 크기가 대략 `500`kb로 줄었다.

- 검색 결과 `500`kb 정도가 적당한 bundle 파일 크기라고 한다.

## 추가적인 최적화 가능성

- webpack의 `optimization.splitChunks` 옵션을 통해 여러 chunk들이 공통으로 사용하는 패키지를 별도의 chunk로 분리할 수 있다.
