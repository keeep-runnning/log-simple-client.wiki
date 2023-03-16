React Query가 제공하는 useQuery, useMutation, useInfiniteQuery를 React 컴포넌트에서 직접 사용하지 않고, hook들을 wrapping 하는 custom hook을 정의해 React Query의 기능을 사용했다.

- useMeQuery.ts

  ```ts
  import { useQuery } from "@tanstack/react-query";

  import apiClient, { ApiResponseError } from "../../utils/apiClient";
  import queryKeys from "../../utils/queryKeys";
  import { LoggedInMe, LoggedOutMe } from "../../types/auth";

  type LoadMeResponse = {
    id: number;
    username: string;
    email: string;
    shortIntroduction: string;
    introduction: string;
  };

  // query function
  async function loadMe(): Promise<LoggedInMe | LoggedOutMe> {
    try {
      const { data } = await apiClient.get<LoadMeResponse>("/auth/me");
      return {
        status: "loggedIn",
        myProfile: data,
      };
    } catch (error) {
      if (error instanceof ApiResponseError) {
        switch (error.statusCode) {
          case 401: {
            return {
              status: "loggedOut",
            };
          }
        }
      }
      throw error;
    }
  }

  // custom hook
  export default function useMeQuery() {
    return useQuery({
      queryKey: queryKeys.me,
      queryFn: loadMe,
    });
  }
  ```

단순히 useQuery를 감싸는 custom hook이더라도 별도로 정의해 사용하면 편하다.

- loadMe 같은 query 함수, mutation 함수를 컴포넌트 코드 파일에 작성하지 않아도 되고, 가장 관련 있는 useQuery와 한 파일에 작성할 수 있다.
- Query 관련 설정을 변경하거나, data를 변환하는 작업을 할 때 이 파일 안에서 모두 해결할 수 있다.

## 정리

간단히 useQuery를 사용하는 경우에도, custom hook으로 wrapping 해서 사용하면 유지보수하기 편하고 Query를 사용하는 React 컴포넌트 입장에서도 코드가 간결해진다.

## Reference

TkDodo's blog: Practical React Query
