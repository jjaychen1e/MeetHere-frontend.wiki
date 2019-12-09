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