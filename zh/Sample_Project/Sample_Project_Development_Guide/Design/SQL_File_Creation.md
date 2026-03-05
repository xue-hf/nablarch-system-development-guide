# SQL文件创建

本项目在设计阶段创建SQL文件。

虽然需要在设计书中编写伪SQL，但如果凭空创建，可能无法确保足够的质量。
因为伪SQL无法进行语法检查，也无法确认执行结果的合理性。

通常SQL文件是PGUT阶段的交付物，但在本项目中被定位为设计阶段的交付物。
设计者基于通用测试数据以及自己创建的测试数据，
执行SQL并确认合理性后进行创建。

过去需要在脑海中想象SQL的同时在设计书中记载，
因此，即使有模糊的描述或表名列名错误，也要到PGUT阶段才能发现，
增加了设计负责人和PGUT负责人的负担。
本项目采用在设计阶段进行SQL动作确认的方针，因此可以期待质量提升。

关于SQL文件的名称和放置位置、SQL ID的命名规范，请参考[编码命名规范](../PGUT_Phase/pg/Naming_Conventions_for_Coding.md#SQL文件)。
另外，关于SQL的写法，请参考Nablarch解说书的[数据库访问(JDBC包装器)](https://nablarch.github.io/docs/LATEST/doc/application_framework/application_framework/libraries/database/database.html)。

SQL的执行使用[SQL Exectutor](https://github.com/nablarch/sql-executor)。
执行方法请参考`SQL Exectutor`的README。

