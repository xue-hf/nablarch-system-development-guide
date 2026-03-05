# 一般处理的实现方法（Web）

## 画面间的数据传输

### 交易间

- 交易间保持松耦合。请不要通过SessionUtil传递值。
  例如，从项目详情画面跳转到查询/删除画面时，通过GET/POST传递项目ID，然后从数据库重新查询项目信息。
- 使用Form传递参数。  
  即使只有1个参数也要创建Form类，不要直接从HttpRequest#getParamMap()获取值。
- 即使是用户不直接输入的值，也请务必通过验证获取值。  
  因为可以轻易篡改从浏览器发送的值。

### 交易内

- 使用SessionUtil在画面间共享值。
- Session中不放置Form，而是放置DTO或Entity。  
  因为Form与特定画面绑定，不适合在画面间共享。

## Session

### Session存储的选择标准

除非架构师另有指定，否则使用默认（DB存储）。

### 删除时机

在以下时机删除：
- 交易开始时的初始显示时
- 确定等后续处理中不再需要Session中设置的对象时

### 当Session对象找不到时

由于使用浏览器后退按钮，Session中可能不存在假定存在的对象。  例如，在确定画面点击后退按钮等情况。  
在这种情况下，调用`SessionUtil#get(ExecutionContext, java.lang.String)`时会抛出SessionKeyNotFoundException，但应用实现中不做任何处理。基础架构侧会捕获异常并向用户返回400响应。

## 画面迁移

### 通过分页迁移时显示的数据
- 点击分页按钮时每次都从数据库查询。  
  也就是说，不要将数据库获取的查询结果存储到Session中。

### 通过后退按钮迁移

#### 画面显示使用的Form类数据

从Session中存储的DTO或Entity还原。

#### 画面显示使用的主数据

每次后退时都重新从数据库查询。  
也就是说，不要将数据库获取的主数据存储到Session中。


### 进行数据确定的画面迁移

#### 本节适用的迁移模式

适用于以下迁移模式。
```
输入确认画面
↓
(确定处理 无画面)
↓
完成画面
```

这种情况下，在规格中包含以下内容：
- 完成画面的显示使用重定向
- 确定按钮实现双重提交防止

##### 完成画面显示的实现方法

在Action类中实现。  
关于`确定处理→(重定向)→完成画面显示`部分的实现方法如下所示。

````java

    @OnDoubleSubmission
    public HttpResponse create(HttpRequest request, ExecutionContext context) {
        //省略中间部分 注册处理

        //指定状态码303进行重定向(不指定状态码时为302)
        return new HttpResponse(303, "redirect://completionOfCreation");
    }

    public HttpResponse completionOfCreation(HttpRequest request, ExecutionContext context) {
        //完成画面的显示
        return new HttpResponse("/WEB-INF/view/project/completionOfCreation.jsp");
    }
````


##### 双重提交防止的实现方法

需要在JSP和Action类的方法中实现。

###### JSP侧的实现方法

使用按钮自定义标签的allowDoubleSubmission属性和form标签的useToken属性实现。  
具体示例请参考[Nablarch解説書](https://nablarch.github.io/docs/LATEST/doc/application_framework/application_framework/web/common/double_submission.html#double-submission-jsp)。
