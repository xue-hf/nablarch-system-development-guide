# CI说明

## 使用软件

- Jenkins ver. 2.414.1
- Apache JMeter ver. 5.6.3
   - 交易单元测试的自动测试需要。  
     请预先安装在Jenkins运行的服务器上。

## Pipeline定义的位置

- 请参考proman-project下的Jenkinsfile(develop分支)。

## 管道定义使用的语法

-  Declarative Pipeline  
   补充：Jenkins的Pipeline种类请参考[这里](https://jenkins.io/doc/book/pipeline/)。

## 管道处理概要

Jenkins每分钟轮询变更，在变更发生时进行构建。

- 对所有分支进行单元测试和静态分析
- 针对develop分支部署到演示环境
- 对演示环境进行交易单元测试

按以下顺序进行。

- １．编译及单元测试
- ２．静态分析

以下仅develop分支实施。

- ３．演示服务器配置用jar文件的构建
- ４．部署到演示服务器
- ５．自动执行交易单元测试

构建结果会通知到聊天工具。
