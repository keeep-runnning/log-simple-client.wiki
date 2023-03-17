## 기존코드

```ts
...

async function login({
  email,
  password,
}: LoginCredential): Promise<LoggedIn | InvalidCredential> {
  try {
    // apiClient는 axios 인스턴스이다.
    const { data } = await apiClient.post<LoginResponse>("/auth/login", {
      email,
      password,
    });
    return {
      status: "loggedIn",
      myProfile: data,
    };
  } catch (error) {
    /*
      TypeScript에서 catch의 error는 unknown 타입이다. 
      타입을 narrowing 해서 사용하면 된다.

      axios가 만든 error이면서, 서버로부터 응답을 받은 경우만 처리하고 싶어서
      아래와 같은 if 문을 작성했다.

      참고로 axios에서
        error.response가 존재하면 status code가 2XX가 아닌 응답을 서버로부터 받았음을 의미한다.
        error.request만 있으면, 요청했지만 응답을 못 받은 경우를 의미한다.
        그 외는 요청하는 동안 문제가 발생한 경우이다.
    */
    if (isAxiosError<ApiErrorResponse>(error) && error.response) {
      ...
    }

    // 처리할 수 없는 에러는 다시 던진다.
    throw error;
  }
}
```

- 서버로부터 응답을 받았고 axios가 에러를 발생시킨 경우, 에러 처리를 하기 위해 매번 `isAxiosError<ApiErrorResponse>(error) && error.response`를 확인한다.

  - isAxiosError는 error가 AxiosError 타입인지 체크하는 함수이다.

  - ApiErrorResponse는 서버가 4XX, 5XX 등의 에러 응답을 했을 때, Response Body에 담긴 데이터를 의미하는 타입이다.

  - AxiosError 타입의 객체가 response 프로퍼티를 가지면, 서버로부터 응답을 받았다는 의미이다.

## 불편했던 점

매번 `isAxiosError<ApiErrorResponse>(error) && error.response`를 체크하는 것이 불편했다.

## 개선: axios interceptor와 custom error class 사용하기

- api 요청을 한 후, 에러 응답을 받았을 때 발생시킬 ApiResponseError class를 작성한다.

  ```ts
  export class ApiResponseError extends Error {
    readonly statusCode: number;
    readonly fieldValidationResults: ApiFieldValidationResult[];

    constructor(
      message: string,
      statusCode: number,
      fieldValidationResults: ApiFieldValidationResult[] = []
    ) {
      super(message);
      this.name = this.constructor.name;
      this.statusCode = statusCode;
      this.fieldValidationResults = fieldValidationResults;
    }
  }
  ```

- axios interceptor를 이용해 응답을 가로채고, 서버로부터 에러 응답을 받고 axios가 AxiosError 타입의 에러를 발생시킨 경우, 클라이언트 코드에서 사용하기 편하도록 ApiResponseError 객체를 생성해서 던진다.

  ```ts
  // apiClient는 axios 인스턴스이다.
  apiClient.interceptors.response.use(
    (response) => response,
    (error) => {
      // error가 AxiosError 타입이고, 서버로부터 응답을 받은 경우.
      if (isAxiosError<ApiErrorResponse>(error) && error.response) {
        const {
          status,
          data: { errorMessage, errors },
        } = error.response;

        /*
          원래 error 객체가 아니라
          새로 ApiResponseError 타입의 객체를 만들어서 던진다.
        */
        return Promise.reject(new ApiResponseError(errorMessage, status, errors));
      }

      // 그 외의 경우.
      return Promise.reject(error);
    }
  );
  ```

- 이제, axios를 이용해 요청하는 코드에서는 error가 단지 ApiResponseError class의 인스턴스인지 체크하면 서버로부터 에러응답을 받았고 AxiosError가 발생한 경우인지 쉽게 체크할 수 있다.

  ```ts
  ...

  async function login({
    email,
    password,
  }: LoginCredential): Promise<LoggedIn | InvalidCredential> {
    try {
      const { data } = await apiClient.post<LoginResponse>("/auth/login", {
        email,
        password,
      });
      return {
        status: "loggedIn",
        myProfile: data,
      };
    } catch (error) {
      /*
        error가 ApiResponseError class의 인스턴스인 경우.
        즉, axios가 에러를 발생시켰고, 서버로부터 에러 응답을 받은 경우이다.
      */
      if (error instanceof ApiResponseError) {
        switch (error.statusCode) {
          case 401: {
            return {
              status: "invalidCredential",
              message: error.message,
            };
          }
        }
      }

      // 처리할 수 없는 에러는 다시 던진다.
      throw error;
    }
  }
  ```
