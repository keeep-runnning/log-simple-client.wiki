> 블로그 포스트 수정 form 컴포넌트에 애니메이션 적용하면서 어려웠던 점을 기록.
- `unmount` 되는 `React 엘리먼트`에 `transition` 적용하기



## 블로그 포스트 수정 form 요구사항
|블로그 포스트 상세 페이지|블로그 포스트 수정 form|
|:---:|:---:|
|![log-learn blog-post-detail](https://user-images.githubusercontent.com/80243123/180145927-17610ab7-0227-4e1e-b1b2-255f8d30ef41.png)|![log-learn blog-post-update-form](https://user-images.githubusercontent.com/80243123/180146001-bd1f108a-3e1f-423b-a9e4-7eda97b22cd9.png)|
|`블로그 포스트 상세 페이지`의 상단의 `수정` 버튼을 클릭하면, `블로그 포스트 수정 form`이 위쪽으로 `slide-up` 되면서 `뷰포트`를 가득 채우면서 나타난다.|`블로그 포스트 수정 form`의 상단의 `나가기` 버튼을 클릭하면, `블로그 포스트 수정 form`이 아래로 `slide-down` 되면서 사라진다. `블로그 포스트 상세 페이지`가 화면에 표시된다.|

- `블로그 포스트 수정 form`은 별도의 페이지가 아니다.(별도의 `url`을 가지지 않는다.)
  - 즉, 일종의 `modal`이다.
  - `뷰포트` 전체를 차지하는 크기를 가진다.
- `블로그 포스트 수정 form`이 나타나고 사라질 때 적용하려는 애니메이션
  - 위로 `slide-up` 하면서 `뷰포트` 전체에 나타난다.
  - 아래로 `slide-down` 하면서 사라진다.



## 나타날 때 `slide-up` 적용하기
- `블로그 포스트 상세 페이지`의 `수정` 버튼이 클릭되어 `블로그 포스트 수정 form`이 `mount` 된 후 `slide-up` 애니메이션을 적용하면 된다.
- 큰 어려움 없다.



## 사라질 때 `slide-down` 적용하기
- `블로그 포스트 수정 form`의 `나가기` 버튼이 클릭되면, `블로그 포스트 수정 form`이 즉시 `unmount` 된다.(별도의 설정을 하지 않았다면)
- `unmount` 된 `블로그 포스트 수정 form`에는 `animation` 혹은 `transition`을 적용할 방법이 없다.
- `나가기` 버튼이 클릭 되었을 때, `블로그 포스트 수정 form`을 즉시 `unmount` 시키는 대신, **애니메이션이 동작할 시간을 벌어준 뒤** `unmount` 시켜야 한다.
  - `setTimeout`을 이용해 `unmount`를 스케줄링하면 된다.
- `animation` 대신 `transition`을 사용하기로 결정했다.
  - `animation`은 애니메이션이 끝나면 원래 위치에 표시된다.
    - `애니메이션이 끝나는 시점`과 `unmount가 실제로 수행되는 시점` 사이에 약간의 간격이 있어서, `블로그 포스트 수정 form`이 `slide-down` 후, 잠깐 화면에 표시되었다가(원래 위치로 왔다가) `unmount`된다.
    - 그래서 차라리 요소의 위치를 옮기고, 그 변화를 `transition`을 통해 애니메이션 하는 방법을 선택했다.



## 구현 상세
- `emotion.js`(`css-in-js`)를 이용해 css 작성
```jsx
// slide-up, slide-down 애니메이션 적용 기간 200ms.
const SLIDE_ANIMATION_TIME_IN_MS = 200;

// 블로그 포스트 수정 form이 나타날 때는 keyframe 기반의 animation을 사용.
const slideUpAnimation = keyframes`
  from {
    transform: translateY(100%);
  }
  to {
    transform: translateY(0%);
  }
`;

// 블로그 상세 정보를 표시하는 Post 컴포넌트
const Post = ({ post }) => {
  ...
  // 수정 form이 표시된 상태인지 사라진 상태인지 나타내는 상태. 초깃값 false(사라진 상태)
  const [isEditFormDisplayed, setIsEditFormDisplayed] = useState(false);
  /* 
    수정 form이 사라지는 중인지 나타내는 상태. 초깃값 false.
    수정 form에서 '나가기' 버튼이 클릭되면 isEditFormDisplayed를 false로 만들지 않고(즉시 수정 form을 닫지 않고),
    대신, isEditFormClosing을 true로 만든다.(애니메이션 적용 시간을 벌어준다.)
    그리고 isEditFormClosing이 true로 변경되면, 애니메이션 적용 시간 이후에
    실제로 수정 form이 unmount되도록 setTimeout을 이용해 스케줄링한다.
  */
  const [isEditFormClosing, setIsEditFormClosing] = useState(false);

  /*
    isEditFormClosing이 true가 되었을 때(나가기 버튼이 클릭 되었을 때)
    애니메이션 적용 시간 이후, 수정 form을 unmount 시킨다.
  */
  useEffect(() => {
    if (isEditFormClosing) { // 수정 form의 나가기 버튼이 클릭된 경우.
      const timerId = setTimeout(() => {
        setIsEditFormDisplayed(false); // 수정 form을 실제로 사라지게 한다.
        setIsEditFormClosing(false); // 다시 초깃값으로 초기화.
      }, SLIDE_ANIMATION_TIME_IN_MS);

      /*
        수정 form이 사라지는 동안 다른 url로 이동하는 등 Post 컴포넌트가 
        unmount될 수 있기 때문에, timer를 정리하는 함수를 useEffect의 clean-up으로 등록한다.
        등록하지 않으면, 스케줄링된 함수에 의해 이미 unmount된 
        컴포넌트의 상태에 접근하려고 해서 문제가 발생한다.
      */
      return () => {
        clearTimeout(timerId);
      }
    }
  }, [isEditFormClosing]);

  const closeEditForm = useCallback(() => {
    // isEditFormDisplayed를 false로 변경하는 대신(수정 form을 닫는 대신),
    // isEditFormClosing을 true로 변경한다.
    setIsEditFormClosing(true); 
  }, []);
  ...

  return (
    <>
      ...
      {isEditFormDisplayed &&
        <section css={theme => css`
          background-color: ${theme.bgColor[2]};
          position: fixed;
          top: 0;
          left: 0;
          width: 100%;
          height: 100%;
          animation: ${slideUpAnimation} ${SLIDE_ANIMATION_TIME_IN_MS}ms ease-in;
          transition: transform ${SLIDE_ANIMATION_TIME_IN_MS}ms ease-in;
          ${isEditFormClosing && css`
            transform: translateY(100%);
          `}
        `}>
          <PostEditForm onClose={closeEditForm} ... />
        </section>
      }
      ...
    </>
  );
};
```
- 수정 form이 사라지는 상태인지 나타내는 `isEditFormClosing`이라는 상태를 추가한다.
- 수정 form의 `나가기` 버튼이 클릭되면 `isEditFormClosing`를 `true`로 만든다.
  - `isEditFormClosing`이 `true`가 되면,
    - 아래로 `slide-down`하는 `transition`이 동작하게 한다.
    - `transition`이 끝난 후(`SLIDE_ANIMATION_TIME_IN_MS`가 지난 후), `수정 form`을 `unmount` 시킨다.
      - `useEffect`와 `setTimeout`을 이용한다.


## 스크롤 바 제거하기
- `블로그 포스트 상세 페이지`의 포스트 내용이 충분히 길어서 스크롤 바가 존재할 때, 수정 form을 띄워도 스크롤바가 그대로 존재하는 문제가 생겼다.
- 수정 form이 나타날 때 스크롤 바를 숨겨서 비 활성시키고, 수정 form이 사라진 후 스크롤 바를 다시 표시하면 된다.
- 수정 form이 나타나고 사라진 상태는 `isEditFormDisplayed`로 표현되므로, 해당 상태가 변경될 때마다 side effect를 주면 된다.
- 구현 예시
  ```js
  useEffect(() => {
    if (isEditFormDisplayed) { // 수정 form이 표시된 경우
      // body의 스크롤 바를 표시하지 않는다.
      document.body.style.overflowY = "hidden"; 

      // useEffect의 clean-up으로 overflow-y 속성을 제거해 원래 상태로 복구한다.
      return () => {
        document.body.style.removeProperty("overflow-y");
      };
    }
  }, [isEditFormDisplayed]);
  ```