# Nablarch反模式

如果您在不考虑Nablarch假设的用法的情况下进行设计和制造，
可能会导致重大返工、性能不佳，或在最坏的情况下导致生产故障。

以下是一些实际错误的示例。

## Web应用程序

### 由于对组件生命周期的误解导致的多线程错误

Nablarch[系统仓库](https://nablarch.github.io/docs/LATEST/doc/en/application_framework/application_framework/libraries/repository.html#repository)具有DI容器功能，但组件生命周期与其他DI容器不同。

Nablarch系统仓库中管理的组件生命周期是`单例`。
将默认生命周期误解为`原型`或`请求`并重写组件状态将影响使用相同组件的其他线程和请求。

为确保不会嵌入此类错误，需要了解系统仓库管理的组件生命周期。

使用Nablarch时，不需要从系统仓库获取组件来创建正常业务应用程序代码的情况并不多（创建系统基础部分等除外）。
由于组件生命周期是`单例`，除了初始化过程外，它不用于重写组件状态。
如果您看到更改组件状态的代码，需要怀疑这可能是由于上述误解导致的错误。

## Nablarch批处理

如果在设计和实现批处理时不了解框架的工作原理，可能会创建结构错误的批处理。
即使在这种情况下，作为批处理过程也可能满足业务需求，
但随着批处理数量的增加，性能可能会下降，或者处理可能会异常结束。
此类缺陷可能无法通过测试少量项目的单元测试阶段发现，通常只有在项目结束时使用大量数据进行测试时才会发现。
了解框架的工作原理以避免错误的设计或实现。

以下是错误实现的示例。

### N+1问题

"N+1"中的"N"是createReader方法创建的读取器持有的数据数量（SELECT命中数）。
在Nablarch批处理中，当基于输入数据再次发出SELECT时，问题发生在handle方法中。

随着处理对象数量的增加，性能会下降。
在createReader发出的SQL中，可以通过一个SQL语句获取（JOIN）来避免问题。

如果可以通过一个SQL语句获取数据，则无论处理目标数量如何，数据获取只需要第一个SQL。
然而，具有N+1问题的批处理可能导致严重的性能下降。
如果处理目标是100个，将发出101个SQL语句，如果是10,000个，将发出10,001个SQL语句。


#### 不好的示例

在下面的示例中，对于获取的收入SQL数量，收入明细SQL执行了+1次。

##### createReader方法

```sql
SELECT
  REVENUE_ID,
  REVENUE_DATE
FROM
  REVENUE
WHERE REVENUE_DATE = ?
```

##### handle方法

```sql
SELECT
  REVENUE_STATEMENT_ID,
  AMOUNT_OF_MONEY
FROM
  REVENUE_STATEMENT
WHERE REVENUE_ID = ?
```


#### 好的示例

通过执行JOIN，可以用一个SQL语句获取必要的数据，不需要在handle方法中发出SQL语句。

createReader
```sql
SELECT
  REVENUE.REVENUE_ID,
  REVENUE.REVENUE_DATE,
  REVENUE_STATEMENT.REVENUE_STATEMENT_ID,
  REVENUE_STATEMENT.AMOUNT_MONEY
FROM REVENUE
INNER JOIN REVENUE_STATEMENT ON REVENUE.REVENUE_ID = REVENUE_STATEMENT.REVENUE_ID
WHERE REVENUE.REVENUE_DATE = ?
```

### 不受框架控制的循环处理

它是"自行发出SELECT语句并循环以使用handle方法执行注册更新处理"的反模式。
框架中的循环定期提交。但对于自循环不执行提交。
因此，随着更新数量的增加，事务日志会变长。

#### 不好的示例

``` {.java}
public Result handle(ExecutionContext context) {
   // 搜索执行
   SqlResultSet sqlResultSet = search("SEARCH");
   // 自行处理
   for (SqlRow row : sqlResultSet) {
       // :
       // 更新处理

   }
}
```


如果搜索结果数量很大，将在一个事务内执行大量UPDATE语句。
特别是，使用[NoInputDataBatchAction](https://nablarch.github.io/docs/LATEST/javadoc/nablarch/fw/action/NoInputDataBatchAction.html)执行这样的循环是典型的错误。

过去，有案例在循环中执行一定次数后执行提交，以自行进行事务控制，从而可以处理大量记录。这意味着必须自行重新实现框架执行的处理，这可能导致质量和生产力下降。


### 解决方案

通过框架管理的循环处理而不是自循环处理来实现。
在上述示例的情况下，handle中发出的SQL将由createReader执行。


## Jakarta Batch兼容批处理


### 误用batchlet

此反模式与上述"不受框架控制的循环处理"（Nablarch批处理）相同。
当使用Batchlet实现应该使用Chunk设计和实现的批处理时，会出现相同的问题。

如[批处理类型](https://nablarch.github.io/docs/LATEST/doc/en/application_framework/application_framework/batch/jsr352/architecture.html#jsr352-batch-type)中所述，需要了解每种批处理的目的并适当使用。

| 批处理类型 | 应用                                                                                           |
|--------------|------------------------------------------------------------------------------------------------|
| Batchlet     | 从外部系统检索文件或用一个SQL语句完成处理的过程                             |
| Chunk        | 从文件和数据库等输入数据源读取记录并执行业务处理的过程 |
