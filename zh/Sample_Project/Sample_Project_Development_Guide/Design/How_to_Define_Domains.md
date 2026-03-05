# 领域定义的进行方式

## 领域定义设计书

定义领域时，首先在领域定义设计书中记载领域。

以此领域定义设计书为基础，在ER图(edm文件)和领域Bean(Java文件)中添加领域。

## ER图

ER图中添加的领域用于列的领域指定。
在Object Browser ER中，通过指定领域可以自动确定类型和位数。
通过为列指定领域，使具有相同领域的列的类型和位数保持一致。
例如，如果会员号领域是`CHAR(10)`，则指定会员号领域的列必定是`CHAR(10)`。

## 领域Bean

为了在Form类中可以为项目指定领域，需要在领域Bean中添加定义。
详情请参考[领域验证](https://nablarch.github.io/docs/LATEST/doc/application_framework/application_framework/libraries/validation/bean_validation.html#bean-validation-domain-validation)。
