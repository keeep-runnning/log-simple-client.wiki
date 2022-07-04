# React에서 재사용하기 편한 알림 만들기
> 개발하던 중 `Toast 알림 기능`이 필요했습니다. 라이브러리를 쓰는 대신, 직접 구현하기로 했습니다.

## 1. 직관적으로 생각 난 구현 방식

### 구현 예시
```jsx
const ComponentUsingNotifications = () => {
  const [notifications, setNotifications] = useState([]);
  ...
  return (
    <>
      ...
      {notifications.map(
        notification => <Notification key={notification.id} notification={notification} />
      )}
      ...
    </>
  );
};
```
- 위의 코드 예시처럼, `알림을 사용하는 컴포넌트`마다 `알림 목록 상태 관리`와 `알림 목록을 렌더링`하는 코드를 작성해 알림을 사용할 수 있다.

### 단점
알림을 사용하는 컴포넌트마다 **반복적으로** `알림 목록 상태 관리`와 `알림 목록을 렌더링`하는 코드를 작성해주어야 한다. (알림은 앱 전반적으로 자주 쓰이는 기능이다.)


## 2. 코드 반복 줄이기: 알림 로직을 전역적으로 처리

### 아이디어
- `알림을 사용하는 컴포넌트`마다 `알림 목록 상태 관리`와 `알림 목록을 렌더링`하는 코드를 반복적으로 작성해야 하는 것을 피하려고 알림 로직을 **전역적으로** 처리하기로 했다.
- `알림 목록 상태`를 `Recoil`을 이용해 **전역 상태로 관리**한다.
  - 예시
  ```js
  export const notificationsState = atom({
    key: "notificationsState",
    default: []
  });
  ```
- `알림 목록 렌더링`을 담당하는, `GlobalNotifications`라는 **전역 컴포넌트**를 하나 둔다.
  - 전역 컴포넌트: `React-Router`의 라우팅과 상관없이 항상 렌더링
  - 예시
  ```js
  const Notifications = () => {
    // 전역 알림 목록 상태 구독
    const notifications = useRecoilValue(notificationsState);

    return (
      <ul>
        {notifications.map(notification => (
          <li key={notification.id}>
            <Notification notification={notification} />
          </li>
        ))}
      </ul>
    );
  };

  const GlobalNotifications = () => {
    return createPortal(<Notifications />, document.getElementById("notifications"));
  };
  ```
- 이제, `알림을 사용하는 컴포넌트`에서 단순히 `전역 알림 목록 상태`에 **알림을 추가해** 알림을 표시할 수 있다.
- `전역 알림 목록 상태`를 변경하는 함수를 제공하는 `useNotifications` custom hook을 만들어 편의성을 높인다.
  - 예시
  ```js
  const ComponentUsingNotifications = () => {
    const { notify } = useNotifications();
    // notify를 호출하면 알림이 표시된다.
    ...
  };  
  ```


## 3. 알림을 생성한 URL 내에서만 해당 알림을 유지하기

### 문제점
- 알림 로직을 **전역적으로 처리**했기 때문에, 페이지 이동 시 직전 페이지에서 생성한 알림이 사라지지 않고, 유지되는 문제가 발생했다.
  - 예를 들면, 설정 페이지에서 유저 이름 변경에 성공한 경우
    1. 유저 이름 변경 성공 토스트 알림이 표시된다.
    2. 유저가 홈으로 이동하는 링크를 클릭한다.
    3. 홈으로 이동해도, 유저 이름 변경 성공 토스트 알림이 그대로 유지된다.

### 문제 해결 아이디어
- `URL`이 변경될 때마다 `전역 알림 목록 상태`를 초기화시킨다. 
  - 유저가 링크를 클릭해 다른 페이지로 이동한다면, `전역 알림 목록 상태`가 초기화되어 직전 페이지에서 생성한 알림이 사라질 것이다.

### 구현 예시
```jsx
const GlobalNotifications = () => {
  const location = useLocation();
  
  // clearNotifications: 전역 알림 목록 상태를 초기화시키는 함수
  const { clearNotifications } = useNotifications();

  useEffect(() => {
    return clearNotifications;
  }, [location]);

  return createPortal(<Notifications />, document.getElementById("notifications"));
};
```
- `useEffect`의 `clean-up`으로 `전역 알림 목록 상태를 초기화시키는 함수`를 등록해, `URL`이 변경될 때마다 `전역 알림 목록 상태`를 초기화시킨다.
  - `React Router`의 공식문서에서 `useLocation`는 `current location`이 변경되었을 때마다 어떤 `side effect`를 발생시키고 싶을 때 유용하다고 설명하고 있다.


## 4. 버그 수정: 다른 페이지로 이동하면서(URL 변경하면서) 알림 표시하기

### 문제점
- 다른 페이지로 이동하면서 알림을 표시하는 경우, **알림이 제대로 표시되지 않는 문제가 발생했다.**
  - 예시: 로그인 폼 화면에서 로그인 성공한 경우, 유저의 홈으로 이동하여 로그인 성공 토스트 알림을 표시하고 싶은 경우

