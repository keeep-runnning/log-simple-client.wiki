## Webpack 설정

```js
const path = require("path");
/*
  HtmlWebpackPlugin
  엔트리 역할을 할 html을 동적으로 생성해서 bundling 된 output 폴더에 담아주는 플러그인.
  동적으로 생성된 html은 bundling 된 js 파일 등 bundling 결과를 포함한다.
*/
const HtmlWebpackPlugin = require("html-webpack-plugin");
/*
  ReactRefreshWebpackPlugin
  webpack-dev-server만 사용할 경우, 파일을 변경하면 전체가 reloading 된다.
  ReactRefreshWebpackPlugin을 통해 변경된 컴포넌트만 reloading 한다.
*/
const ReactRefreshWebpackPlugin = require("@pmmmwh/react-refresh-webpack-plugin");
/*
  MiniCssExtractPlugin
  bundling 된 js에 포함된 css를, 별도의 css파일로 추출한다.
  production mode에서 사용.
*/
const MiniCssExtractPlugin = require("mini-css-extract-plugin");
/*
  CssMinimizerPlugin
  추출된 css를 minify 한다.
*/
const CssMinimizerPlugin = require("css-minimizer-webpack-plugin");

const isDevelopment = process.env.NODE_ENV !== "production";

module.exports = {
  mode: isDevelopment ? "development" : "production",
  resolve: {
    // "...": webpack의 기본 설정, .js, .json, .wasm을 의미
    extensions: [".jsx", "..."],
  },
  // source map을 설정하면, 트랜스파일 된 코드가 아니라 원래 코드로 디버깅할 수 있다.
  devtool: isDevelopment ? "eval-source-map" : false,
  entry: {
    // 엔트리 파일. 진입점. 시작점.
    main: "./src/main",
  },
  output: {
    path: path.resolve(__dirname, "dist"),
    // [name]은 entry에서 설정했던 엔트리 파일의 key인 main으로 치환된다.
    filename: "[name].js",
    /*
      bundling 과정에서 생성되는 URL에 붙는 prefix를 설정한다.
      예를 들면,
      HtmlWebpackPlugin이 publicPath를 설정하기 전에는
      <script src="main.js" defer></script>를 가진 html을 생성했는데,
      publicPath를 "/"로 설정한 후에는
      <script src="/main.js" defer></script>를 가진 html을 생성한다.
    */
    publicPath: "/",
    // bundling 결과를 emit하기 전에 output directory를 정리한다.
    clean: true,
  },
  module: {
    rules: [
      {
        // .js, .jsx 파일의 코드를 babel을 이용해 transpile 한다.
        test: /\.(js|jsx)$/i,
        // babel-loader는 느리기 때문에 굳이 transpile이 필요없는 파일들은 제외한다.
        exclude: /node_modules/,
        use: {
          loader: "babel-loader",
          options: {
            presets: [
              /*
                preset-env
                target 옵션이나, browserlists에 적어준 웹 브라우저에서 동작할 수 있도록
                transpile 한다.
              */
              "@babel/preset-env",
              /*
                preset-react
                react 코드를 js로 transpile 한다.
                옵션은 emotion를 사용하기 위한 설정으로, emotion 공식 문서를 참조하면 된다.
              */
              ["@babel/preset-react", { runtime: "automatic", importSource: "@emotion/react" }],
            ],
            plugins: ["@emotion/babel-plugin", isDevelopment && "react-refresh/babel"].filter(
              Boolean
            ),
          },
        },
      },
      {
        // .css 파일을 모듈로 import 해서 사용하기 위한 설정.
        test: /\.css$/i,
        use: [isDevelopment ? "style-loader" : MiniCssExtractPlugin.loader, "css-loader"],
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
    isDevelopment && new ReactRefreshWebpackPlugin(),
    !isDevelopment && new MiniCssExtractPlugin(),
  ].filter(Boolean),
  optimization: {
    // "..."는 기존의 minimizer들을 의미한다. 이를 유지하기 위해 "..."을 적어준다.
    minimizer: ["...", new CssMinimizerPlugin()],
  },
  devServer: {
    // dev-server가 dist directory의 파일을 제공한다.
    static: "./dist",
    port: 3000,
    // 클라이언트가 SPA라서, 서버에 없는 resource를 요청하면, 404 응답 대신 index.html로 응답한다. 
    historyApiFallback: true,
    open: true,
    hot: true,
  },
};
```
