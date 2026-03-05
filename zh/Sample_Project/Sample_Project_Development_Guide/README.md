# 示例项目开发指南

- [示例项目开发指南](#示例项目开发指南)
  - [开发流程](#开发流程)
  - [需求定义阶段](#需求定义阶段)
    - [需求定义人员](#需求定义人员)
      - [界面原型制作](#界面原型制作)
  - [设计阶段](#设计阶段)
    - [设计人员](#设计人员)
      - [设计（通用）](#设计通用)
      - [界面设计](#界面设计)
      - [Web服务设计](#web服务设计)
    - [数据建模人员](#数据建模人员)
      - [数据定义](#数据定义)
      - [数据库设计](#数据库设计)
  - [PGUT阶段](#pgut阶段)
    - [应用工程师](#应用工程师)
      - [应用实现（通用）](#应用实现通用)
      - [应用实现（Web）](#应用实现web)
      - [应用实现（批处理）](#应用实现批处理)
      - [应用实现（REST）](#应用实现rest)
      - [类单元测试编写（通用）](#类单元测试编写通用)
      - [类单元测试编写与执行（Web）](#类单元测试编写与执行web)
      - [类单元测试编写与执行（批处理）](#类单元测试编写与执行批处理)
      - [类单元测试编写与执行（REST）](#类单元测试编写与执行rest)
      - [业务事务单元测试执行（通用）](#业务事务单元测试执行通用)
      - [业务事务单元测试执行（Web）](#业务事务单元测试执行web)
      - [业务事务单元测试执行（批处理）](#业务事务单元测试执行批处理)
  - [团队开发环境](#团队开发环境)

本文档介绍示例项目的开发方法。
参与示例项目开发的人员，请仔细阅读本开发指南，并按照本指南进行开发。

本开发指南由架构师负责维护管理。
如对本开发指南有任何疑问，请咨询架构师。

本开发指南涵盖从需求定义阶段到PGUT阶段的内容。

## 开发流程

请参阅以下文档了解开发流程：

- [使用Nablarch的开发流程](../../Sample_Project/設計書/Nablarchを使用した開発の流れ.xlsx?raw=true)

该文档展示了各阶段与角色的组合、工作内容及交付物。
请确认您所担任角色的工作内容和交付物。

以下将按照开发流程中展示的角色和任务，分别提供相应的指南。

## 需求定义阶段

### 需求定义人员

#### 界面原型制作

- [界面原型存放位置](../Design_Document/A1_Project_Management_System/010_Requirements_Definition/020_Screen_Mockup)
- [界面原型制作指南](Requirements_Definition/Screen_Mockup_Creation_Guide.md)
- [UI标准](../Design_Document/A1_Project_Management_System/020_Architecture_Design/020_Development_Standards/010_Design_Standards)
  - 制作界面原型时请参考UI标准。
- [设计文档格式](https://github.com/nablarch-development-standards/nablarch-development-standards/tree/master/030_%E8%A8%AD%E8%A8%88%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88/010_%E3%83%95%E3%82%A9%E3%83%BC%E3%83%9E%E3%83%83%E3%83%88)
  - 界面清单和界面迁移图将在制作界面原型时一并制作。

## 设计阶段

### 设计人员

#### 设计（通用）

- 设计文档存放位置
  - [项目管理系统设计文档存放位置](../Design_Document/A1_Project_Management_System/030_Application_Design)
  - [客户管理系统设计文档存放位置](../Design_Document/B1_Client_Management_System/030_Application_Design)
- [设计文档格式](https://github.com/nablarch-development-standards/nablarch-development-standards/tree/master/030_%E8%A8%AD%E8%A8%88%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88/010_%E3%83%95%E3%82%A9%E3%83%BC%E3%83%9E%E3%83%83%E3%83%88)
  - 直接使用Nablarch开发标准提供的格式。
- [设计阶段的测试准备工作](Design/Testing_Preparation_in_Design_Phase.md)（单元测试用例设计）
  - 在设计阶段创建测试数据和测试用例。详情请参考上述链接。
- [SQL文件创建](Design/SQL_File_Creation.md)（SQL验证）
  - 在设计阶段创建SQL。详情请参考上述链接。

#### 界面设计

- [截图获取方法](Design/How_to_take_screenshots.md)

#### Web服务设计

- [WebAPI的URL设计](Design/WebAPI_URL_Design.md)

### 数据建模人员

#### 数据定义

- [领域定义的进行方式](Design/How_to_Define_Domains.md)
- [代码设计的进行方式](Design/How_to_Design_Codes.md)

#### 数据库设计

- [数据库设计标准](../Design_Document/A1_Project_Management_System/020_Architecture_Design/020_Development_Standards/010_Design_Standards)
  - 逻辑设计和物理设计都需要参考。

## PGUT阶段

### 应用工程师

#### 应用实现（通用）

- [开发环境构建指南](PGUT_Phase/Development_Environment_Setup_Guide.md)
- 源代码存放位置
  - 项目管理系统（Proman）
    - [项目管理系统源代码存放位置](./Source_Code/proman-project)
  - 客户管理系统（Climan）
    - [客户管理系统源代码存放位置](./Source_Code/climan-project)
- [项目・包结构](PGUT_Phase/pg/Project_Package_Structure.md)
- [命名规范](PGUT_Phase/pg/Naming_Conventions_for_Coding.md)
- [静态分析检查](PGUT_Phase/pg/How_to_Check_Coding_Standards.md)
- [静态分析检查违规时的应对方法](PGUT_Phase/pg/How_to_Respond_to_Static_Analysis_Violations.md)

#### 应用实现（Web）

- 概述
  - [Web应用概述](PGUT_Phase/pg/Web_Application_Overview.md)
- 实现方法
  - [一般处理的实现方法（Web）](PGUT_Phase/pg/Implementation_Methods_for_General_Processing_Web.md)
  - [错误发生时的处理方法（Web）](PGUT_Phase/pg/Error_Handling_Methods_Web.md)

#### 应用实现（批处理）

- 概述
  - [批处理应用概述](PGUT_Phase/pg/Batch_Application_Overview.md)
- 实现方法
  - [一般处理的实现方法（批处理）](PGUT_Phase/pg/Implementation_Methods_for_General_Processing_Batch.md)

#### 应用实现（REST）

- 概述
  - [REST应用概述](PGUT_Phase/pg/REST_Application_Overview.md)
- 实现方法
  - [Service类的实现方法](PGUT_Phase/pg/How_to_Implement_Service_Classes.md)

#### 类单元测试编写（通用）

- [JavaDoc规范](PGUT_Phase/pg/JavaDoc_Standards.md)
- [版本管理规则](PGUT_Phase/Version_Management_Rules.md)

#### 类单元测试编写与执行（Web）

- [单元测试概念（Web）](PGUT_Phase/ut/Unit_Test_Concept_Web.md)
- [自动化子功能单元测试的测试方法（Web）](PGUT_Phase/ut/Test_Method_for_Automated_Subfunction_Unit_Test_Web.md)

#### 类单元测试编写与执行（批处理）

- [单元测试概念（批处理）](PGUT_Phase/ut/Unit_Test_Concept_Batch.md)

#### 类单元测试编写与执行（REST）

- [单元测试概念（REST）](PGUT_Phase/ut/Unit_Test_Concept_REST.md)

#### 业务事务单元测试执行（通用）

- [证据获取方法（日志和数据库转储）](PGUT_Phase/ut/How_to_Collect_Evidence.md)
- [JMeter使用指南](PGUT_Phase/ut/JMeter_Usage_Guide.md)

#### 业务事务单元测试执行（Web）

- [业务事务单元测试的测试方法（Web）](PGUT_Phase/ut/Test_Method_for_Transaction_Unit_Test_Web.md)
- [业务事务单元测试的自动化执行方法（Web）](PGUT_Phase/ut/Automated_Execution_Method_for_Transaction_Unit_Test_Web.md)

#### 业务事务单元测试执行（批处理）

- [业务事务单元测试的测试方法（批处理）](PGUT_Phase/ut/Test_Method_for_Transaction_Unit_Test_Batch.md)

## 团队开发环境

- [CI说明](Development_Environment/CI_Description.md)
