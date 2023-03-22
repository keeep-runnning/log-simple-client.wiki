## Webpack 설정 파일

```js
const path = require("path");
require("dotenv").config();

// webpack.DefinePlugin을 사용하기 위해 import 했다.
const webpack = require("webpack");
/*
  html-webpack-plugin

  엔트리 역할을 할 html을 동적으로 생성해서 output 폴더에 담아주는 플러그인.
  동적으로 생성된 html은 bundling 된 js 파일 등 bundling 결과를 포함한다.
*/
const HtmlWebpackPlugin = require("html-webpack-plugin");
/*
  react-refresh-webpack-plugin

  webpack-dev-server만 사용할 경우, 파일을 변경하면 전체가 reloading 된다.
  ReactRefreshWebpackPlugin을 통해 변경된 컴포넌트만 reloading 한다.
*/
const ReactRefreshWebpackPlugin = require("@pmmmwh/react-refresh-webpack-plugin");
/*
  mini-css-extract-plugin

  bundling 된 js에 포함된 css를, 별도의 css파일로 추출한다.
  production mode에서 사용할 것이다.
*/
const MiniCssExtractPlugin = require("mini-css-extract-plugin");
/*
  css-minimizer-webpack-plugin

  추출된 css를 minify 한다.
*/
const CssMinimizerPlugin = require("css-minimizer-webpack-plugin");
/*
  fork-ts-checker-webpack-plugin

  별도의 프로세스에서 TypeScript type checker를 실행시켜
  더 빠르게 type checking을 해준다고 한다.
  babel이 TypeScript 코드를 JavaScript로 트랜스파일만 해주고, 
  type checking을 안 하므로, type checking을 위해 별도로
  fork-ts-checker-webpack-plugin을 사용했다.
*/
const ForkTsCheckerWebpackPlugin = require("fork-ts-checker-webpack-plugin");
/*
  terser-webpack-plugin

  JavaScript를 minify 하기 위해 terser를 적용하는 plugin.
  webpack 5는 추가설정 없이 기본적으로 TerserPlugin을 사용한다.
  하지만 terser 관련 설정을 수정하기 위해서는 webpack 5를 사용하는 경우도
  이 플러그인을 설치해야 한다.
*/
const TerserPlugin = require("terser-webpack-plugin");

const isDevelopment = process.env.NODE_ENV !== "production";

module.exports = {
  /*
    context: entry 등을 위한 base directory를 설정한다. absolute path여야 한다.
    
    필요한 tsconfig.json을 잘 찾기 위해 __dirname으로 설정하기를 
    fork-ts-checker-webpack-plugin 문서에서 권장했다.
  */
  context: __dirname,
  mode: isDevelopment ? "development" : "production",
  resolve: {
    // "...": webpack의 기본 설정, .js, .json, .wasm을 의미
    extensions: [".ts", ".tsx", "..."],
  },
  // source map을 설정하면, 트랜스파일 된 코드가 아니라 원래 코드로 디버깅할 수 있다.
  devtool: isDevelopment ? "eval-source-map" : false,
  entry: {
    // 엔트리 파일. 진입점. 시작점.
    main: "./src/main",
  },
  output: {
    // output 폴더의 경로
    path: path.resolve(__dirname, "dist"),
    // [name]은 entry에서 설정했던 엔트리 파일의 key인 main으로 치환된다.
    filename: "[name].js",
    /* 
      code splitting으로 bundle 파일이 여러 개의 chunk로 나누어졌을 때,
      chunk 파일의 이름 설정.
      [name]은 webpack이 알고 있는, chunk의 이름으로 치환된다.
    */
    chunkFilename: "[name].chunk.js",
    /*
      bundling 과정에서 생성되는 URL에 붙는 prefix를 설정한다.
      예를 들면,
      HtmlWebpackPlugin이 publicPath를 설정하기 전에는
      <script src="main.js" defer></script>를 가진 html을 생성했는데,
      publicPath를 "/"로 설정한 후에는
      <script src="/main.js" defer></script>를 가진 html을 생성한다.
    */
    publicPath: "/",
    // bundling 결과를 emit 하기 전에 output directory를 정리한다.
    clean: true,
  },
  module: {
    rules: [
      {
        // .ts, .tsx 파일의 코드를, babel을 이용해 JavaScript로 트랜스파일 한다.
        test: /\.(ts|tsx)$/i,
        // babel-loader는 느리기 때문에, 굳이 적용할 필요 없는 파일들은 제외한다.
        exclude: /node_modules/,
        use: {
          loader: "babel-loader",
          options: {
            presets: [
              /*
                preset-env

                target 옵션이나, browserlists에 적어준 웹브라우저에서 동작할 수 있도록
                트랜스파일 한다.
              */
              "@babel/preset-env",
              /*
                preset-react
                
                react 코드를 js로 트랜스파일 한다.
                옵션은 emotion을 사용하기 위한 설정으로, emotion 공식 문서를 참조하면 된다.
              */
              [
                "@babel/preset-react",
                { runtime: "automatic", importSource: "@emotion/react" },
              ],
              /*
                preset-typescript

                TypeScript 코드를 트랜스파일 한다. 
              */
              "@babel/preset-typescript",
            ],
            plugins: [
              "@emotion/babel-plugin",
              isDevelopment && "react-refresh/babel",
            ].filter(Boolean),
          },
        },
      },
      {
        // .css 파일을 모듈로 import 해서 사용하기 위한 설정.
        test: /\.css$/i,
        use: [
          isDevelopment ? "style-loader" : MiniCssExtractPlugin.loader,
          "css-loader",
        ],
      },
      {
        // 이미지 파일들을 모듈로 import 해서 사용하기 위한 설정.
        test: /\.(png|svg|jpg|jpeg|gif)$/i,
        type: "asset/resource",
      },
    ],
  },
  plugins: [
    new HtmlWebpackPlugin({
      template: "./template/index.html",
      favicon: "./template/favicon.ico",
    }),
    new ForkTsCheckerWebpackPlugin({
      typescript: {
        diagnosticOptions: {
          semantic: true,
          syntactic: true,
        },
      },
    }),
    /*
      DefinePlugin을 이용해 애플리케이션 내에서 전역적으로 사용할 값을 정의한다.
      문자열을 그냥 전달하면 코드 조각으로 해석하므로,
      문자열을 전달하고 싶다면 JSON.stringify로 감싸서 전달한다.
    */
    new webpack.DefinePlugin({
      "process.env.API_BASE_URL": isDevelopment
        ? JSON.stringify("/api")
        : JSON.stringify(process.env.API_BASE_URL),
      "process.env.APP_NAME": JSON.stringify("log simple"),
    }),
    isDevelopment && new ReactRefreshWebpackPlugin(),
    !isDevelopment && new MiniCssExtractPlugin(),
  ].filter(Boolean),
  optimization: {
    minimizer: [
      //  bundling 결과에 주석을 포함하지 않기 위한 TerserPlugin 설정.
      new TerserPlugin({
        terserOptions: {
          format: {
            comments: false,
          },
        },
        extractComments: false,
      }),
      new CssMinimizerPlugin(),
    ],
  },
  devServer: {
    // dev-server가 dist directory의 파일을 제공한다.
    static: "./dist",
    port: 3000,
    /* 
      클라이언트가 SPA라서, 서버에 없는 resource를 요청하면,
      404 응답 대신 index.html로 응답하도록 설정.
    */
    historyApiFallback: true,
    open: true,
    hot: true,
    proxy: {
      "/api": {
        target: process.env.API_BASE_URL,
        pathRewrite: { "^/api": "" },
      },
    },
  },
};
```

## 사용한 Webpack 명령어 정리

```json
{
  "scripts": {
    "dev": "webpack serve --node-env development --progress",
    "build": "webpack --node-env production --progress",
    "build:analyze": "webpack --node-env production --analyze --progress"
  }
}
```

- `webpack`은 webpack을 이용해 build 하는 명령어
- `webpack serve`는 webpack dev server를 실행시키는 명령어
- `--node-env` 옵션으로 `webpack 설정 파일`과 `애플리케이션` 모두에서 사용할 수 있는 `process.env.NODE_ENV`를 설정할 수 있다.
- `--analyze` 옵션으로 `webpack-bundle-analyzer`를 통해 bundle을 분석할 수 있다. 단 `webpack-bundle-analyzer` 패키지의 설치가 필요하다.