### 원인 파악
- 알림을 생성한 `URL` 내에서만 유지하기 위해서, `URL`이 변경될 때마다 `전역 알림 목록 상태`를 초기화한 것이 문제였다.
  - 예시: 로그인 성공 시
    1. 로그인 폼 컴포넌트에서 로그인 성공 시 수행해야 할 로직을 수행한다.
       - 유저의 홈으로 이동
       - 로그인 성공 알림 표시(`전역 알림 목록 상태`에 알림 추가)
    2. URL이 변경되고, `전역 알림 목록 상태`가 초기화된다.
       - 로그인 폼 컴포넌트에서는 분명히 `로그인 성공 알림`을 띄웠지만, URL 변경에 의해 `전역 알림 목록 상태`가 초기화되어 `로그인 성공 알림`이 화면에 표시되지 않는다.

### 문제 해결 아이디어
- 직전 페이지에서 알림을 표시해도, `URL`이 변경될 때마다 `전역 알림 목록 상태`를 초기화했기 때문에 알림이 표시되지 않았다.
- 직전 페이지에서 알림을 표시하는 대신, **이동 후 페이지에서 알림을 표시**하면 될 것 같다.
- 직전 페이지가 아닌 이동 후의 페이지에서 알림을 표시하기 위해서는, 직전 페이지에서 다음 페이지로 알림 정보를 전달할 수 있어야 한다.
  - `React Router`가 제공하는 `location`의 `state`를 이용하면 직전 페이지에서 다음 페이지로 데이터를 전달할 수 있다.
  - `React Router`가 제공하는 `navigate`를 호출하면서 `option`에 `state`를 설정하면, 다음 페이지로 이동하면서 데이터를 전달할 수 있다.

### 구현 상세
- 직전 페이지에서는, 다른 페이지로 이동 후에 띄울 알림 데이터를 `state`에 담는다.
  - `useNavigate` hook(`React Router`가 제공)이 반환하는 `navigate`를 이용하면 된다.
  - 다른 페이지로 이동하면서 알림 데이터를 전달하는 `custom hook`을 만들어 편의성을 향상한다.
    ```js
    const { redirectThenNotifySuccess } = useNotificationsWithRedirect();

    // 사용 예시
    redirectThenNotifySuccess({
      to: pageUrl.getUserHomePageUrl(username),
      replace: true,
      content: "로그인되었습니다."
    });
    ```
- `URL`이 변경될 때마다, `clean-up 함수`로 `전역 알림 목록 상태`를 초기화한 이후에, `location.state`를 참조해 알림을 표시한다.
  ```jsx
  const GlobalNotifications = () => {
    const navigate = useNavigate();
    const location = useLocation();
    const { notify, clearNotifications } = useNotifications();

    useEffect(() => {
      const { state, pathname, search } = location;
      const notification = state?.notification;
      
      // URL이 변경되었을 때 location.state에 notification 정보가 존재하면
      if(notification) {
        
        // 알림을 표시한다.
        notify(notification);
        
        // location.state를 초기화한다.
        navigate(pathname + search, { replace: true });
        
        /* 
          clean-up을 등록하지 않아, 
          이번 경우에만 페이지 이동 시(어차피 동일한 페이지로 이동) 
          전역 알림 목록 상태를 초기화하지 않는다.
          
          위에서 location.state를 초기화시키기 위해 navigate를 호출했기 때문에
          location 값이 변경된다. 하지만 띄운 알림이 사라지면 안 되므로
          전역 알림 목록 상태를 초기화하는 clean-up을 등록하지 않았다.
        */
        return;
      }

      // clean-up: 전역 알림 목록 상태를 초기화
      return clearNotifications;
    }, [location]);

    return createPortal(<Notifications />, document.getElementById("notifications"));
  };
  ```
  - 유의 사항: 알림을 표시하고 나서 `location.state`를 초기화시켜야 한다.
    - 초기화시키지 않으면 웹 브라우저의 `뒤로 가기/앞으로 가기` 혹은 `새로고침`으로 해당 페이지로 이동하면 알림이 반복해서 표시되는 문제가 발생한다.
    - 구현 시 동일한 `URL`로, `replace` option과 함께 `navigate`를 호출해서 `location.state`를 초기화했다.


## 결과
- 알림을 표시하기 위해 `알림이 필요한 컴포넌트`마다 `알림 목록 상태 관리`와 `알림 목록을 렌더링`하는 코드를 **반복적으로 작성할 필요가 없어졌다.**
- 다음과 같은 custom hook을 통해 알림을 쉽게 표시할 수 있게 되었다.
  ```js
  // 그냥 알림 표시할 때 사용
  const { 
    notify,
    notifyInfo,
    notifySuccess,
    notifyWarning,
    notifyDanger,
    clearNotifications
  } = useNotifications();

  // URL 변경 후(페이지 이동 후) 알림을 표시할 때 사용
  const {
    redirectThenNotifyInfo,
    redirectThenNotifySuccess,
    redirectThenNotifyWarning,
    redirectThenNotifyDanger
  } = useNotificationsWithRedirect();
  ```


## 겪었던 시행착오
- `URL` 변경(`location` 객체 변경)이 아닌, `Router`에 의해 새로운 페이지가 `mount` 되고 `unmount` 되는 것을 기준으로 알림을 유지하는 시도를 했었다.
  - `/users/test-user1` 과 `/users/test-user2`와 같이 URL 파라미터 값만 다르고 **동일한 페이지**를 오가는 경우, **동일한 페이지**이므로 **알림이 공유되는 문제**가 발생했었다.
  - 그래서 `URL`을 기준으로 알림을 유지하는 방식을 선택했다.
