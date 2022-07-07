> 블로그 포스트 `infinite scroll`을 구현하면서 **검색하고 공부한 내용**을 정리.



## 오프셋 기반 페이지 네이션 vs. 커서 기반 페이지 네이션


### 페이지 네이션
- 서버(DB)에 있는 데이터를 한 번에 가져올 수 없으므로, 서버에서는 페이지 단위로 데이터를 제공한다.
- 구현 방법에 따라 `오프셋 기반 페이지 네이션`과 `커서 기반 페이지 네이션`으로 분류되는 것 같다.


### 오프셋 기반 페이지 네이션
- 클라이언트에서 `페이지 번호`를 제공하면서 데이터를 요청하면, 서버는 데이터를 정렬 기준을 이용해 정렬 후, 요청받은 번호의 페이지 데이터를 조회해 제공하는 방식이다.
  - `페이지 크기`를 서버에서 관리해도 될 것 같고, 클라이언트가 설정할 수 있게 해도 될 것 같다.
- 보통 `SQL`의 `limit`, `offset`을 이용해 구현한다고 한다.
  - `offset`은 `페이지 번호`와 `페이지 크기`로 구할 수 있다.
  - `limit`은 `페이지 크기`이다.
- `페이지 번호를 클릭해 페이지를 이동하는 UI`와 잘 맞는 것 같다.
- 단점
  - 데이터 집합에 **데이터 추가/삭제가 빈번한 경우**, 서버에서 **중복된 데이터**를 가져오거나, **누락되는 데이터**가 있을 수 있다.
  - 예시 (페이지 크기를 `3`으로 가정)
    1. 초기 상태: 특정 정렬 기준으로 정렬된 6개의 데이터
        |순서|데이터 id|
        |---:|---:|
        |0|23|
        |1|27|
        |2|13|
        |3|12|
        |4|15|
        |5|30|
    2. 클라이언트에서 첫 번째 페이지를 조회(offset `0`, limit `3`)
        - 순서 `0 ~ 2`에 해당하는 데이터를 조회
    3. 누군가가 id가 `27`, `13`에 해당하는 데이터를 삭제
        |순서|데이터 id|
        |---:|---:|
        |0|23|
        |1|12|
        |2|15|
        |3|30|
    4. 클라이언트에서 두 번째 페이지를 조회(offset `3`, limit `3`)
        - 순서가 `3`인 `30`만 조회된다.
        - `12`, `15`를 클라이언트가 받은 적이 없음에도 누락된다.


### 커서 기반 페이지 네이션
- 동작 방식
  - 서버에서 페이지 데이터를 조회해 응답할 때, `페이지의 마지막 요소 식별자`를 `다음 커서 값`으로 클라이언트에 반환한다.
  - 클라이언트가 다음 페이지를 요청할 때, 이전 요청의 응답에서 받은 `다음 커서 값`을 `커서 값`으로 해 요청을 보낸다.
    - 클라이언트가 첫 요청을 할 때는 `커서 값`이 없을 수 있다. 이런 경우 서버는 **첫 번째 페이지 요청으로 처리**한다.
  - 서버는 데이터 정렬 후, `커서 값에 해당하는 데이터`의 **다음 데이터부터 한 페이지를 조회해 응답**한다.
- 데이터가 빈번하게 변경되어도, `오프셋 기반 페이지 네이션`과 달리 데이터 중복 조회나 데이터 조회 누락이 발생하지 않는다.
- `load more 버튼을 클릭해 데이터를 추가적으로 가져오는 UI`나 `infinite scroll UI`와 잘 어울리는 것 같다.


### 선택
  `infinite scroll` 형태로 `유저 홈의 블로그 포스트 목록`을 구현하고 싶었기 때문에 `커서 기반 페이지 네이션`으로 관련 api를 만들기로 했다.



## React-Query의 useInfiniteQuery
- `infinite scroll`과 같은 UI를 구현할 때 편하게 쓰라고 제공되는, `useQuery`의 또 다른 버전이라고 한다.
- 커서를 이용해 서버에서 가져온 페이지들을 관리하고 조회하는 것을 도와준다.
- 예시
  ```js
  const {
    isLoading,
    isError,
    data,
    error,
    hasNextPage, // 다음 페이지가 있는지, 즉 다음 커서 값이 존재하는지 여부
    isFetchingNextPage, 
    fetchNextPage
  } = useInfiniteQuery(
    // query key
    postKeys.list(authorName),
    // pageParam, 즉 cursor를 이용해 페이지 정보를 조회하는 promise를 반환하는 함수
    ({ pageParam: cursor }) => fetchPostsByAuthorName({ cursor, authorName }),
    {
      // 페이지로부터 "다음 커서 값"을 얻는 함수
      // "다음 커서 값"이 undefined 이면 hasNextPage는 false
      getNextPageParam: lastPage => lastPage.nextCursor ?? undefined
    }
  );
  ```
- `useInfiniteQuery` 인스턴스가 mount 되면 첫 번째 페이지를 조회한다.
- 다음 페이지 정보가 필요할 때마다 단순히 `fetchNextPage` 함수를 인자 없이 호출하면 된다.
  - 공식문서에서 인자 없이 호출 하는게 중요하다고 설명하고 있음.



