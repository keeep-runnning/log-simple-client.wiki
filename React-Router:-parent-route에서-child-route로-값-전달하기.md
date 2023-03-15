nested routes를 사용할 때, parent route에서 child route로 값을 전달해야 할 상황이 생겼다.

## 방법

- parent route의 컴포넌트에서 Outlet 컴포넌트의 context prop에 child route의 컴포넌트에서 사용할 값을 전달한다.

- child route의 컴포넌트에서는 React Router가 제공하는 useOutletContext hook을 통해 parent route의 컴포넌트가 전달한 값을 참조할 수 있다.

## 예시

### route 구조
  
  ```tsx
  export default function Blogs() {
    return (
      <Routes>
        <Route path="/" element={<BlogLayout />}>
          <Route index element={<BlogOwnerPostList />} />
          <Route
            path={pageKeyword.introduction}
            element={<BlogOwnerIntroduction />}
          />
        </Route>
        <Route path="*" element={<NotFound />} />
      </Routes>
    );
  }
  ```

### 상황

BlogLayout 컴포넌트에서 BlogOwnerIntroduction 컴포넌트로, **블로그 주인의 정보**를 전달하기 위해 `{ blogOwner }` 형태의 객체를 전달하는 상황이다.

### parent route(`/blogs/:username`)의 컴포넌트, BlogLayout

```tsx
/*
  react router 문서에서 TypeScript를 사용할 때
  child route의 컴포넌트에서 전달받는 값의 타입을 사용할 수 있도록,
  parent route의 컴포넌트가 useOutletContext hook을 감싸는 custom hook을 제공하는 것을 추천한다.
  그래서 useBlogOwner라는 custom hook을 만들었다.
*/
export function useBlogOwner() {
  return useOutletContext<{ blogOwner: UserProfile }>();
}

export default function BlogLayout() {    
  ...
  const blogOwner: UserProfile = userProfileQuery.data.userProfile;

  return (
    <Flex direction="column" rowGap={8}>
      ...
      <Outlet context={{ blogOwner }} />
    </Flex>
  );
}
```

- Outlet 컴포넌트의 context prop에 child route의 컴포넌트에 전달하려는 값을 전달했다.
- child route의 컴포넌트를 위해 useOutletContext hook을 감싸는 custom hook을 제공한다.

### child route(`/blogs/:username/introduction`)의 컴포넌트, BlogOwnerIntroduction

```tsx
export default function BlogOwnerIntroduction() {
  ...
  /*
    parent route의 컴포넌트가 전달한 값을 사용하기 위해 
    useBlogOwner(즉, useOutletContext) hook을 사용한다.
  */ 
  const { blogOwner } = useBlogOwner();
  ...
}
```
