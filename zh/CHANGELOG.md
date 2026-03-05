# 更新日志

本项目的所有重大变更都将记录在此文件中。

## 3.6 (2024-09-30)

- 改进样式指南
  - 基于[样式指南从3.2版到5.0版的修订](https://github.com/Fintan-contents/coding-standards/blob/main/CHANGELOG.md)，进行了以下修正。
    - 未授权API检查工具
      - 为了支持Jakarta EE，我们改为参考Nablarch最新版本的配置文件作为示例配置文件。
    - JavaScript样式指南
      - Readme中使用的Java EE规范首字母缩写改为Jakarta EE规范名称。
    - JSP样式指南
      - Readme和编码规范标题中使用的Java EE规范首字母缩写改为Jakarta EE规范名称。
      - 对于编码规范中使用的Java EE规范首字母缩写，注明了Jakarta EE规范的读取方式。
    - Java编码规范
      - Java版本升级到17。
      - 由于Java版本升级，添加了新规则。
      - 由于Java版本升级，修改了一些规则。
    - Java代码格式化器
      - 添加了IntelliJ IDEA和Eclipse的配置方法说明。
      - 审查了配置文件示例，并为最新版本的IDE重新创建。
      - 在EditorConfig中添加了设置。
    - Checkstyle指南
      - CheckStyle版本升级到10.12.0。
      - 由于CheckStyle版本升级，添加了新规则。
      - 审查了配置文件并删除了一些规则。
      - 审查了配置文件并将各规则的严重性修改为error。
      - 考虑到Java代码格式化器配置文件示例的使用，删除了一些与格式相关的规则。
      - CheckStyle示例项目的Java版本升级到17。
      - 由于配置文件的修改，修改了CheckStyle示例项目的源代码。
      - 由于用于在Jenkins中收集执行结果的插件不再受支持，因此更改了要使用的插件。
    - SpotBugs指南
      - SpotBugs版本升级到4.7.3。
      - SpotBugs示例项目的Java版本升级到17。
      - 在SpotBugs示例项目中添加了标准可检测错误的示例代码。
      - 由于用于在Jenkins中收集执行结果的插件不再受支持，因此更改了要使用的插件。
    - 未授权API检查工具
      - 示例项目的Java版本升级到17。
      - 由于Java版本升级，修改了Java标准库的授权API。
      - 放置了示例配置文件。

- 改进示例项目

  - Nablarch版本升级到6u2。
  - 删除了Nablarch 6中未提供的JSP自动生成工具。
  - ArchUnit版本升级到1.0.1。
  - 在"客户管理系统(Climan)"中，HTTP访问日志处理器被替换为HTTP访问日志(用于RESTful Web服务)处理器。

- 改进设计文档
  - 基于[Nablarch开发标准2.3版中进行的修正](https://github.com/nablarch-development-standards/nablarch-development-standards/blob/master/ja/CHANGELOG.md)，进行了以下修正。
    - 示例项目领域定义文档中提供的Nablarch标准验证被更改为符合Jakarta EE的Jakarta Bean Validation的验证功能（Bean验证）。
    - 从单元测试标准中删除了变更历史。

- README.md

  - 由于Nablarch 6系列基于Jakarta EE 10的假设，我们添加了新章节"本文档中Jakarta EE规范的读取方式"。

## 3.5 (2022-10-31)

- 改进示例项目

  - 修正了"项目管理系统(Proman)"说明中描述的构建方法和启动方法。
  - 纠正了设计文档与实现之间的不一致。

## 3.4 (2022-03-31)

- 改进样式指南
  
  - SpotBugs maven插件版本升级到4.5.0.0。
    这是为了通过跟上最新版本来增加可检测错误的数量。
    （SpotBugs4.X还实验性地支持Java 11及更新版本。）
  - 替换为与SpotBugs 4.X兼容的未发布API检查器。
  
- 改进示例项目

  - SpotBugs maven插件版本升级到4.5.0.0。
  - 替换为与SpotBugs 4.X兼容的未发布API检查器。
  - Nablarch版本升级到5u21。
  - javax.ws.rs-api升级到2.1.1。
  - JUnit版本升级到5.8.2。

## 3.3 (2021-03-31)
### 更新
#### 变更
- 改进示例项目
  - CheckStyle版本升级到8.29。
    这是因为版本过时，有可能通过加载无效XML发起XXE攻击。
  - JUnit版本升级到4.13.1。
    这是为了应用[安全修复：TemporaryFolder现在限制对Java 1.7或更高版本上临时文件夹的访问](https://github.com/junit-team/junit4/blob/HEAD/doc/ReleaseNotes4.13.1.md#security-fix-temporaryfolder-now-limits-access-to-temporary-folders-on-java-17-or-later)。
  - jackson-databind版本升级到2.10.5.1。
    这是为了应用[CVE-2020-25649](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2020-25649)问题修复。示例项目没有使用受CVE-2020-25649影响的任何功能，但为了避免在参考时意外使用旧版本而进行了升级。
  - 添加了Find Security Bugs的用户指南。

## 3.2 (2020-12-23)
### 更新
#### 变更
- 更新了英文版。内容与日文版3.1相同。

## 3.1 (2020-09-29)
### 更新
#### 变更
- 改进示例项目
  - 在"Nablarch样式指南"的"如何使用Maven运行ArchUnit"部分中，描述了如何"放置排除检查的文件过滤器"。
  - 在本地开发环境（开发）的配置文件中禁用了反CSRF功能。这是因为在本地开发环境中测试时不需要反CSRF功能。
  - 将Nablarch5u18中添加的REST API单元测试应用于客户管理系统。此外，更新了"示例项目开发指南"中的"单元测试概念(REST)"。
  - 将Nablarch5u18中添加的JAX-RS路径注解路由应用于客户管理系统。

## 3.0 (2020-08-14)
### 更新
#### 添加
- 英文版现已可用
  - 内容与日语版2.2相同。

## 2.2 (2020-06-05)
### 更新
#### 变更
- 示例项目
  - 将Nablarch5u17中添加的反CSRF功能应用于项目管理系统。
- Nablarch功能安全矩阵
  - 补充说明已更改为与Nablarch5u17中添加的CSRF对策相匹配。

## 2.1 (2020-04-28)
### 更新
#### 变更
- Nablarch功能安全矩阵
  - 添加了Nablarch5u16中CSRF措施的补充说明。

## 2.0 (2020-03-31)
### 更新
#### 添加
- Nablarch功能安全矩阵
  - Nablarch系统开发指南已更新，添加了可在方法设计期间参考的Nablarch安全兼容性表。
- 向示例项目添加功能
  - 作为示例项目可用的项目管理系统具有项目搜索功能和项目更新功能。
- 改进测试流程
  - 添加了使用JMeter的自动化回归测试。
- 添加ArchUnit测试代码
  - 随着Nablarch样式指南中添加了ArchUnit实施指南，示例项目中添加了使用ArchUnit的测试。

## 1.0 (2019-09-30)
### 更新
- 第一版发布
