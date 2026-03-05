# Nablarch环境构建


## 从原型生成项目


通过参考[空白项目](https://nablarch.github.io/docs/LATEST/doc/en/application_framework/application_framework/blank_project/index.html)生成项目。



### 多模块配置

根据系统需求，通常不仅需要Web应用程序，还需要批处理应用程序。
然而，当前可用的原型是针对每种处理方法的单模块项目，如"Web项目"和"Nablarch批处理项目"。
因此，您需要考虑如何将这些多个项目整合在一起。

相反，在Web和批处理项目中共同使用的类和资源（如实体和领域）需要提取为通用库，避免重复。

有两种可能的整合方式。

#### 整合为多模块项目

整合为由多个模块组成的[多模块项目](https://maven.apache.org/guides/mini/guide-multiple-modules.html)，如Web、批处理、通用模块。
手动整合生成的原型项目以实现多模块化。


#### 作为独立项目处理

将Web、批处理和通用项目作为独立的单模块项目处理。

在这种情况下，每个项目仅通过依赖关系相关联，不会有父子关系。



## 组件设置

使用原型生成的项目具有最小设置。
因此，将必要的设置添加到组件设置文件中。

### 消除TODO

原型生成的项目包含带有TODO注释的部分（如JDBC的连接URL）。
请根据TODO注释中描述的说明进行修正。

### 添加功能

在原型生成的项目中，并未启用Nablarch的所有功能。
参考文档并添加必要的设置。
主要参考以下部分。

- [Nablarch提供的标准处理器](https://nablarch.github.io/docs/LATEST/doc/en/application_framework/application_framework/handlers/index.html)
- [Nablarch提供的库](https://nablarch.github.io/docs/LATEST/doc/en/application_framework/application_framework/libraries/index.html)


## 引入静态分析工具

[Java样式指南](https://github.com/Fintan-contents/coding-standards/tree/main/en/java)中描述了以下检查工具的安装步骤。

- Checkstyle
- SpotBugs
- 未授权API检查工具
- ArchUnit

由于描述了各检查工具的执行方法，请设置为可以通过Maven执行。
（根据项目配置可能需要替换路径）

