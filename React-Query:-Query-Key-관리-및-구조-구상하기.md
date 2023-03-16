## Query Key 관리의 필요성

동일한 Query Key가 여러 곳에서 사용된다.

예를 들면, 현재 로그인한 사용자를 의미하는 `["me"]` Query Key는 직접 query 하는 useMeQuery custom hook 뿐만 아니라, mutation 이후 invalidate나 cache를 직접 갱신하기 위해 useLogin, useLogout 같은 다른 custom hook에서도 사용된다.

```ts
export default function useMeQuery() {
  return useQuery({
    queryKey: ["me"],
    queryFn: loadMe,
  });
}
```

```ts
export default function useLogin() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: login,
    onSuccess: (loginResult) => {
      if (loginResult.status === "loggedIn") {
        queryClient.setQueryData<LoggedInMe>(["me"], {
          status: "loggedIn",
          myProfile: loginResult.myProfile,
        });
      }
    },
  });
}
```

여러 곳에서 참조하는 Query Key를 관리하지 않고 `["me"]` 형태(값 형태)로 쓰면 나중에 Query Key를 변경해야 할 때 모두 찾아서 변경해야 하고 유지보수하기 힘들어진다.

따라서 Query Key를 관리할 필요성이 생겼다.

## Query Key 관리

```ts
const queryKeys = {
  me: ["me"],
  users: {
    all: ["users"],
    details() {
      return [...this.all, "detail"];
    },
    detail(username: string) {
      return [...this.details(), username];
    },
  },
  posts: {
    all: ["posts"],
    lists() {
      return [...this.all, "list"]; // ["posts", "list"]
    },
    list(authorName: string) {
      return [...this.lists(), authorName]; // ["posts", "list", authorName]
    },
    details() {
      return [...this.all, "detail"]; // ["posts", "detail"]
    },
    detail(id: number) {
      return [...this.details(), id]; // ["posts", "detail", id]
    },
  },
} as const;

export default queryKeys;
```

- 필요한 **Query Key를 제공하는 객체를 만들어서 사용**한다. Query Key에 변경사항이 있다면 이 객체만 수정하면 된다.
  - 이제 `["me"]` 대신, `queryKeys.me`를 사용하면 된다.

- 추가로, **Query Key의 구조를 잘 만들면, Query Key를 이용해 invalidate 하거나 직접 cache를 수정할 때 편리하다.**
  - **일반적인 의미의 Query Key**부터 **구체적인 의미의 Query Key** 순으로 정의한다.
    - `posts.all`: 블로그 포스트 관련 **모든 데이터**를 의미하는 Query Key
    - `posts.lists()`: **모든 작성자의 블로그 포스트 리스트들**을 의미하는 Query Key
    - `posts.list(authorName)`: **작성자 한 명의 블로그 포스트 리스트**를 의미하는 Query Key
    - `posts.details()`: **모든 블로그 포스트 상세 내용들**을 의미하는 Query Key
    - `posts.detail(id)`: **id에 해당하는 블로그 포스트 상세 내용**을 의미하는 Query Key
    - 모든 블로그 포스트 상세 내용을 invalidate 하려면 `queryClient.invalidateQueries({ queryKey: queryKeys.posts.details() })`를 호출한다.
    - id가 `1`인 블로그 포스트의 상세 내용을 invalidate 하려면 `queryClient.invalidateQueries({ queryKey: queryKeys.posts.detail(1) })`을 호출한다.
    - Query Key의 구조가 깔끔해서 큰 범위의(일반적인) 데이터들을 invalidate 할 때도, 작은 범위의(구체적인) 데이터들을 invalidate 할 때도 편하다.

## Reference

TkDodo's blog: Effective React Query Keys
