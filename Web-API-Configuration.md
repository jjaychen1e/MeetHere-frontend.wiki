# 开发环境与部署环境配置
开发环境则配置为本地，否则部署为服务器
```js
// src/config/env.js

if (process.env.NODE_ENV == 'development') {
	baseUrl = '';
//baseUrl = 'http://152.136.173.30:8080'; FOR TEST PURPOSE
    baseImgPath = '/img/';
}else{
	baseUrl = '//elm.cangdu.org';
    baseImgPath = '//elm.cangdu.org/img/';
}
```

# 新增 Web API
所有的网络请求都封装在该文件下，它会调用 `fetch.js` 中封装的函数。
```js
// src/api/getData.js
import fetch from '@/config/fetch'

// GET EXAMPLE
export const getCode = data => fetch('/customer/check-code', data, 'GET')

// POST EXAMPLE
export const login = data => fetch('/customer/login', data, 'POST')

// POST EXAMPLE WITH TOKEN
export const saveUserInfo = (data, token) =>
  fetch('/customer/save-user-info', data, 'POST', token)
```

# 使用 Web API
```js
import { login, getAdminInfo, test } from "@/api/getData";
// import 对应的 API

// 按钮点击时触发 test()，返回的数据已经是 JSON 格式
async buttonClicked() {
  const res = await test();
  console.log(res); // 已经是 JSON 格式
},
```
# fetch.js 做了什么？
> 似乎 `export default` 作用在匿名函数上时可以产生一个和文件名相同的函数

fetch 为我们封装了所有 GET、POST 请求应该完成的事情。`if (window.fetch && method == 'fetch')` 是在判断浏览器是否支持 `fetch` 库，比如 `IE` 浏览器就不支持，那么就用 `XMLHttpRequest` 发请求。

至于 Header 中的各种参数，不是特别清楚，明确的是，现在如果不注释掉 credentials 的配置，就会出现跨域错误。这个参数似乎指定了是否使用 Cookie 与 Session。
```js
export default async(url = '', data = {}, type = 'GET', method = 'fetch') => {
	type = type.toUpperCase();
	url = baseUrl + url;

	if (type == 'GET') {
		let dataStr = ''; //数据拼接字符串
		Object.keys(data).forEach(key => {
			dataStr += key + '=' + data[key] + '&';
		})

		if (dataStr !== '') {
			dataStr = dataStr.substr(0, dataStr.lastIndexOf('&'));
			url = url + '?' + dataStr;
		}
	}

	if (window.fetch && method == 'fetch') {
		let requestConfig = {
			// credentials: 'include',
			method: type,
			// headers: {
			// 	'Accept': 'application/json',
			// 	'Content-Type': 'application/json'
			// },
			// mode: "cors",
			// cache: "force-cache"
		}

		if (type == 'POST') {
			Object.defineProperty(requestConfig, 'body', {
				value: JSON.stringify(data)
			})
		}
		
		try {
			const response = await fetch(url, requestConfig);
			const responseJson = await response.json();
			return responseJson
		} catch (error) {
			throw new Error(error)
		}
	} else {
		return new Promise((resolve, reject) => {
			let requestObj;
			if (window.XMLHttpRequest) {
				requestObj = new XMLHttpRequest();
			} else {
				requestObj = new ActiveXObject;
			}

			let sendData = '';
			if (type == 'POST') {
				sendData = JSON.stringify(data);
			}

			requestObj.open(type, url, true);
			requestObj.setRequestHeader("Content-type", "application/x-www-form-urlencoded");
			requestObj.send(sendData);

			requestObj.onreadystatechange = () => {
				if (requestObj.readyState == 4) {
					if (requestObj.status == 200) {
						let obj = requestObj.response
						if (typeof obj !== 'object') {
							obj = JSON.parse(obj);
						}
						resolve(obj)
					} else {
						reject(requestObj)
					}
				}
			}
		})
	}
}
```


