# Nablarch批处理模式

## 按启动方法分类

[Nablarch批处理](https://nablarch.github.io/docs/LATEST/doc/en/application_framework/application_framework/batch/nablarch_batch/index.html)根据启动方法分为两种类型：

- [按需批处理](https://nablarch.github.io/docs/LATEST/doc/en/application_framework/application_framework/batch/nablarch_batch/architecture.html#nablarch-batch-each-time-batch)
    - 每次启动一个进程并执行批处理
    - 用于定期批处理，如每日或每月
- [使用表作为队列的消息传递](https://nablarch.github.io/docs/LATEST/doc/en/application_framework/application_framework/messaging/db/index.html)
    - 保持进程运行，定期监控数据库中的表，并逐个处理未完成的记录
    - 用于接受在线处理的请求并异步执行批处理

## 按输入/输出分类

除此之外，批处理还可以通过输入和输出的组合分为以下三种模式。

- FILE到DB
- DB到DB
- DB到FILE

组合如下。

|          | FILE到DB | DB到DB | DB到FILE |
|----------|------------|----------|------------|
| 按需批处理 | A         | A       | A         |
| 常驻批处理     | C          | A       | B         |

- A：使用
- B：从机制上讲是可能的，但通常不使用
- C：不使用

（常驻批处理通常监控数据库，因此没有与FILE到DB的组合）


### FILE到DB

- 此批处理程序用于将外部接收的文件导入系统。
- 创建批处理程序来导入文件。
- 导入目标不是业务表，而是临时存储表。
- 临时表具有与文件布局一对一映射的列。

在FILE到DB批处理中，尽可能不添加任何业务流程地将文件INSERT到临时表中。
这提供了以下好处：

- 将程序合并到DB后，可以使用RDB的强大功能。
  - 事务
  - SQL
     - 传统的匹配可以用SQL JOIN代替
     - 传统的控制中断处理在某些情况下可以用GROUP BY代替
- 可以使用Nablarch的文件导入功能（可选）
  - 如果在导入文件时发生故障，可以恢复导入
  
  
### DB到DB

- 输入是SELECT语句结果集的每条记录。
- 接收一条记录的数据并更新DB。
- 单条记录处理过程中进行的所有更新都在同一事务下执行，因此发生故障时不会不一致。

### DB到FILE

- 输入是SELECT语句结果集的每条记录。
- 接收一条记录的数据并写入文件。（通常是一行）

虽然DB是事务管理的，但文件写入不受管理，因此发生故障时可能不一致。


### 上述之外的组合（FILE到FILE）

例如，常见的批处理过程是"在匹配两个文件的同时输出一个文件"。
在这种情况下，意味着FILE到FILE，但这种形式不在Nablarch批处理中使用。
在将每个文件导入DB后，可以通过SQL中的JOIN执行相同的处理。

虽然可以使用Nablarch批处理来执行大型机批处理中常见的文件处理，如匹配和控制中断，但存在批处理程序复杂、难以确定在文件和DB中分别处理多少的问题。
相反，使用上述模式的组合将使每个批处理更简单、更易于设计，并且不太可能包含错误。


## 重要注意事项

### 移动/复制文件

执行FILE到DB或DB到FILE时，批处理过程中不包含移动或复制文件。

假设实现以下批处理过程。

1. 将文件移动到指定目录（初始化过程）
2. 读取步骤1中移动的文件并注册到DB（主过程）

如果在步骤2中处理失败，则需要在重新执行之前将输入文件返回到原始目录的操作。

通过单独移动和复制文件，可以获得以下优点。

- 重新执行变得更容易
- 文件导入批处理的单元测试变得更容易
- 由于未实现文件的移动和复制，因此不需要移动和复制的单元测试。

