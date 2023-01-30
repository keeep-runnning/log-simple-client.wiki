## 프로젝트에서 TypeScript를 사용하기 위한 설정

### Babel 설정

- preset/typescript를 babel 설정에 추가하면 TypeScript 코드를 JavaScript 코드로 transpile 해준다.

- babel에 preset/typescript를 추가하는 것만으로도 애플리케이션 코드에 TypeScript를 사용할 수 있게 되었다.

- 다만, Babel은 type checking을 해주지 않는다.
  - 물론 에디터나 IDE가 type checking을 해주지만, build 할 때 type checking이 수행되지 않는 문제가 발생한다.

### type checking을 위한 fork-ts-checker-webpack-plugin

- tsc를 이용하면 type checking이 가능하다.
- fork-ts-checker-webpack-plugin 또한 type checking을 수행하며, 별도의 process에서 진행하기 때문에 속도가 빠르다고 한다.
  - 그래서 tsc 대신, fork-ts-checker-webpack-plugin로 type checking을 하기로 함

## 전체적인 Webpack 설정

```js
const path = require("path");
const HtmlWebpackPlugin = require("html-webpack-plugin");
const ReactRefreshWebpackPlugin = require("@pmmmwh/react-refresh-webpack-plugin");
const MiniCssExtractPlugin = require("mini-css-extract-plugin");
const CssMinimizerPlugin = require("css-minimizer-webpack-plugin");
const ForkTsCheckerWebpackPlugin = require("fork-ts-checker-webpack-plugin");

const isDevelopment = process.env.NODE_ENV !== "production";

module.exports = {
  /* 
    tsconfig.json 파일을 잘 찾기 위해 fork-ts-checker-webpack-plugin에서
    webpack의 base directory를 설정하라고 함(fork-ts-checker-webpack-plugin 공식 문서)  
  */
  context: __dirname,
  mode: isDevelopment ? "development" : "production",
  resolve: {
    // TypeScript를 사용하기 위해 .ts, .tsx 추가
    extensions: [".ts", ".tsx", "..."],
  },
  devtool: isDevelopment ? "eval-source-map" : false,
  entry: {
    main: "./src/main",
  },
  output: {
    path: path.resolve(__dirname, "dist"),
    filename: "[name].js",
    publicPath: "/",
    clean: true,
  },
  module: {
    rules: [
      {
        test: /\.(ts|tsx)$/i,
        exclude: /node_modules/,
        use: {
          loader: "babel-loader",
          options: {
            presets: [
              "@babel/preset-env",
              ["@babel/preset-react", { runtime: "automatic", importSource: "@emotion/react" }],
              // TypeScript를 사용하기 위해 preset-typescript 추가
              "@babel/preset-typescript",
            ],
            plugins: ["@emotion/babel-plugin", isDevelopment && "react-refresh/babel"].filter(
              Boolean
            ),
          },
        },
      },
      {
        test: /\.css$/i,
        use: [isDevelopment ? "style-loader" : MiniCssExtractPlugin.loader, "css-loader"],
      },
      {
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
    /*
      ForkTsCheckerWebpackPlugin
      type checking을 별도의 프로세스에서 진행하기 위한 플러그인.
    */
    new ForkTsCheckerWebpackPlugin({
      typescript: {
        diagnosticOptions: {
          semantic: true,
          syntactic: true,
        },
      },
    }),
    isDevelopment && new ReactRefreshWebpackPlugin(),
    !isDevelopment && new MiniCssExtractPlugin(),
  ].filter(Boolean),
  optimization: {
    minimizer: ["...", new CssMinimizerPlugin()],
  },
  devServer: {
    static: "./dist",
    port: 3000,
    historyApiFallback: true,
    open: true,
    hot: true,
  },
};
```
