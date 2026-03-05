# 包配置研究

## 包配置的概念

说到包配置，"没有一定的方法"，但有基本概念。
根据项目特点考虑包配置。

基本上，最好确定便于分工的包结构。
如果您划分项目，使交付物的责任范围清晰，如根据项目结构为每个包分配负责人，将更容易推进开发。


以下2种方式（或组合）可用于考虑包配置。

- 按业务功能划分
- 按类角色划分


例如，"会员管理系统"具有以下业务功能。

| 业务名称   | 包名 |
|----------|--------------|
| 入会     | enrollment       |
| 属性变更 | settings       |
| 积分 | point        |

## 按业务功能划分的示例

按业务功能划分时，如下所示。

- com.example.member
  - enrollment
    - XXXAction
    - XXXForm
    - XXXDto
    - YYYAction
    - YYYForm
    - YYYDto
    - ZZZService
  - settings
    - （省略）
  - point
    - （省略）



在项目中进行开发时，通常按业务功能分组分配工作。
例如，分配如下：

- A公司负责xxx子系统
- B负责yyy功能

在这种情况下，将包按业务功能划分更容易进行分工和并行开发，因为只有该成员的工作存储在该包下。
例如，如果包下存在未使用的类，该负责人负责审查需求并删除它。

但是，如果包划分太大，由于一个包中存储了太多类，开发会变得更加困难。
在这种情况下，可以通过将包细分为多个层次来减少一个包中的类数量。
例如，如果"入会"业务功能扩展，创建如`enrollment/review`或`enrollment/campaign`的层次


## 按类角色划分的示例

根据类角色划分如下。

- com.example.member
  - action
    - XXXAction
    - YYYAction
    - （省略）
  - form
    - XXXForm
    - YYYForm
    - （省略）
  - dto
    - XXXDto
    - YYYDto
    - （省略）
  - service
    - ZZZService
    - （省略）

所谓的分层架构更容易通过这种配置实现。
这并不常见，但有时工作是按层而不是按业务功能划分的。
（如表示层和领域层）
在这种情况下，根据类角色划分包更容易。

如果系统规模太大，由于包中类太多，开发会变得困难。
这个问题无法通过这种包配置解决，大型项目应避免这种配置。


### 按类角色划分 - 业务功能的示例

以上两种也可以组合。


- com.example.member
  - action
    - enrollment
      - XXXAction
      - YYYAction
    - settings
      - （省略）
    - point
      - （省略）
  - form
    - enrollment
      - XXXForm
      - YYYForm
    - settings
      - （省略）
    - point
      - （省略）
  - dto
      - XXXDto
      - YYYDto
    - settings
      - （省略）
    - point
      - （省略）
  - service
    - enrollment
      - ZZZService
    - settings
      - （省略）
    - point
      - （省略）

在这种情况下，Action类被聚合到单个包中。由于可以将`com.example.member.action`指定为根包，因此在[routes.xml](https://nablarch.github.io/docs/LATEST/doc/en/application_framework/adaptors/router_adaptor.html)中更容易进行条目设置。
    

### 按业务功能划分 - 类角色的示例

乍一看很好，但由于允许多个action包，很难用Nablarch的[routes.xml](https://nablarch.github.io/docs/LATEST/doc/en/application_framework/adaptors/router_adaptor.html)处理。
如果试图强制使用这种方法，有一个缺点，即URL长度会变长。

- com.example.member
  - enrollment
    - action
      - XXXAction
      - YYYAction
    - form
      - XXXForm
      - YYYForm
    - dto
      - XXXDto
      - YYYDto
    - service
      - ZZZService
  - settings
    - action
    - （省略）
  - point
    - （省略）

