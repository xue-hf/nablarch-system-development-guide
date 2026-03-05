# 应用程序构成(Web)

本项目的Web应用程序构成为实现测试容易性，
引入Service类。

- 将业务逻辑集中到Service类。
- Service类中不要使用HttpRequest等Web应用程序执行基础API。
- 数据库访问要能够将UniversalDao存根化。

![类图](class-diagram.png)
  
由此可以期待以下效果：
- 可以实现业务逻辑的Service的类单元测试
- 可以省去请求单元测试，简化测试


## Action

Nablarch对Action以后的类构成没有特别规定。
本项目将Action的职责定义如下。

- 验证控制
- 服务调用
- 请求作用域、会话作用域的值设置
- 转发

上述以外的处理，在后述的其他类（Form或Service）中进行。


## Form

接收请求参数，进行输入值验证（与传统Nablarch应用程序相同）。
但是，不用于向JSP传递数据进行画面输出的用途(*1)。
这类用途使用DTO。

*1: 验证错误时的输入项目还原和确认画面显示等，使用完全相同的Form的情况除外。

## Service

实现业务逻辑。

请不要使用HttpRequest、HttpResponse、Form等Web依赖的类。
另外，也不要使用ExecutionContext。
这些类取而代之的是接收该服务专用的DTO作为参数。
这样Service类的可测试性得以保持。

关于数据库访问，要使UniversalDao在类单元测试时可替换。
UniversalDao类只持有静态方法，因此使用接口DaoContext。


``` java
public class MyService {

    private final DaoContext universalDao;
     
    public MyService() {
        this(DaoFactory.create());
    }
    /** 测试用构造函数 */
    MyService(DaoContext universalDao) {
        this.universalDao = universalDao;
    }
}
```

``` java
DaoContext stub = new DaoStub() {
    @Override
    public T findByPk(int id) {
        return (T) new Foo("foo");
    }
}
```

虽然引入DAO(Data Access Object)类也可以替换数据库访问，
但创建DAO类也需要工作量，因此决定替换DaoContext的实现。

## Entity

使用GSP插件从ER图自动生成。

## DTO

用于数据传输。
