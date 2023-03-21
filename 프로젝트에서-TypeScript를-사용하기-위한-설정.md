1. `@babel/preset-typescript` 추가

   - `preset-typescript`만 babel 설정에 추가하면, 타입스크립트 코드를 자바스크립트로 변환해 준다.

   - babel은 tsc와 달리 type checking을 수행하지 않고 트랜스파일만 수행한다.

   - 이 설정만으로도 타입스크립트를 이용해 개발할 수 있고, build 할 때 babel이 자바스크립트로 변환해 준다. 하지만 **build 할 때, 개발 서버를 실행할 때, type checking을 수행하지 않는다.**

   - 따라서 type checking을 위해 별도의 설정이 필요하다.

2. `fork-ts-checker-webpack-plugin` 추가

   - tsc 또는 fork-ts-checker-webpack-plugin 등을 통해 babel의 트랜스파일과 별도로 type checking을 수행할 수 있다.

   - 별도의 프로세스에서 type checker를 실행시켜, 빠른 type checking을 수행하는 fork-ts-checker-webpack-plugin을 사용하기로 했다.

   - type checking을 위해 `fork-ts-checker-webpack-plugin`, `typescript` 패키지를 설치하고 `tsconfig.json` 파일을 작성한다.

   - `npx tsc --init`을 통해 만들어지는 기본 옵션을 사용하고, 추가로 필요한 옵션을 설정한다.

     - 기본 옵션

     ```json
     {
       "compilerOptions": { 
         "target": "es2016",
         "module": "commonjs",
         "esModuleInterop": true,
         "forceConsistentCasingInFileNames": true,
         "strict": true,
         "skipLibCheck": true
       }
     }
     ```

   - 최종 `tsconfig.json` 파일

     ```json
     {
       "compilerOptions": {
         "target": "ES2022",
         "jsx": "react-jsx",
         "jsxImportSource": "@emotion/react",
         "module": "ES2022",
         "moduleResolution": "node",
         "noEmit": true,
         "isolatedModules": true,
         "esModuleInterop": true,
         "forceConsistentCasingInFileNames": true,
         "strict": true,
         "skipLibCheck": true
       },
       "include": ["src"]
     }
     ```

     - `"jsx": "react-jsx"`
       - jsx를 사용하기 위해 설정해야 한다.
       - `"jsx": "react"`를 사용하면 jsx를 사용하는 모든 파일에 `import React from "react";`를 추가해야 한다.
       - `"jsx": "react-jsx"`를 사용하면 `import React from "react";`가 없어도 jsx를 사용할 수 있다.

     - `"moduleResolution": "node"`
       - 이 옵션을 설정하지 않으면 `import { Route, Routes } from "react-router-dom";` 처럼 `Non-relative module을 import`를 할 때, 모듈을 못 찾는다.

     - `"noEmit": true`
       - type checking만 하고 실제 트랜스파일은 babel을 사용할 것이다.

     - `"isolatedModules": true`
       - TypeScript 문서에서, babel 같은 외부 트랜스파일러가 안전하게 트랜스파일 할 수 있도록 `"isolatedModules": true` 옵션을 사용하는 것을 권장하고 있다.
