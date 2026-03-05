# 静态分析检查违规发生时的应对方法

## 原则性思考方式

遵循编码规范的运用指南。

- [Checkstyle运用指南](../../PGUT_Phase/proman-style-guide/java/staticanalysis/checkstyle/docs/Ops-Rule.md)
- [SpotBugs运用指南](../../PGUT_Phase/proman-style-guide/java/staticanalysis/spotbugs/docs/Ops-Rule.md)
- [ArchUnit运用指南](../../PGUT_Phase/proman-style-guide/java/staticanalysis/archunit/docs/Ops-Rule.md)

## 本项目的具体应对方法

原则上，解决所有警告。
如果警告无法解决/或有合理理由不应强行解决，请按以下步骤申请排除。

- 开发人员创建记载排除申请的Redmine工单，并将负责人更改为架构师
- 架构师确认记载内容
  - 记载内容合理时，进行Checkstyle、SpotBugs、ArchUnit的排除设置，并将工单返回给开发人员
  - 记载内容不合理时，将工单退回给开发人员
- 开发人员确认排除设置完成后关闭工单

### Checkstyle排除设置方法

本项目采用「行注释排除设置」。
这是因为「排除设置文件排除设置」无法进行细致的排除设置，
可能会无意中将不应排除的违规也排除。

``` java
   private int counter_;  // SUPPRESS CHECKSTYLE #12345
```

在行注释末尾记载Redmine工单号。
这样可以跟踪排除设置的理由和经过。

### SpotBugs排除设置方法

采用「过滤器文件排除」。
排除设置为方法单位，因此预先分割方法使排除范围最小化。
如果将庞大的方法设置为排除，会同时排除其他违规，可能导致遗漏。

记载排除设置时，请在注释中记载Redmine工单号。

``` xml
    <!-- #12345 -->
    <Bug pattern="UPU_UNPUBLISHED_API_USAGE"/>
    <Class name="com.example.Foobar"/>
    <Method name="baz" params="java.lang.String, int"/>
```

### 使用不许可API的设置变更

如果使用不许可API的设置中有项目应该添加到白名单的API，请追记到设置文件。
特别是项目中使用Nablarch以外的库时，需要变更许可API。

但是，如果只有特定类使用该API，则不添加到白名单，而是进行SpotBugs的排除设置。
因为添加到白名单后，所有类都可以使用了。

### ArchUnit的测试对象排除方法

本项目在测试中采用「排除对象类设置」。
这是因为ArchUnit对目标包下的类、方法、构造函数、字段等进行目标筛选，而这些对象中能够通用排除的只有类。

另外，设置文件（`archunit_ignore_patterns.txt`）中的设置会使设置的对象在所有测试中被忽略，因此本项目不使用。

测试对象是类和其他情况时，指定方法不同，请注意。

测试对象是类（包括层）时，通过在`doNotBelongToAnyOf`方法中指定特定类名，可以将该类及该类内定义的类从测试对象中排除。

``` java
@ArchTest
public static final ArchRule Action类必须继承BatchAction =
        ArchRuleDefinition.classes()
        .that().haveSimpleNameEndingWith("Action")
        .and().doNotBelongToAnyOf(
            PromanExampleAction.class,    // #12345
            PromanServiceAction.class)    // #12346
        .should().beAssignableTo(BatchAction.class);
```

要排除特定类内定义的字段或方法等时，使用`areNotDeclaredIn`方法可以从测试对象中排除。

``` java
@ArchTest
public static final ArchRule 以DaoContext为参数的方法必须是包私有 =
        ArchRuleDefinition.methods()
        .that().haveRawParameterTypes(DaoContext.class)
        .and().areNotDeclaredIn(PromanExamAction.class) // #1234
        .should().bePackagePrivate();
```

另外无论哪种情况，都只在一行记载要排除的类，并在行注释中记载Redmine工单号。
这样可以跟踪排除设置的理由和经过。
