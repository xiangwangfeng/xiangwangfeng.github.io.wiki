https://developer.mozilla.org/zh-CN/docs/Web/API/Fetch_API/Using_Fetch

默认情况下, fetch 不会从服务端发送或接收任何 cookies, 如果站点依赖于用户 session，则会导致未经认证的请求（要发送 cookies，必须设置 credentials 选项）.

在使用 node + express 全家桶时，在收到 post 请求并验证用户名密码信息后，设置 req.session.xxProperty 无效。原因正是 fetch API 需要附带 credentials : include 的选择，否则 cookies 将被忽略。 
