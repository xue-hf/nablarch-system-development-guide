# Nablarch中的异步操作

在Nablarch的Web应用程序中，可以通过结合["使用表作为队列的消息传递"](https://nablarch.github.io/docs/LATEST/doc/en/application_framework/application_framework/messaging/db/index.html)来实现异步操作。

例如，假设Web应用程序处理单个请求需要太长时间。

在这种情况下，可以使用"使用表作为队列的消息传递"来实现异步操作，如下所示。

- Web应用程序接受请求，将后续处理所需的数据注册到DB，然后返回响应
- "使用表作为队列的消息传递"检测DB中的数据注册并处理数据


![序列图](./nablarch-async-pattern.png)

## 发送电子邮件

Nablarch提供的[发送电子邮件](https://nablarch.github.io/docs/LATEST/doc/en/application_framework/application_framework/libraries/mail.html)功能基于[常驻批处理](https://nablarch.github.io/docs/LATEST/doc/en/application_framework/application_framework/batch/nablarch_batch/architecture.html#nablarch-batch-resident-batch)。

"常驻批处理"和"使用表作为队列的消息传递"都可以监控DB中的数据注册并执行批处理。
然而，"常驻批处理"存在一个问题，当以多线程模式运行时，直到所有并行运行的线程完成，才会开始监控下一个数据注册。
因此，建议新项目使用"使用表作为队列的消息传递"而不是"常驻批处理"。

但是，发送电子邮件本来就不应该用于发送需要多线程的大量消息。
因此，在使用发送电子邮件时，使用"常驻批处理"代替"使用表作为队列的消息传递"没有问题。
