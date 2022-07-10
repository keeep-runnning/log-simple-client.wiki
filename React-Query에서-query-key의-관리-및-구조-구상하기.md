> `react-query`를 사용하면서, `query key` 관리를 잘하고, `query key`의 적절한 구조를 구상하기 위해 검색, 공부, 고민한 내용을 기록.


## 문제점: query key 관리의 어려움 
`query key`를 어떻게 관리할지 생각하지 않고 개발을 시작하면, `리터럴(값)` 형태의 `query key`가 여러 컴포넌트에 퍼질 수 있다.
  - **관리하기 힘들다.**
  - 만약, 나중에 어떤 `query key`를 변경하려고 하면, 여러 파일에 퍼져있는 `query key`를 모두 찾아서 수정해야 한다.

### 예시
- 블로그 포스트의 상세 내용을 표시하는 `PostDetail` 컴포넌트
  ```jsx
  const PostDetail = () => {
    const { data: post, error, isLoading, isError } = useQuery(
      ["post", postId],
      ({queryKey}) => fetchPost(queryKey[1]),
      {
        retry: (failureCount, error) => error.response?.status !== 404 && failureCount <= 3
      }
    );
    ...
  };
  ```
- 블로그 포스트 내용 변경을 수행하는 `PostEditForm` 컴포넌트
  ```jsx
  const PostEditForm = ({ postData, onClose }) => {
    const queryClient = useQueryClient();

    const editMutation = useMutation(editPost, {
      onSuccess: () => {
        queryClient.invalidateQueries(["post", postData.id]);
        onClose();
      }
    });
    ...
  };
  ```
`query key` `["post", postId]`를 `PostDetail` 컴포넌트와 `PostEditForm` 컴포넌트 등 여러 컴포넌트에서 사용한다.
  - 만약 해당 `query key`를 다른 구조로(형태로) 변경하려 한다면, 여기저기 퍼져 있는 `query key` `["post", postId]`를 전부 찾아 바꾸어야 한다.


## 개선하기

### 검색
다른 사람들은 `react-query`를 사용 할 때, `query key`를 어떻게 관리하는지 궁금해서 검색했다.
[react-query 공식 문서](https://tanstack.com/query/v4/docs/community/tkdodos-blog)를 살피던 중, `react-query`의 maintainer가 작성한 `query key에 관한 블로그 포스트`를 발견하고 읽어봤다.
  - 출처: [Effective React Query Keys](https://tkdodo.eu/blog/effective-react-query-keys)
  - 내용 정리
    - `query key`를 얻을 수 있는 `key factory 역할을 하는 객체`를 정의한다.
      - `useQuery`를 사용하는 등 `query key`가 필요한 곳마다 `key factory 객체`로부터 `query key`를 얻어서 사용하는 방식으로 `query key`를 관리한다.
    - 또한, `query key`의 구조를 구상할 때는 **일반적인 것에서 구체적인 것으로 계층화**하면 좋다고 한다.
    - 예시
      - Todo List 앱의 Todo 데이터 query key 구조 구상
      ```js
      // todo 관련 query key를 관리하는 key factory 객체
      const todoKeys = {
        // todo 관련 모든 데이터를 의미하는 query key
        all: ["todos"],

        // 모든 todo 목록들을 의미하는 query key
        lists: () => [...todoKeys.all, "list"],

        // 검색 조건 filter에 해당하는 todo들로 구성된 목록 하나를 의미하는 query key
        list: (filter) => [...todoKeys.lists(), { filter }],

        // 모든 todo의 상세 데이터들을 의미하는 query key
        details: () => [...todoKeys.all, "detail"],

        // id에 해당하는 todo 하나의 상세 데이터를 의미하는 query key         
        detail: (id) => [...todoKeys.details(), id]
      };
      ```
      - 일반적으로, 다루는 데이터는 `목록 형태`와 `상세 데이터 형태`로 나눌 수 있다.
      - `목록 형태의 데이터`와 `상세 데이터`로 분류해 `query key`를 정의했다.
        - Todo 목록
        - Todo 상세
      - 위의 코드처럼, 계층적으로 `query key`를 정의하면 query를 `invalidate` 등을 할 때 편리하다.
        - todo 관련 모든 데이터를 `invalidate` 하려면 `todoKeys.all`을(즉, `["todos"]`를) 대상으로 `invalidate`를 수행하면 된다.
        - 모든 todo 상세 데이터를 `invalidate` 하려면 `todoKeys.details()`를(즉, `["todos", "detail"]`을) `invalidate` 하면 된다.
        
### 적용
공부한 내용을 바탕으로, 블로그 포스트 관련 `query key`를 아래와 같이 정의했다.
```js
const postKeys = {
  all: ["posts"],
  lists: () => [...postKeys.all, "list"],
  list: (authorName) => [...postKeys.lists(), { authorName }],
  details: () => [...postKeys.all, "detail"],
  detail: (postId) => [...postKeys.details(), postId]
};
```
#### 개선된 부분
- 이제 `useQuery` 등 에서 `query key`를 선언할 때 `리터럴(값)` 형태의 `query key`를 사용하지 않는다. 
  - 예를 들면, `["post", postId]` 형태의 `query key`가 아니라 `postKeys.detail(postId)` 형태의 `query key`를 사용한다.
    - `postKeys`와 같은 `key factory 객체`로 부터 `query key`를 얻어서 사용한다.
  - **`query key` 유지 보수가 편해졌다.**
- `query key`의 구조에 **규칙과 계층**이 있다. `invalidate` 등을 한 번에 적용하기 편해졌다.
  - 이전 `query key` 구조
    - 블로그 포스트 목록: `[authorName, "posts"]`
    - 블로그 포스트 상세: `["post", postId]`
  - 개선된 `query key` 구조
    - 블로그 포스트 목록: `postKeys.list(authorName)` (=`["posts", "list", { authorName }]`)
    - 블로그 포스트 상세: `postKeys.detail(postId)` (=`["posts", "detail", postId]`)
  - 이전 `query key` 구조는 모든 post 데이터를 한 번에 `invalidate` 할 때 편하게 할 수 없다.
    - 규칙성과 계층이 없기 때문이다.
  - 반면, 개선된 `query key` 구조는 모든 post 데이터를 한 번에 `invalidate` 할 수 있다.
    - `postKeys.all`(=`["posts"]`)를 대상으로 `invalidate`를 하면 `"posts"`로 시작하는 모든 query를 `invalidate` 할 수 있다.