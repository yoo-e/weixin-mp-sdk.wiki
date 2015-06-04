# 微信公众平台的消息处理

## 消息处理部分的程序设计

### 接口地址

SDK 提供了一个 Yesod 的 subsite 类型，它提供了一个入口地址(Route: `MessageR`)，
正是这个（连同其它部署环境）决定了你要在公众号后台的“开发者中心”配置中要提供的服务器地址URL。

实际运行的例子见 demo 网站文档。

### 处理逻辑

#### HTTP GET

`MessageR` 入口如果接收到 GET 请求，则按照微信接口文档要求提供回应。
这种请求会出现在微信平台对我们接口服务器检测时，平时一般都只会有 POST 请求。

这种请求实际上是程序之间的检测，不包含业务逻辑。
除非这部分有 bug，否则不用关注它。

#### HTTP POST

`MessageR` 入口如果接收到 POST 请求，则：

1. 解释平台的消息报文，并在需要时解密，得到一个 `WxppInMsgEntity`
2. `WxppInMsgEntity` 经过 middleware 部件处理后，得到一个 `Maybe WxppInMsgEntity`
3. 上一步的结果如果是 `Nothing` 就结束处理（回复平台一个空字串），否则交给 `WxppInMsgHandler` 处理
4. 上一步的结果如果不是空字串，则会是个列表 `[(Bool, Maybe WxppOutMsg)]`。
   在这个列表中选择过滤出所有真正需要回复给平台的消息。
   如果要回复的消息有多个，则第一个直接回复（作为本次 HTTP 响应），其它消息则在后台用客服接口发送给用户。

##### `WxppInMsgHandler`

可以看到，上述处理过程中，真正的业务逻辑核心在 `WxppInMsgHandler` 里。

其实 `WxppInMsgHandler` 只是一个函数类型，

##### `[(Bool, Maybe WxppOutMsg)]` 结果列表的过滤

这个列表每个元素就代表可选用的回复。

###### 主响应与后备响应

* primary 的响应代表 `WxppInMsgHandler` 
