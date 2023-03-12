## 상황

클라이언트와 서버를 별도로 개발하고 있다.

로컬에서 `http://localhost:3000`에 webpack dev server를 실행시키고, `http://localhost:8080`에 express를 실행시켜 개발을 진행하고 있다.

클라이언트에서 axios를 이용해 서버에 요청을 보내면 웹브라우저의 console에 CORS 관련 에러 로그가 출력된다.

## CORS (Cross-Origin Resource Sharing) 정책

### Origin

- `도메인`, `프로토콜`, `포트`에 의해 결정된다.

- `http://localhost:3000`과 `http://localhost:8080`은 포트 번호가 다르기 때문에 다른 Origin이다.

### Cross-Origin Request

- 다른 Origin으로 요청을 보내는 것을 Cross-Origin Request라고 한다.

- `http://localhost:3000`에서 axios를 이용해 `http://localhost:8080`에 요청을 하는 것도 Cross-Origin Request이다.

### CORS

- 기본적으로 웹 환경에서 Cross-Origin Request를 통해 리소스를 받아와서 사용할 수 없다.

- 서버 측에서 Cross-Origin Request를 허가한다는 의미의 CORS 관련 헤더를 담아서 응답했고, 웹브라우저가 응답받고 문제가 없다고 판단했을 때 Cross-Origin Request가 허용된다. 이러한 정책을 CORS 정책이라고 한다.

- 웹브라우저와 관련된 정책이다.

- 서버와 서버 사이의 통신과 CORS는 관련이 없다.

### 동작 방식

1. Cross-Origin Request 할 때, 웹브라우저는 `Origin` 헤더에 `요청을 보내는 Origin`을 담아서 요청을 보낸다.

2. 서버에 CORS 관련 설정이 되어있다면, `Access-Control-Allow-Origin` 헤더에 Cross-Origin Request를 허용할 Origin 정보를 담아서 응답한다.

3. 응답받은 웹브라우저는 자신이 요청할 때 담은 `Origin` 헤더 값과 서버가 응답한 `Access-Control-Allow-Origin` 헤더 값을 비교해 CORS를 지켰는지 판단한다. `Origin` 헤더 값이 `Access-Control-Allow-Origin` 헤더에 들어있다면, js를 이용해 응답에 접근할 수 있고, 아니라면 에러가 발생한다.

Cross-Origin Request는 `안전한 요청`과 `그 외의 요청`으로 나눌 수 있고, 동작 방식이 다르다. `안전한 요청`인 경우, 바로 Cross-Origin Request를 보낸다. `그 외의 요청`은 사전 요청을 보낸 후, 문제가 없을 때 본래의 Cross-Origin Request를 보낼 수 있다.

## CORS 해결하기: 개발 환경에서 webpack dev server의 proxy 사용

CORS 문제가 발생했을 때 front-end 개발자는 개발 서버가 제공하는 proxy를 이용해 해결할 수 있다. 이때는 굳이 back-end에 추가적인 설정을 할 필요가 없다.

`http://localhost:3000`의 origin에서 `http://localhost:8080`으로 요청을 보냈을 때, 서버에 CORS 설정이 되어있지 않아서 에러가 발생했다.

이를 해결하기 위해 webpack dev server에 proxy 설정을 하고, proxy가 대신 서버에 요청을 하도록 만든다.

axios는 `http://localhost:8080`(서버)이 아닌, `http://localhost:3000`(webpack dev server, proxy)으로 요청을 보낸다. 따라서 이때의 요청은 Cross-Origin Request가 아니다. 요청받은 proxy는 클라이언트를 대신해서 `http://localhost:8080`으로 요청을 보낸 후, 응답받고, 해당 응답을 다시 웹브라우저에 전달한다. **proxy 서버로의 요청은 Cross-Origin Request가 아니라는 점**, **서버 간에는 CORS 정책이 없다는 점**을 활용한 방법이다.

- axios 설정
  
```ts
const apiClient = axios.create({
  // http://localhost:3000/api
  baseURL: "/api",
});
```

- webpack dev server 설정

```js
proxy: {
  "/api": { 
    target: "http://localhost:8080",
    pathRewrite: { "^/api": "" },
  },
},
```

`http://localhost:3000/api`로 시작하는 요청을 proxy 서버가 받으면 `http://localhost:8080`으로 요청을 보낸 후 받은 응답을 다시 웹브라우저로 반환한다.

`pathRewrite: { "^/api": "" }` 옵션 때문에 proxy가 `http://localhost:8080`(서버)로 요청을 보낼 때 `/api`를 제거한다.

axios가 proxy에 요청할 때 prefix `/api`를 `http://localhost:3000`에 굳이 붙인 이유는 **proxy가 필요한 요청과 아닌 요청을 구분하기 위해서이다.** 이러한 설정이 없다면 `http://localhost:3000`으로 가는 모든 요청은 서버로 전달된다.

예를 들면, `http://localhost:3000`에 단지 favicon을 요청했을 뿐인데 이를 서버에 위임해 버리는 문제가 발생한다. 이를 방지하기 위해서 `/api`를 `http://localhost:3000`에 붙여서 proxy가 필요한 요청을 구분했다.

## CORS 해결하기: 배포 환경에서 서버와 클라이언트에 CORS 설정하기

배포 환경에서는 webpack dev server를 사용하지 않을 것이므로 proxy를 쓸 수 없다.

express 기반의 서버에는 `cors 미들웨어`를 이용해 cors 설정을 한다.

기본적으로 Cross-Origin Request를 할 때, 쿠키가 함께 서버로 전송되지 않는다. 따라서 클라이언트에는 axios에 `withCredentials` 옵션을 true로 줘서 Cross-Origin Request를 할 때 쿠키도 함께 서버로 전송되도록 설정해야 한다. (물론 서버에서도 `Access-Control-Allow-Credentials: true`를 응답에 추가하도록 설정해야 한다.)

```ts
const apiClient = axios.create({
  baseURL: process.env.API_BASE_URL,
  withCredentials: true,
});
```
