# 编码规范的检查方法

这是在本地PC上检查编码规范的指南。  
请在请求审查前执行。

## 格式

- [Java代码格式化程序](https://github.com/Fintan-contents/coding-standards/blob/main/java/code-formatter.md)  
  请按照解说使用格式化程序。

## 编码规范检查

请使用以下任一方法进行检查。
- [CheckStyle-IDEA - Plugins | JetBrains](https://plugins.jetbrains.com/plugin/1065-checkstyle-idea)  
  检查使用的规则位于/proman-project/tools/static-analysis/checkstyle。
- Maven

### 使用Maven执行Checkstyle的方法

可以使用以下命令执行检查。

```sh
mvn checkstyle:check
```

如果存在检查违规，会在控制台输出如下所示的指出内容。

```
[INFO] --- maven-checkstyle-plugin:3.0.0:check (default-cli) @ checkstyle-example ---
[INFO] There is 1 error reported by Checkstyle 6.18 with C:\example\checkstyle-example/checkstyle/nablarch-checkstyle.xml ruleset.
[ERROR] src\main\java\com\example\App.java:[9,5] (javadoc) JavadocMethod: Javadoc コメントがありません。
```

通过所有检查时，控制台只会输出以下一行。

```
[INFO] --- maven-checkstyle-plugin:3.0.0:check (default-cli) @ checkstyle-example ---
```



## 检测可能有缺陷的代码

### 使用Maven执行SpotBugs的方法

可以使用以下命令执行检查。

```sh
mvn spotbugs:check
```

如果存在检查违规，会在控制台输出如下所示的指出内容。

```
[INFO] --- spotbugs-maven-plugin:4.5.0.0:check (default-cli) @ spotbugs-example ---
[INFO] BugInstance size is 1
[INFO] Error size is 0
[INFO] Total bugs: 1
[INFO] String オブジェクトを == や != を使用して比較しています。com.example.App.main(String[]) [com.example.App] 該当箇所 App.java:[line 9] ES_COMPARING_STRINGS_WITH_EQ
```

通过所有检查时，会在控制台输出如下内容。

```
[INFO] --- spotbugs-maven-plugin:4.5.0.0:check (default-cli) @ spotbugs-example ---
[INFO] BugInstance size is 0
[INFO] Error size is 0
[INFO] No errors/warnings found
```

## 检测可能违反架构的代码

### 使用Maven执行ArchUnit测试的方法

可以使用以下命令执行测试。

```sh
mvn test
```

如果存在违规，会显示测试内容和违规对象，如下所示。

```
[ERROR] Failures:
[ERROR]   ServiceClassRuleTest.DaoContextをfieldに持つ場合private_finalであるがstaticじゃないこと Architecture Violation [Priority: MEDIUM] - Rule 'fields that have raw type nablarch.common.dao.DaoContext and are declared in classes that have simple name ending with 'Service' should be final and should not be private and should be static' was violated (2 times):
Field <com.nablarch.example.proman.web.project.ProjectService.universalDao> does not have modifier STATIC in (ProjectService.java:0)
Field <com.nablarch.example.proman.web.project.ProjectService.universalDao> has modifier PRIVATE in (ProjectService.java:0)
```

通过所有测试时，会在控制台输出如下内容。

```sh

[INFO] Results:
[INFO]
[INFO] Tests run: xx, Failures: 0, Errors: 0, Skipped: 0
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
```
