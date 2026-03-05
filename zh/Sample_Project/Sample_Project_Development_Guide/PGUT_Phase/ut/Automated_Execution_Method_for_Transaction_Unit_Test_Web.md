# 业务事务单元测试的自动执行方法（Web）

这里说明使用JUnit自动执行[业务事务单元测试的测试方法（Web）](Test_Method_for_Transaction_Unit_Test_Web.md)中说明的业务事务单元测试的工具。

## 集成到CI时的注意事项
这个自动化工具是为了将业务事务单元测试集成到CI中而准备的。

但是，使用JMeter的这种方式执行时间有变长的倾向。
将本测试集成到CI中时请注意执行时间。  

如果执行时间变成不可接受的长度，请不要将其集成到重复的CI中，而是作为单独的任务提取出来，根据需要执行。


## 工具的位置
项目管理系统中自动执行的工具位于以下位置。

[proman-jmeter](../../../Source_Code/proman-project/proman-jmeter)

## 执行示例场景
`proman-jmeter` 中准备了以下2个业务事务单元测试的示例场景。

1. 登记项目
1. 更新项目

这里说明实际运行2个示例场景的方法。

### 启动项目管理系统
关于项目管理系统的启动方法，请参考项目管理系统的 [README](../../../Source_Code/proman-project/proman-web/README.md)。

### 执行工具
执行工具前，需要将本地JMeter的安装目录设置到工具中。

用文本编辑器打开[proman-jmeter/src/test/resources/env.properties](../../../Source_Code/proman-project/proman-jmeter/src/test/resources/env.properties)，在`jmeter.home`的值中设置本地JMeter的安装目录。

```properties
（省略）
jmeter.home=【这里设置JMeter的安装目录】
（省略）
```

JMeter设置完成后，在命令行移动到`proman-jmeter`目录并执行以下命令。

```
$cd proman-jmeter
$mvn clean test
```

※如果在代理环境下执行工具，启动时需要设置代理选项。
工具默认在没有代理设置的情况下执行JMeter。
执行时请按以下方式设置代理。

```
mvn clean test -Dhttp.proxyHost=<代理主机名> -Dhttp.proxyPort=<代理端口> -Dhttps.proxyHost=<代理主机名> -Dhttps.proxyPort=<代理端口> -Dhttp.nonProxyHosts=localhost
```

测试成功时，命令行会显示如下内容。

```
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
```

## 结构和详细使用方法
关于工具的结构和详细使用方法，请参考工具的 [README](../../../Source_Code/proman-project/proman-jmeter/README.md)。

## 在示例项目以外使用
这个自动化工具不依赖于项目管理系统。
因此，可以仅提取`proman-jmeter`在其他项目中使用。

如果想在示例项目以外的系统中使用本工具，请按以下步骤提取`proman-jmeter`使用。

1. 将`proman-jmeter`目录复制到任意目录
    - 请根据需要更改目录名称
2. 修正`pom.xml`
    - 请将`pom.xml`的`<groupId>`、`<artifactId>`、`<version>`修正为适合使用项目的值
3. 删除示例的测试场景
    - `src/test/resources`下有示例的测试场景(`WA10201`、`WA10203`)，请删除它们。
4. 配置项目使用的测试场景
    - 关于创建新测试场景的步骤，请参考`proman-jmeter`的 [README](../../../Source_Code/proman-project/proman-jmeter/README.md)的「测试场景的创建方法」。
