> client와 server를 따로 개발하면서 접하게 된 `CORS`에 대해 검색, 공부한 내용을 기록.  



## 상황
- `log-learn-client`와 `log-learn-server`를 별도로 개발하고 있다.
- 로컬에서 `client`와 `server`를 연동해 개발하려고 한다.
  - 예시
    - `client`는 `http://localhost:3000`에서 실행시킨다.
    - `server`는 `http://localhost:8080`에서 실행시킨다.
    - `client`에서 `axios` 등을 이용해 `server`에 요청을 보내면, 웹 브라우저의 console에 `CORS` 관련 에러 로그가 출력된다.



## CORS
> `CORS(Cross-Origin Resource Sharing)`: `Origin`이 다른 곳(서버)에 리소스를 요청하고 받아와서 사용하려면, 그 서버에서 받은 `특별한 헤더`가 필요하다는 `정책`

- `CORS`는 `웹 브라우저`와 관련 있는 정책이다.
  - `서버-서버 간 통신`과는 **관련이 없다.**
  - `웹 브라우저-서버 간 통신`에서 만날 수 있는 문제이다.

- 웹 환경에서는, 기본적으로 같은 `Origin`로만 리소스를 요청할 수 있다.
  - `SOP(Same-Origin Policy)`라고 한다.
  - 하지만, 웹 환경에서 다른 `Origin`의 리소스를 사용해야 하는 경우가 많아졌기에, 예외적으로 다른 `Origin`의 리소스를 가져와 사용하는 것을 허용하는 경우가 있다.
    - 그 예외적인 경우 중 하나가 `CORS` 정책을 지킨 경우이다.
    - `CORS` 정책을 지킨 경우, 다른 `Origin`으로부터 리소스를 받아와 사용할 수 있다.
  - 즉, 다른 `Origin`에 리소스를 요청해 `SOP`를 위반하더라도, `CORS` 정책만 지킨다면, 예외적으로 다른 `Origin`의 리소스를 받아와 사용할 수 있다.

- 다른 `Origin`에게 리소스를 요청할 때 지켜야 할 정책을 만든 이유는 `보안상의 이유`라고 한다.


### Origin
- `도메인`, `프로토콜`, `포트`에 의해 결정된다.
- `http://localhost:3000`(client), `http://localhost:8080`(server)는 `포트`가 다르기 때문에 다른 `Origin`이다.
- `http://localhost:3000`에서 `JavaScript`를 통해(`fetch`, `axios` 등을 활용해서) `http://localhost:8080`에 요청을 보내면, `Origin`이 다르기 때문에 `웹 브라우저`가 응답받더라도 `CORS` 정책 위반이라고 판단하는 경우, 그 응답을 사용할 수 없다.


### 동작 방식

#### 웹 브라우저의 판단
웹 브라우저는 `Origin이 다른 곳에 요청을 보낼 때`(`Cross-Origin Request`라고 함) `CORS` 정책을 지켰는지 아닌지 어떻게 판단할까?
1. `Cross-Origin Request` 시, `웹 브라우저`는 Request의 `Origin 헤더`에 `요청을 보내는 Origin`을 담아서 요청한다.
2. 서버에 `CORS` 관련 설정이 되어있다면, Response의 `Access-Control-Allow-Origin 헤더`에 `요청된 리소스에 접근 가능한 Origin`을 담아서 응답한다.
3. 응답을 받은 `웹 브라우저`는 자신이 요청할 때 담은 `Origin 헤더` 값과 서버가 보내준 응답의 `Access-Control-Allow-Origin 헤더` 값을 비교해 `CORS` 정책을 지켰는지 판단한다.
   - `Origin 헤더` 값이 `Access-Control-Allow-Origin 헤더`에 포함되지 않으면 `CORS` 위반이다.


#### 세 가지 시나리오
##### Simple Request
- 특정 요건을 만족하는 `Cross-Origin Request`인 경우
  - **(사용하려는 HTTP method가 `GET`, `HEAD`, `POST`인 경우)** `and` **(`Accept` 등 정해진 헤더만 사용한 경우)**
- `Preflight` 요청(예비 요청) 없이 바로 요청을 보낸다.
- 흐름
  1. 웹 브라우저가 `Origin 헤더`에 요청을 보내는 `Origin`을 담아서 `Cross-Origin Request`를 보낸다.
  2. 서버는 `HTTP Request Message`의 `Origin 헤더`를 확인해, 해당 요청을 받아들이기로 설정된 상태라면, `Access-Control-Allow-Origin` 헤더를 `HTTP Response Message` 추가해 응답한다.
  3. 웹 브라우저가 `Access-Control-Allow-Origin` 응답 헤더를 확인했는데, 요청의 `Origin 헤더`가 포함되었다면, 가져온 리소스를 정상적으로 사용할 수 있다. 그렇지 않다면, 에러 로그가 출력될 것이다.
