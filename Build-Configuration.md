# 如何修改输出目录的名字
修改为 `OUTPUTDIRECTORY `:
```js
// config/index.js
module.exports = {
  build: {
    index: path.resolve(__dirname, '../OUTPUTDIRECTORY/index.html'),
    assetsRoot: path.resolve(__dirname, '../OUTPUTDIRECTORY'),
    assetsPublicPath: '/OUTPUTDIRECTORY/',
  }
}
```

# 如何解决 Build 时 Webpack 对 time-formater 的混淆错误
```js
// build/webpack.base.conf.js
// ERROR in static/js/0.6ff3495f32691a4b5f09.js from UglifyJs
// Unexpected token: punc (() [./~/_time-formater@1.1.3@time-formater/lib/timeformater.js:21,0][static/js/0.6ff3495f32691a4b5f09.js:41766,10]
module.exports = {
  module: {
    rules: [
      {
        test: /\.js$/,
        loader: 'babel-loader',
        include: [resolve('src'), resolve('test'), resolve('node_modules/_time-formater@1.1.3@time-formater/lib/timeformater.js')]
      }
    ]
  }
}
```