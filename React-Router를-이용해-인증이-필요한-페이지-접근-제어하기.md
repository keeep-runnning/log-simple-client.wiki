## 요구사항
`로그인한 사용자만 접근할 수 있는 페이지`(예를 들면, 설정 페이지)에 `로그인 안 한 사용자`가 접근한 경우, `로그인 폼 페이지`로 이동시켜야 한다.


## 기존 구현
```jsx
const AuthenticationRequiredExample = () => {
  ...
  const { isLoggedIn } = useCurrentUserQuery();

  useEffect(() => {
    // 로그인 안된 사용자이면, 로그인 폼 페이지로 이동시킨다.
    if (!isLoggedIn) {
      navigate("/login");
    }
  }, [isLoggedIn]);
  ...
};
```
- `로그인이 필요한 페이지`마다, `현재 사용자`의 `로그인 여부`를 확인해, 로그인하지 않았다면 `로그인 폼 페이지`로 이동시키는 로직을 작성했다.
  - `현재 사용자의 로그인 여부 확인`, `로그인하지 않았다면 로그인 폼으로 이동`시키는 코드를 `로그인이 필요한 페이지`마다 작성해주어야 한다.
- `로그인 안 한 사용자`가 접근할 때 `AuthenticationRequiredExample` 컴포넌트는 차라리 `mount` 되지 않는 게 깔끔한 것 같다. 하지만, 기존 구현에서는 일단 `mount` 되고, 이후에 `현재 사용자의 로그인 여부`에 따라 `로그인 폼 페이지`로 이동한다.


## `React Router`를 이용해 인증이 필요한 페이지 접근 제어
검색을 통해, 인증이 필요한 페이지 접근 제어를 `React Router`를 통해 구현할 수 있음을 알게 되었다.
- 구현 아이디어:
  - 인증이 필요한 페이지를 라우팅 할 때
    - 현재 사용자가 **로그인된 상태**라면, **원래 페이지**를 렌더링 하도록 설정한다.
    - 현재 사용자가 **로그인 안 된 상태**라면, **로그인 폼 페이지**로 이동하도록 설정한다. 
- `AuthChecker` 컴포넌트 구현
  - 로그인되었다면 자식 컴포넌트를 반환하고, 로그인 안 되었다면 로그인 폼 페이지로 이동시킨다.
  ```jsx
  const AuthChecker = ({ children, isLoggedIn }) => {
    if (!isLoggedIn) {
      // 로그인 안된 경우, 로그인 폼 페이지로 이동
      return <Navigate to={pageUrl.getLoginPageUrl()} replace />;
    }

    // 로그인된 경우 children을 그대로 반환.
    return children;
  };
  ```
- 인증이 필요한 페이지 라우팅에 `AuthChecker`를 이용한다.
  ```jsx
  <Routes>
    ...
    <Route
      path="/posts/new"
      element={
        <AuthChecker isLoggedIn={isLoggedIn}>
          <PostPublication />
        </AuthChecker>
      }
    />
    ...
  </Routes>
  ```
  인증이 필요한 `PostPublication` 페이지(블로그 포스트 작성 페이지)를 `AuthChecker` 컴포넌트로 감싼다.


## 개선된 방식의 장점
- `로그인 안 한 사용자`가 `로그인이 필요한 페이지`에 접근했을 때, `로그인 폼 페이지`로 이동시키는 방어적인 코드를 컴포넌트마다(즉, 로그인이 필요한 페이지마다) 작성할 필요가 없다.
  - 즉, 같은 로직의 코드가 여러 컴포넌트(로그인이 필요한 페이지) 파일에 퍼지지 않는다.
- 라우팅을 처리하는 하나의 파일에서 `인증이 필수인 페이지`에 접근하는 것을 제어할 수 있다.
  - 하나의 파일 내에서 처리하므로 **관리가 편하다.**