##### Preflight Request
- `Simple Request`의 요건에 맞지 않는 `Cross-Origin Request`인 경우
  - `GET`, `POST` 이외의 `HTTP Method`를 사용할 수 있다.
  - 일반적으로 자주 만날 수 있는 `case`
- `Options HTTP Method`를 이용해 **예비 요청**을 보낸다. 
  - 본 요청을 보내기 전에 `웹 브라우저` 스스로 해당 요청을 보내는 것이 안전한지 확인하는 것이다.
- 흐름
  1. `본 요청에서 사용할 메서드 정보(Access-Control-Request-Method)`, `본 요청에서 사용할 헤더 목록(Access-Control-Request-Headers)`, `Origin` 정보를 헤더에 담아서 서버로 `예비 요청`을 보낸다.
  2. 서버는 설정에 따라, `요청을 허용할 Origin(Access-Control-Allow-Origin)`, `본 요청에서 허용할 메서드 정보(Access-Control-Allow-Methods)`, `본 요청에서 허용할 헤더 목록(Access-Control-Allow-Headers)`, `예비 요청을 생략 가능한 기간(Access-Control-Max-Age)` 등의 헤더가 담긴 응답을 `200 OK` 상태 코드와 함께 응답한다.
  3. 서버가 준 응답을 바탕으로, `웹 브라우저`가 **본 요청**을 보낼 수 있다고 판단하면 **본 요청**을 보낸다.
  4. 이후 과정은 `Simple Request`와 동일하다.
     - 예비 요청이 성공적이어도, 서버는 **본 요청**에 대한 응답에도 `Access-Control-Allow-Origin` 헤더를 포함해 응답해야 한다.
##### Credentialed Request(인증 정보를 포함한 요청)
- `JavaScript`로 다른 `Origin`에게 리소스를 요청하는 경우, `쿠키`나 `인증 관련 헤더`를 **함부로 요청에 담지 않는다.**
  - 보통, 요청할 때 쿠키는 함께 전송되는데 `Cross-Origin Request`의 경우는 예외이다.
- <u>인증 정보를 포함해서 `Cross-Origin Request`를 하려면</u> `fetch`나 `axios`에 별도의 설정을 해주어야 한다.
  - `fetch`의 `credentials` 옵션을 `"include"`로 주어야 한다.
  - `axios`의 `withCredentials` 옵션을 `true`로 주어아 한다.
- 제약사항 
  - 서버는 응답할 때, `Access-Control-Allow-Origin` 헤더 값으로 `*`(모든 `Origin` 허용)을 설정할 수 없다. 명확한 `Origin`을 지정해서 응답해야 한다.
  - 서버는 응답할 때, 값이 `true`인 `Access-Control-Allow-Credentials` 헤더를 포함해야 한다.


### 해결방안
- 서버에서 CORS 관련 헤더를(`Access-Control-Allow-Origin` 등) 포함해 응답하도록 설정하면 된다.
- 서버언어/프레임워크마다 CORS 관련 설정을 하는 방법을 제공한다.
  - `Node.js/Express`의 경우 `cors 미들웨어`를 사용하면 된다.



## CORS 문제 해결

### client(`log-learn-client`) 설정
- `Cross-Origin Request`시, 쿠키도 함께 전송하기 위해 `axios`에 관련 설정을 한다.
  - `withCredentials` 옵션을 `true`로 둔다.
  ```js
  const apiClient = axios.create({
    baseURL,
    withCredentials: true
  });
  ```

### server(`log-learn-server`) 설정
- CORS 관련 헤더를 포함해서 응답하도록, `cors 미들웨어`를 등록한다.
  - `app.js`에 `cors 미들웨어` 설정
  ```js
  const cors = require("cors");
  
  app.use(cors({
    origin: true,
    credentials: true
  }));
  ```
  - `origin` 옵션을 `true`로 설정
    - `Access-Control-Allow-Origin` 헤더를 설정하는 옵션
    - 일단, 인증 정보를 함께 전달하면서 `Cross-Origin Request` 하길 원하기 때문에 `*`로 설정할 수 없음.
    - `true`로 주면, HTTP Request Message의 `Origin` 헤더 값을 그대로 넣어준다.
      - 일단 개발환경에서 `true`로 간단히 설정하고, 배포할 때 client의 주소가 확정되면 그때 명확하게 설정한다.
  - `credentials` 옵션을 `true`로 설정
    - `Access-Control-Allow-Credentials` 헤더를 설정하는 옵션
    - 인증 정보를 함께 전달하면서 `Cross-Origin Request` 하길 원하기 때문에 `Access-Control-Allow-Credentials` 헤더 값이 `true`로 설정되도록, `credentials` 옵션을 `true`로 설정한다.



## 참고문헌(References)
- [Cross-Origin Resource Sharing (CORS)](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)
- [CORS](https://ko.javascript.info/fetch-crossorigin)
- [CORS는 왜 이렇게 우리를 힘들게 하는걸까?](https://evan-moon.github.io/2020/05/21/about-cors/)
