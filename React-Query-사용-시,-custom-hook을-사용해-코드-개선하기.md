## 간단한 useQuery hook을 쓰더라도, custom hook으로 wrapping 해서 쓰면 좋은 점
- 출처: [Practical React Query#Create custom hooks](https://tkdodo.eu/blog/practical-react-query#create-custom-hooks)
  - `react-query` 공식 문서에서 소개하는 블로그 포스트
- 내용 정리 
  - 간단한 `useQuery`를 사용하더라도, 해당 `useQuery`를 `wrapping` 하는 `custom hook`을 만들어 사용하는 것이 좋다고 한다.
    - 데이터를 fetching 하는 코드를 UI(컴포넌트)와 분리할 수 있다.
    - 하나의 `query key` 활용을 한 파일에서 관리할 수 있다.
    - `query key` 관련 설정(옵션)도 한 파일에서 관리할 수 있다.



## 적용


### 예시

#### 기존 코드
- 블로그 포스트의 상세 내용을 표시하는 `PostDetail` 컴포넌트
  ```jsx
  const PostDetail = () => {
    // 컴포넌트 내에서 직접 useQuery를 사용했다.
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
  - 컴포넌트 내에서 직접 `useQuery` hook을 사용했다.
    - 포스트 상세 정보를 fetching 하는 `fetchPost`라는 함수를 `PostDetail` 컴포넌트가 직접적으로 의존하고 있다.
    - 만약, `PostDetail` 컴포넌트 이외의 다른 컴포넌트에서 블로그 포스트 상세 데이터를 관리하는 `useQuery`가 필요하면, 비슷한 코드를 또 작성해야 한다.
      - 블로그 포스트 상세 데이터를 관리하는 `useQuery`의 `query key` 구조가 변경되거나, 옵션을 변경해야 하면 여러 파일을 탐색해 찾아 바꾸어야 한다. 유지 보수하기 힘들다.

#### custom hook을 이용해 개선하기
- `usePostDetailQuery` custom hook 정의
  ```js
  const fetchPost = async (postId) => {
    const response = await apiClient.get(`/api/posts/${postId}`);
    return response.data;
  };

  const usePostDetailQuery = (postId) => {
    return useQuery(
      postKeys.detail(postId), // query key.
      () => fetchPost(postId), // data fetching 하는 promise를 반환하는 함수.
      { // 옵션
        retry: (failureCount, error) => {
          if(error.response) {
            return error.response.status !== 404 && failureCount <= 3;
          }
          return failureCount <= 3;
        }
      }
    );
  };
  ```
  - `useQuery`에서 사용하는, 데이터를 fetching 하는 함수를 `useQuery`와 같은 파일에서 관리할 수 있다.
  - `query key`가 외부에 노출되지 않는다. 해당 `query key`는 오직 `usePostDetailQuery`에서만 사용된다.
  - 옵션 또한 외부에 노출되지 않는다.
- 컴포넌트에서 custom hook `usePostDetailQuery` 이용하기
  ```jsx
  const PostDetail = () => {
    ...
    // 단순히 custom hook을 사용하면 된다.
    const { data: post, error, isLoading, isError } = usePostDetailQuery(postId);
    ...
  };
  ```
  - `PostDetail` 컴포넌트가, `useQuery` 대신, 좀 더 추상화된 `usePostDetailQuery` custom hook을 사용한다.
  - `useQuery`를 직접 사용했다면, **query key, 데이터 fetching 함수, 관련 옵션** 등에 대해 컴포넌트가 알고 있어야 한다. 하지만 custom hook이 알아서 처리해주기 때문에, 컴포넌트는 더 이상 세부 정보를 알 필요가 없다.


### 정리
 간단한 `useQuery`여도 custom hook으로 wrapping 해서 쓰는 게 유지 보수하기 편하고, query를 쓰는 컴포넌트 입장에서도 코드가 간결해진다.