# 使用不许可API检查工具

解说使用不许可API检查工具的规格和使用方法。

## 概要

本工具是检查是否使用了Java编码规范中规定的使用许可API以外API的工具。

通过限定可以使用的API，可以抑制不安全的实现。

## 规格

使用许可API的指定采用白名单形式在配置文件中记述，可以根据Nablarch导入项目的编码规范进行定制。

使用许可API在配置文件中指定。
配置文件的记述方法后述。

使用许可API以外的调用按以下规则进行检查。

- 使用不许可类的引用（实例化、类方法的调用）
- 使用不许可方法的调用
- 使用不许可异常的捕获及抛出

配置文件中可以按以下单位指定使用许可API。

- 包
- 类或接口
- 构造函数或方法

本工具作为SpotBugs的插件提供。
也就是说，可以像通常使用SpotBugs一样使用，如下所示。

- 作为Eclipse Plugin执行
- 使用Maven执行

另外，检查结果也可以像其他SpotBugs的错误报告一样确认。

本工具提供的使用不许可API检查在SpotBugs中的错误代码和错误类型如下。

- 错误代码 ： `UPU`
- 错误类型 ： `UPU_UNPUBLISHED_API_USAGE`

### 关于继承・接口实现的检查规格

对于继承的方法、接口中定义的方法的检查规格与通常的检查规格不同。
这里解说关于继承・接口实现的检查规格。

以下显示`SubClass`继承`SuperClass`时的检查规格。

```java
List<String> list = new ArrayList<>();
list.add(test); // 检查List接口的add方法是否被许可使用（不是ArrayList类）

SuperClass varSuper = new SubClass();
varSuper.testMethod(); // 检查SuperClass.testMethod是否被许可使用

SubClass varSub = new SubClass();
varSub.testMethod(); // 检查SubClass.testMethod()是否被许可使用
```

如果声明的类・接口中没有定义该API，则从自类开始按近到远的顺序依次搜索其父类或接口。
然后，最初找到定义该API的类时，判定该类的方法是否被许可使用。

例如，考虑下图所示的继承关系。

![](./assets/InheritClasses.jpg)

此时，是否可用如下所示。

```java
ClassC hoge = new ClassC();
hoge.methodA(); // 可用
hoge.methodB(); // 不可用
```

## 设置方法

这里解说本工具的配置文件的配置方法、记述方法。

### 配置文件配置方法

可以配置多个配置文件的目录（以后称为配置文件目录）。
配置文件的扩展名请使用「`config`」。

本项目中，作为符合Java编码规范的配置文件存储了以下文件。

| 配置文件名                                  | 概要                                                                        |
|------------------------------------------|---------------------------------------------------------------------------|
| `JavaOpenApi.config`                     | Nablarch规定的Java标准库可用API                                           |
| `JakartaEEOpenApi.config`                | Nablarch规定的Jakarta EE标准库可用API                                     |
| `NablarchApiForProgrammer.config`        | 程序员用 Nablarch Application Framework 可用API （实现业务功能所需的API）           |
| `NablarchApiForArchitect.config`         | 架构师用 Nablarch Application Framework 可用API （需要用于NAF功能扩展等的API） |
| `ProjectOpenApi.config`                  | 本项目声明的可用API    |

本项目的测试代码不作为检查对象。

这些配置文件配置如下。

```
<工作空间>
