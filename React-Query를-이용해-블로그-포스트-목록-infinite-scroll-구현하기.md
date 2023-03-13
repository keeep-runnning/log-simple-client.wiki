## useInfiniteQuery

react-query는 infinite scroll처럼 추가로 데이터를 가져오는 UI를 구현하기 편하게 useInfiniteQuery hook을 제공한다.

## 구현 아이디어

- useInfiniteQuery hook을 사용하는 컴포넌트가 mount 되면, 첫 페이지를 요청한다.

- 유저가 load more 버튼을 클릭하거나, 목록의 끝부분이 viewport에 나타나서 다음 페이지를 요청해야 할 때, useInfiniteQuery가 제공하는 fetchNextPage 함수를 호출한다.

## 구현 상세

1. useInfiniteQuery를 감싸는 usePostsInfiniteQuery custom hook 작성

   - useQuery와 사용법이 비슷하다.
   - react-query가 다음 페이지가 있는지, 다음 cursor 값이 무엇인지 판단할 수 있도록 getNextPageParam 옵션도 작성해야 한다.
     - 다음 페이지가 없는 경우 `undefined`를 반환하도록 구현하면 된다.

   ```ts
   export default function usePostsInfiniteQuery(authorName: string) {
     return useInfiniteQuery({
       queryKey: queryKeys.posts.list(authorName),
       /* 
         cursor를 의미하는 pageParam을 인자로 받는 query function을 작성한다.
         이때 pageParam의 값은 getNextPageParam의 반환 값이다.
       */
       queryFn: ({ pageParam }) => loadPageOfPosts({ authorName, cursor: pageParam }),
       /*
         getNextPageParam을 호출해 다음 요청의 cursor값을 얻는다.
         
         반환 값이 undefined라면 react-query는 다음 페이지가 없다고 판단한다.

         서버는 다음 페이지가 없을 때 다음 커서 값으로 null을 반환하므로
         이 경우 getNextPageParam 함수가 명시적으로 undefined를 반환하도록 만들어서
         다음 페이지가 없음을 표현했다.
       */
       getNextPageParam: (lastPage) => lastPage.nextCursor ?? undefined,
     });
   }
   ```

2. 블로그 포스트 목록을 조회하는 컴포넌트에서 usePostsInfiniteQuery hook을 사용

   - 컴포넌트가 mount 되면, useInfiniteQuery hook이 첫 페이지를 요청한다.
   - 유저가 목록을 스크롤하다가 목록의 끝 부분이 화면에 나타나면, 추가로 다음 페이지를 요청한다.
     - 목록의 끝부분이 화면에 나타났는지, 가시성의 변화를 알아차리기 위해서는 IntersectionObserver API가 필요하다.
     - IntersectionObserver API를 직접 사용하는 대신, react에서 편하게 사용할 수 있도록 useInView hook을 제공하는 react-intersection-observer 라이브러리를 사용했다.

   ```tsx
   export default function BlogOwnerPostList() {
     const { blogOwner } = useBlogOwner();

     // blog 주인의 블로그 포스트 목록을 조회하는 infinite query
     const postsInfiniteQuery = usePostsInfiniteQuery(blogOwner.username);

     
     const [fetchTriggerRef] = useInView({
       onChange: (inView) => {
         // fetchTriggerRef에 등록한 요소의 가시성이 변경되면(inView state가 변경되면) 호출되는 callback.
         
         if (inView && !postsInfiniteQuery.isFetchingNextPage) {
           /* 
             fetchTriggerRef에 등록한 요소가 viewport에 나타났고,
             이미 다음 페이지를 요청한 상태가 아니라면
             fetchNextPage를 호출해 다음 페이지를 요청한다.
           */
           postsInfiniteQuery.fetchNextPage();
         }
       },
     });

     if (postsInfiniteQuery.data) {
       const posts = postsInfiniteQuery.data.pages.flatMap((page) => page.posts);

       return (
         <BaseContainer>
           <PostList posts={posts} isFetching={postsInfiniteQuery.isFetchingNextPage} />
           <Box ref={fetchTriggerRef} />
         </BaseContainer>
       );
     }

     return (
       <BaseContainer>
         <LoadingMessage />
       </BaseContainer>
     );
   }
   ```
