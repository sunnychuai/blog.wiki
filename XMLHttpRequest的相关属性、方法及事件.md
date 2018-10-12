## 构建

```
let xhr = new XMLHttpRequest();
```

## 属性

#### readyState -- 异步请求状态

| 值   | 描述                                                         |
| ---- | ------------------------------------------------------------ |
| 0    | UNSENT (未打开)，open()方法未被调用                          |
| 1    | OPENED (未发送)，send()方法未被调用                          |
| 2    | HEADERS_RECEIVED (已获取响应头)，send()方法已调用，响应头和响应状态已返回 |
| 3    | LOADING (正在下载响应体)，该响应体下载中                     |
| 4    | DONE (请求完成)，整个请求过程结束                            |

#### response -- 响应实体

#### responseText -- 请求的响应成功且响应为文本时有值，否则为null或空字符串。

*Read-only*
responseType不为 '' 或 'json' 时读取会触发异常

#### responseType -- 告知服务器期望的响应类型

| 值            | 描述                                   |
| ------------- | -------------------------------------- |
| ""            | 字符串（默认值）                       |
| "text"        | 字符串                                 |
| "arraybuffer" | ArrayBuffer                            |
| "blob"        | Blob                                   |
| "document"    | Document                               |
| "json"        | JSON，把服务器传来的JSON字符串进行解析 |

#### responseURL -- 响应请求的URL地址

#### responseXML -- 请求的响应成功且响应为Document对象时有值，否者为null或空字符串。

*Read-only*
responseType不为 '' 或 'document' 时读取会触发异常

#### status -- 请求的响应状态码

*Read-only*

#### statusText -- 请求的响应状态信息

*Read-only*

#### timeout -- 请求的超时时间，单位为ms

#### upload -- 此对象可以添加事件监听上传过程，事件列表同XMLHttpRequest

#### withCredentials -- 布尔值，跨站请求时是否使用认证信息校验

## 方法

#### abort() -- 若请求已发出，则立即终止请求

#### getAllResponseHeaders() -- 以字符串形式返回所有响应头信息

#### getResponseHeader() -- 返回指定响应头信息

#### open() -- 初始化一个请求

可传入参数如下：

| 参数名   | 描述                                                         |
| -------- | ------------------------------------------------------------ |
| method   | 请求所用HTTP方法，"GET"、"POST"、"PUT"、"DELETE"、"HEADER"等，url为非http(s)的地址时忽略 |
| url      | 请求地址                                                     |
| async    | 是否是异步请求                                               |
| username | 认证校验用，可选                                             |
| password | 认证校验用，可选                                             |

#### overrideMimeType() -- 重写服务器返回的MIME type

此方法必须在send()前调用

#### send() -- 发送请求

若为异步请求，则立刻返回，否则直到请求响应完全接收后才返回。
所有相关事件必须在此方法执行前绑定
参数是异步请求的请求参数

#### setRequestHeader() -- 设置HTTP请求头

第一个参数为请求头的名称，第二个参数为请求头的值
调用此方法前必须已经调用open()

## 事件

| 事件               | 触发条件                                                     |
| ------------------ | ------------------------------------------------------------ |
| onreadystatechange | 当readyState的值改变时出发，但非0变成0时不触发               |
| onprogress         | 若是upload的事件，则在send()后，readyState=2前触发；非upload的话，则在readyState=3后开始触发。每50ms触发一次，直到结束。 |
| onloadstart        | 调用send()后触发                                             |
| onload             | 请求成功且完成时触发，所谓成功，是指从服务器获取到信息（不管是状态码是否为200） |
| onloadend          | 请求结束时触发，包括abort、error、timeout等情况也会触发。    |
| onabort            | 调用abort()后触发                                            |
| onerror            | 遇到网络问题Network Error时触发，非网络层级别的问题，如状态码为4xx、5xx时，不触发。 |
| ontimeout          | 当timeout不为0，超过timeout设置的时长，请求尚未结束，则触发。timeout的计算时长时以onloadstart开始（亦可认为从调用send()开始） |

所以，onreadystatechange、onloadstart、onloadend这三个事件，在调用send()后时一定会触发的。