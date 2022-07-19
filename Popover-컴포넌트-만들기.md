> Popover 컴포넌트를 직접 만들면서 공부한 내용을 기록.



## Popover 컴포넌트


### 상태
- `open`: Popover가 열린 상태, 즉 내용이 화면에 표시되는 상태
- `closed`: Popover가 닫힌 상태, 즉 내용이 숨겨진 상태


### 상태 변경을 일으키는 요인
- `closed` -> `open` 
  - 토글 버튼을 클릭해야 한다.
- `open` -> `closed` 
  - 토글 버튼을 클릭해야 한다.
  - Popover를 제외한 영역을 클릭해야 한다.


### 구현 방법
- 일단, 토글 버튼에 Popover의 상태를 토글 하는 click event handler를 등록해준다.
- React 공식 문서(접근성 관련 파트)에서 Popover의 구현 방법을 설명하고 있어 참고했다.
  - Outside click pattern
  - blur와 focus 이벤트 이용해 구현
#### Outside click pattern
Popover가 열린 상태에서 Popover가 아닌 영역을 클릭하면, `closed` 상태로 변경하는 함수를 window 객체의 click event handler로 등록하는 방식이다.
  - Popover를 제외한 영역을 클릭했을 때, Popover를 닫는 기능을 구현하는 것이다.
  - Popover 컴포넌트가 mount 될 때, window 객체에 click event handler를 등록한다.
  - Popover 컴포넌트가 unmount될 때, window 객체에 등록했던 click event handler를 제거한다.
    - Popover 컴포넌트가 unmount된 이후에는 불필요하므로 제거한다.
##### 단점
- 키보드의 `tab`을 이용해 다른 UI 컴포넌트로 이동해도, Popover가 그대로 열려있다.
#### blur와 focus 이벤트 이용해 구현
- Popover 컴포넌트에 blur event handler와 focus event handler를 등록한다.
- focus 이벤트가 발생하기 전에는, 항상 blur 이벤트가 발생한다.
- 새 focus 이벤트가 발생하기 전에, Popover 컴포넌트에 blur 이벤트가 발생하면 Popover를 즉시 닫지 않고, `setTimeout`을 이용해 `closed` 상태로 변경하도록 **스케줄링만 해둔다.**
  - 새 focus 이벤트가 Popover 컴포넌트 내부에서 발생한 경우에는 `closed` 상태로 변경하는 것을 취소할 수 있어야 하기 때문이다.
- Popover 컴포넌트에 focus 이벤트가 발생하면, focus 이벤트 발생 전 Popover 컴포넌트의 blur event handler에서 `closed`로의 상태 변경을 스케줄링한 것을 `clearTimeout`으로 취소한다.
- Outside click pattern과 달리 `tab`을 이용해 다른 UI 컴포넌트로 이동하면, Popover가 focus를 잃고, 닫힌다.
##### 흐름 1: 다른 컴포넌트로 focus가 이동한 경우
1. Popover 컴포넌트가 열린 상태이다.
2. 사용자에 의해 다른 UI 컴포넌트로 focus 이동한다.
    - 새 focus 이벤트 발생 직전, Popover 컴포넌트의 blur event handler에 의해 Popover 컴포넌트의 상태가 `closed`로 변경되는 것을 스케줄링한다.
3. 새 focus 이벤트가 다른 UI 컴포넌트에서 발생한다.
4. Popover 컴포넌트가 닫힌다.
##### 흐름 2: Popover 컴포넌트에 focus가 유지되는 경우
1. Popover 컴포넌트가 열린 상태이다.
2. 사용자에 의해 focus가 Popover 내에서 변경된다.
    - 예를 들면, Popover 내의 한 메뉴에서 다른 메뉴로 focus 이동하는 경우
    - 새 focus 이벤트 발생 직전, Popover 컴포넌트의 blur event handler에 의해 Popover 컴포넌트의 상태가 `closed`로 변경되는 것을 스케줄링한다.
3. 새 focus 이벤트가 Popover 내에서 발생하고, focus event handler에 의해 `closed`로의 상태 변경이 취소된다.
4. Popover 컴포넌트가 닫히지 않고, 열린 상태로 유지된다.


### 구현 상세
blur와 focus 이벤트를 이용해 구현하기로 했다.
```jsx
const Popover = () => {
  // Popover 컴포넌트가 열린 상태인지, 닫힌 상태인지 나타내는 상태.
  const [isOpen, setIsOpen] = useState(false);
  
  // timerId를 Ref를 이용해 관리한다.
  /* 
    Ref:
    rendering을 trigger 하지 않고(state로 관리하지 않고), 
    정보를 컴포넌트 내에서 관리하고 싶을 때 Ref를 사용하면 된다.
  */
  const timerId = useRef();

  // toggle button click event handler
  const handlePopoverToggle = useCallback(() => {
    setIsOpen(prevIsOpen => !prevIsOpen);
  }, []);

  // Popover blur event handler
  const handlePopoverBlur = useCallback(() => {
    /* 
      즉시 isOpen을 false로 설정하지 않고, setTimeout을 이용해 스케줄링만 한다.
      만약, Popover 내부에서 focus event가 발생하면, 상태변화를 취소할 수 있다.
    */ 
    timerId.current = setTimeout(() => {
      setIsOpen(false);
    });
  }, []);

  // Popover focus event handler
  const handlePopoverFocus = useCallback(() => {
    // Popover 내부에서 focus 이벤트가 발생하면, 상태변화를 취소한다.
    clearTimeout(timerId.current);
  }, []);

  ...

  return (
    <div onBlur={handlePopoverBlur} onFocus={handlePopoverFocus}>
      <button onClick={handlePopoverToggle}>toggle button</button>
      <nav>   
        ...
      </nav>
    </div>
  );
};
```


