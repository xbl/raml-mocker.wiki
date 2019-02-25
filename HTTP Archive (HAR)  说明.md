[Har](https://dvcs.w3.org/hg/webperf/raw-file/tip/specs/HAR/Overview.html) 是 w3c 的一个草案，规范定义了 HTTP 的请求归档格式。这种格式是 JSON 对象，浏览器可以使用该规范的格式记录请求的详细数据。

>HAR 文件包含敏感数据！
>
>- 记录时所下载网页中的内容
>- 您的 Cookie（任何有 HAR 文件的人都可以使用这些 Cookie 冒用您的帐号）
>- 记录时提交的所有信息：个人 详细信息、密码、信用卡号码…

## 如何导出 HAR 文件

在任何情况下，您都可以在下列三大浏览器中 记录 HTTP 会话：IE、Firefox 和 Chrome 浏览器。不过，我们建议您使用 Chrome 或 Firefox。

![har 导出](https://ws3.sinaimg.cn/large/006tKfTcly1g0iphq6fgcj30tf0fr798.jpg)

#### 参考

https://toolbox.googleapps.com/apps/har_analyzer/?lang=zh-CN