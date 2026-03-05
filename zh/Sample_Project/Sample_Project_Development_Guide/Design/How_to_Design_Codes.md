# 代码设计的进行方式

本项目使用Nablarch的[代码管理](https://nablarch.github.io/docs/LATEST/doc/application_framework/application_framework/libraries/code.html)。

## 代码设计书

设计代码时，首先在代码设计书中记载代码定义。

以此代码设计书为基础，创建DB数据(csv文件)和代码常量类(Java文件)。

## 测试数据

使用[代码表登记用数据输出工具](https://github.com/nablarch-development-standards/nablarch-development-standards-tools#%E7%99%BB%E9%8C%B2%E7%94%A8%E3%83%87%E3%83%BC%E3%82%BF%E4%BD%9C%E6%88%90)从代码设计书生成`代码模式表`和`代码名称表`的数据(csv文件)。

此工具生成的CSV文件用作测试数据，因此放置在GSP插件的数据文件放置目录(`test/resources/data`)中。
这样数据就会登记到DB中。



## 代码常量类

在common模块的`com.nablarch.example.proman.common.code`包下创建代码常量类。
以下显示示例。

``` java
package com.nablarch.example.proman.common.code;

/**
 * 行业分类
 * @author TIS
 */
public class C0100001 {

    private C0100001() {
    }

    /**
     * 农业
     */
    public static final String code01 = "01";

    /**
     * 建筑业
     */
    public static final String code02 = "02";

    /**
     * 制造业
     */
    public static final String code03 = "03";
}
```

在Java上使用代码时，不使用`"01"`这样的代码值字面量，而是使用`C0100001.code01`这样的常量。
`"01"`和`C0100001.code01`看起来没有区别，但在IDE上将鼠标光标放在常量上时会显示`业务分类`或`农业`等
Javadoc注释，因此可读性提高。
虽然`AGRICULTURE`比`code01`更容易理解，但为了省去设计物理名的工作，采用这种方式。