### 상태를 기반으로, 실제로 Popover를 열고 닫기

#### 방법 1. 컴포넌트의 `return`문에 상태에 따른 UI를 선언하기
- `open` 상태이면 Popover를 열라고 선언한다.(즉, Popover 메뉴 리스트를 render 하라고 선언한다.)
- `closed` 상태이면 Popover를 닫으라고 선언한다.(즉, Popover 메뉴 리스트를 render 하지 않도록 선언한다.)
- unmount되는 요소에 애니메이션을 적용하기 애매하다.
  - closed 상태가 되어 Popover 내용물(Popover 메뉴 리스트) UI가 unmount되면, transition이나 animation이 수행되기 전에 바로 사라진다.
#### 방법 2. `css` 이용하기
- Popover 내용물이 열리고(나타나고) 닫히는(사라지는) 것을 `opacity`, `visibility` 속성의 `transition`을 이용해 처리한다.
  - 초기 상태는 닫힌 상태이다.
- 추가적으로, 열릴 때 `slide-down` 효과를 넣고, 닫힐 때 `slide-up` 효과를 줄 수 있다.
  - `transform-translateY`를 이용한다.
##### 왜 `opacity`와 `visibility`를 함께 `transition` 해야 할까?
- 사실 `opacity` 속성만 `transition` 해도 잘 동작하는 것처럼 보인다.
  - 하지만 `opacity` 속성을 `0`으로 설정하는 것은 **요소를 숨기지 않고, 투명하게 만들 뿐**이다. 만약 Popover 메뉴 리스트에 클릭 가능한 링크가 있다면, 클릭 가능하다.
- 실제로 요소를 숨기기 위해서는 `visibility` 속성도 `transition` 해야 한다.
  - `visibility` 속성: 문서의 레이아웃을 변경하지 않고 요소를 숨기거나 표시한다.
- `opacity`와 `visibility`를 함께 `transition`하면, 나타나고 사라지는 것을 표현할 수 있다.
   - `opacity`만 `transition`하면, 실제로 요소가 숨겨지지 않는 문제가 발생한다.
     - 눈으로 볼 때는 사라지고 나타나는 것 같지만, 사실 투명해지고 불투명해지는 것일 뿐이다.
     - 그래서 `visibility`를 같이 사용한다.
   - 그럼 `visibility`만 `transition` 하면 될 것 같은데?
     - `visibility`만 `transition`하면 **부드럽게 나타났다가 사라지는 효과**를 줄 수 없다.
     - 그래서 `opacity`를 같이 사용한다.
   - 그럼 `visibility`는 `transition` 안 해도 되나?
     - `visibility`를 `transition` 하지 않으면 즉시 나타나고 즉시 사라진다.
     - `opacity`와 같이 쓰려면, `visibility`도 `transition` 해야 자연스럽다.
     - `visibility`를 `transition` 하면, 즉시 나타나고, transition duration 이후 사라진다.
       - 테스트 해 본 결과, 나타날 때는 즉시 나타나지만, 사라질 때는 transition duration 이후 사라진다.
       - `opacity`도 같이 `transition`하면 부드럽게 나타나고 사라지게 할 수 있다.

#### 구현 상세
- 첫 번째 방법은 Popover 내용물이 사라질 때 애니메이션을 주기 애매해서, 두 번째 방법인 css를 이용하는 방식으로 구현했다.
- `emotion.js`(css-in-js) 이용
```jsx
return (
  <div 
    onBlur={handlePopoverBlur} 
    onFocus={handlePopoverFocus} 
    css={css`position: relative;`}
  >
    <button onClick={handlePopoverToggle}>toggle button</button>
    <nav css={theme => css`
        position: absolute;
        min-width: max-content;
        right: ${theme.spacing[1]};
        transform: translateY(60%);
        opacity: 0;
        visibility: hidden;
        transition: transform 150ms ease-in, opacity 150ms ease-in, visibility 150ms ease-in;
        ${isOpen && css`
          transform: translateY(15%);
          opacity: 1;
          visibility: visible;
        `}
        ...
      `}
    >
      ...
    </nav>
  </div>
);
```
- 초기 상태: 닫힌 상태
  - opacity: 0
  - visibility: hidden
  - transform: translateY(60%)
    - 상대적으로 아래쪽에 위치
- 열린 상태
  - opacity: 1
  - visibility: visible
  - transform: translateY(15%)
    - 상대적으로 위쪽에 위치
