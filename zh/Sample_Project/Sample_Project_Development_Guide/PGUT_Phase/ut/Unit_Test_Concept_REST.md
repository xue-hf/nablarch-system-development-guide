# 单元测试的概念（REST）

REST原则上遵循[Nablarch标准的测试方法](https://nablarch.github.io/docs/LATEST/doc/development_tools/testing_framework/index.html)。

记载开发者创建的交付物及其测试方法。

| 交付物         | 桌上 | 类单元 | 请求单元 |
| -------------- | ---- | ---------- | -------------- |
| Action         | -    | -          | o              |
| Form           | o    | o          | o              |
| 领域类 | o    | -          | o              |
| Service        | -    | o          | o              |
| SQL文件    | o [^1] | -          | o              |
| Entity         | -    | -          | o              |
| DTO            | -    | -          | o              |

[^1]: SQL的确认不仅进行桌上确认，还使用SQL Executor进行动作确认。

## Action

在请求单元测试中进行动作确认。

## Form

与[单元测试的概念（Web）](Unit_Test_Concept_Web.md#form)相同。

## 领域类

与[单元测试的概念（Web）](Unit_Test_Concept_Web.md#领域类)相同。

## Service

与[单元测试的概念（Web）](Unit_Test_Concept_Web.md#service)相同。

## SQL文件

与[单元测试的概念（Web）](Unit_Test_Concept_Web.md#sql文件)相同。

## Entity

与[单元测试的概念（Web）](Unit_Test_Concept_Web.md#entity)相同。

## DTO

与[单元测试的概念（Web）](Unit_Test_Concept_Web.md#dto)相同。
