## 문제

자바스크립트를 사용할 때 `.png`, `.svg`, `.jpg`, `.jpeg`, `.gif` 등을 모듈로 load 할 수 있도록 `webpack`을 설정했기 때문에, `import logoImage from "../assets/logo.png";` 처럼 이미지를 import 하는 데 문제가 없었고 잘 동작했다.

하지만 타입스크립트를 적용 후, 이미지를 import 할 때 "**모듈을 찾을 수 없거나, 해당 모듈의 타입 선언이 없다**"는 에러가 발생했다.

## 해결

`.d.ts` 확장자로 끝나는 declaration file을 만들고, 이미지 형태의 모듈을 선언하면 된다.

- `import-assets.d.ts`

  ```ts
  declare module "*.png" {
    const src: string;
    export default src;
  }

  declare module "*.svg" {
    const src: string;
    export default src;
  }

  declare module "*.jpg" {
    const src: string;
    export default src;
  }

  declare module "*.jpeg" {
    const src: string;
    export default src;
  }

  declare module "*.gif" {
    const src: string;
    export default src;
  }
  ```

이제 `import logoImage from "../assets/logo.png";`에서 에러가 발생하지 않는다.