## infinite scroll 구현: scroll event vs. Intersection Observer api


### scroll event를 활용해 infinite scroll 구현
- 스크롤이 아래 끝에 도달했을 때, 다음 페이지 정보를 요청하는 함수를 `scroll event handler`로 등록하면 될 것 같다.
- `scroll event`는 **빈번하게 발생**하므로 성능을 위해 `Throttle`을 적용하는 게 좋다고 한다.
  > `Throttle`: 짧은 시간 간격으로 연속해서 발생하는 이벤트를 그룹화해서 **일정 시간 단위로 이벤트 핸들러가 호출되도록 한다.**
  
  > `Debounce`: 짧은 시간 간격으로 발생하는 이벤트를 그룹화해서 **마지막에 한 번만 이벤트 핸들러가 호출되도록 한다.** 


### Intersection Observer api를 활용해 infinite scroll 구현
> `Intersection Observer api`: `root 요소`와(보통 뷰포트) `target 요소`의 교차점을 관찰해, `target 요소`가 `root 요소`에 **포함되는지(표시되는지) 구별하는 기능**을 제공한다.

#### 구현 아이디어
- `root 요소`를 별도로 지정하지 않고, 뷰포트를 기준으로 한다.
1. `<div>` 요소를 `목록`의 가장 마지막에 위치시킨다. 이 `<div>`를 관찰 대상, 즉 `target 요소`로 지정한다.
2. 사용자의 스크롤에 의해 `target 요소`가 `뷰포트`에 들어오면, `react-query` 의 `useInfiniteQuery`가 반환한 `fetchNextPage`를 호출해 다음 페이지 정보를 가져온다.


### 선택
  `Throttle`을 신경 써서 적용하지 않아도 성능 문제가 없는 `Intersection Observer api`를 사용해 `infinite scroll`을 구현하기로 했다.



## 최종 구현 예시
- `react-query`의 `useInfiniteQuery`, `Intersection Observer api`를 이용해 `infinite scroll`을 구현했다.
```jsx
const PostList = () => {
  // Intersection Observer를 통해 관찰할 target 요소(div)의 ref.
  const targetRef = useRef();

  ...
  
  const {
    isLoading,
    isError,
    data, // 페이지 데이터
    error,
    hasNextPage,
    isFetchingNextPage,
    fetchNextPage // 다음 페이지 데이터를 가져오기 위해 호출해야 하는 함수.
  } = useInfiniteQuery(
    // 쿼리 키.
    postKeys.list(authorName),
    // pageParam을(커서를) 이용해 데이터를 요청하는 promise를 반환하는 함수.
    ({ pageParam: cursor }) => fetchPostsByAuthorName({ cursor, authorName }),
    {
      // 마지막 페이지로부터 다음 요청 시 사용될 커서를 얻는 함수.
      // 커서가 undefined 이면 다음 페이지는 없다고 판단한다.
      getNextPageParam: lastPage => lastPage.nextCursor ?? undefined
    }
  );

  useEffect(() => {
    // intersection observer를 생성하면서, 콜백을 등록한다.
    // 등록된 콜백은 target이 등록되거나 target의 가시성에 변화가 생기면 호출된다.
    const io = new IntersectionObserver((entries) => {
      // 어치피 div 요소 하나만 등록할 것이다.
      const [target] = entries;
      /* 
        target의 가시성이 변경된 경우 중, 
        뷰포트와 교차 상태가 되어 가는 경우 (뷰포트로 들어오는 경우)
        다음 페이지 데이터를 가져온다.
      */
      if(target.isIntersecting) {
        if(hasNextPage && !isFetchingNextPage) {
          fetchNextPage();
        }
      }
    }, {
      /* 
       루트 마진을 상하로 주어 루트 요소인 뷰포트의 크기를 위아래로 키운다.
       그러면, 목록의 하단에 위치한 target 요소가 더 빠르게 루트 요소와 교차하게 된다.
       (목록의 바닥에 닿기 전에 다음 페이지를 가져오는 효과) 
      */ 
      rootMargin: "200px 0px"
    });
    // 목록의 마지막에 위치한 div를 target 요소로(관찰 대상으로) 등록한다.
    io.observe(targetRef.current);
    // cleanup으로 모든 요소의 관찰을 중지하는 함수를 등록.
    return () => io.disconnect();
  }, [hasNextPage, isFetchingNextPage]);

  return (
    <>
      {isLoading ? (
        <div>loading...</div>
      ) : isError ? (
        <div>{error.message}</div>
      ) : (data.pages.length === 1 && data.pages[0].posts.length === 0) ? (
        <MessageBox message="작성된 블로그 포스트가 없습니다." />
      ) : (
        <div>
          {data.pages.map(page => (
            <Fragment key={page.nextCursor}>
              {page.posts.map(post => (
                <PostListItem 
                  key={post.id} postId={post.id} authorName={post.author} 
                  preview={post.content} createdAt={post.createdAt} title={post.title}
                />
              ))}
            </Fragment>
          ))}
        </div>
      )}
      <div ref={targetRef} />
    </>
  );
};
```