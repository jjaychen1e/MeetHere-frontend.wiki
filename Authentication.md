# 用户信息存储在哪里？
我们采用了 `vuex` 库，具体可以参考：https://vuex.vuejs.org.

简单地说，`vuex` 库存储了一些状态，这些状态可以被各个组件看到：
```js
const state = {
  userType: '',
  userInfo: {
    custumerId: '',
    email: '',
    phoneNumebr: '',
    userName: '',
    registeredTime: ''
  },
  adminInfo: {},
  token: ''
}
```
所以我们只要在登录成功时记录下这些信息，并且在修改用户信息时维护他们即可。