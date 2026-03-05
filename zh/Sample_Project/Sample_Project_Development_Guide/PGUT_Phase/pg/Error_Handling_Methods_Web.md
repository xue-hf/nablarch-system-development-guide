# 错误发生时的处理方法（Web）

## 业务错误的处理

在业务处理中检测到业务错误时，抛出ApplicationException。

```java
throw new ApplicationException(
        MessageUtil.createMessage(MessageLevel.ERROR, "errors.search.nothing"));
```

此时，在ApplicationException的构造函数中设置错误消息信息。
生成错误消息时，请使用MessageUtil。
createMessage方法的第一个参数指定MessageLevel.ERROR，第二个参数指定错误消息的消息ID。

接下来，为了处理抛出的ApplicationException，在Action类的方法上设置[OnError注解](https://nablarch.github.io/docs/LATEST/doc/application_framework/application_framework/handlers/web_interceptor/on_error.html)。
如果要处理多个异常，请设置[OnErrors注解](https://nablarch.github.io/docs/LATEST/doc/application_framework/application_framework/handlers/web_interceptor/on_errors.html)。

```java
@OnError(type = ApplicationException.class, path = "forward:///app/project/errorRegister")
public HttpResponse confirmRegistration(HttpRequest request, ExecutionContext context) {
```

在JSP中使用n:errors向用户显示错误消息。
示例如下。

````jsp
<n:errors filter="global"/>
````

通过在filter属性中指定global，只输出与输入项目无关的错误。

### 与特定输入项目关联的业务错误

要产生与特定输入项目关联的业务错误时，使用ValidationUtil生成Message。

```java
throw new ApplicationException(
        ValidationUtil.createMessageForProperty("form.sales", "errors.invalid.sales"));
```

createMessageForProperty方法的第一个参数指定要关联错误的输入项目的name，第二个参数指定错误消息的消息ID。

在JSP中，错误消息会显示在与name值匹配的n:error中。

```jsp
<n:error errorCss="message-error" name="form.sales" />
```

## 业务错误以外的错误处理

发生排他控制错误或数据库连接错误等业务错误以外的错误时，应用实现中不做任何处理。
向通用错误画面的迁移由基础架构侧控制。
