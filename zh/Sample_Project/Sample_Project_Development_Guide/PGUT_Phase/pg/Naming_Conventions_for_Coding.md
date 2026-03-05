# 编码命名规范

## URL

Action类的方法名确定后，URL也就确定了，因此无需单独决定。  
（Action类的方法名后述）

补充：  
Action类的方法名与URL的关联在以下设置文件中进行。  
`proman-web/src/main/resources/routes.xml`

补充:
关于Web服务的URL请参考[WebAPI的URL设计](../../Design/WebAPI_URL_Design.md)。

## JSP
### 放置位置的命名

- `src/main/webapp/WEB-INF/view/` + 功能名  
  示例：`src/main/webapp/WEB-INF/view/project`
  跨功能使用的画面放在common目录中。
  另外错误画面放在errorPages目录中。
  common、errorPages由架构师管理，如需添加请咨询架构师。

### 文件名

| JSP类型        | 命名规范                               | 示例                       |
| ---------------- | -------------------------------------- | ------------------------ |
| 各处理的画面 | 表示处理的单词 + .jsp                  | create.jsp, update.jsp   |
| 确认画面         | confirmationOf + 表示处理的单词 + .jsp | confirmationOfUpdate.jsp |
| 完成画面         | completionOf + 表示处理的单词 + .jsp   | completionOfUpdate.jsp   |

## SQL文件

### 放置位置的命名
- `src/main/resources` + 存储查询结果的Entity或DTO的包名  
   示例： `src/main/resources/com/nablarch/example/proman/entity/`

### 文件名

| 命名规范                               | 示例          |
| -------------------------------------- | ----------- |
| Entity类名或DTO类名 + .sql | Project.sql |

### SQL ID

#### 查询
| 情况                       | 命名规范                                                                | 示例                                           |
| ---------------------------- | ----------------------------------------------------------------------- | -------------------------------------------- |
| 通常                         | FIND_ + 表名 + BY_ +搜索条件的列                              | FIND_CLIENT_BY_CLIENT_ID                     |
| 连接2个表的情况  | FIND_ + 主表名 + WITH + 副表名 + BY_ +搜索条件的列  | FIND_PROJECT_WITH_ORFANIZATION_BY_PROJECT_ID |
| 搜索条件的列较多时 | FIND_ + 简洁表示要搜索什么的关键词                          | FIND_AUTHORIZED_REQUEST                      |


## Session的键名

| 命名规范                                                     | 示例                        |
| ------------------------------------------------------------ | ------------------------- |
| Action类名(首字母小写) + Entity类名或DTO类名 | projectCreateActionProject |



## Java源代码
### 类名

| 类        | 命名规范                             | 示例                  | 备注               |
| ------------- | ------------------------------------ | ------------------- | ------------------ |
| Action类  | 简洁表示业务的单词 + Action        | ProjectCreateAction | 按系统功能设计书单位创建 |
| Form类    | 参照「Form类名的详细」       | ProjectCreateForm   |                    |
| Dto类     | 参照「DTO类名的详细」        | -                   |                    |
| Service类 | 功能名 + Service                     | ProjectService      | 按功能单位创建 |

#### Form类名的详细

| 用途                                                                 | 命名规范                     | 示例                       |
| -------------------------------------------------------------------- | ---------------------------- | ------------------------ |
| 用于存储从其他功能(搜索列表画面等)跳转时的参数的Form | 表示交易的名称 + InitialForm | ProjectUpdateInitialForm |
| 用于存储输入画面输入的数据的Form                               | 表示输入画面的名称 + Form    | ProjectUpdateForm        |


#### DTO类名的详细

| 用途                                       | 命名规范                                                       | 示例                         |
| ------------------------------------------ | -------------------------------------------------------------- | -------------------------- |
| 存储连接多个表的表 | 去除SQL ID开头的「FIND」并转换为驼峰命名 + DTO | ProjectWithOrganizationDTO |
| 数据传输用                               | 简洁表示数据的关键词 + DTO                             | -                          |


### 方法名
#### Action类
| 处理           | 命名规范                    |
| -------------- | --------------------------- |
| 初始显示       | index                       |
| 更新输入       | enterUpdate                 |
| 更新确认       | confirmUpdate               |
| 更新           | update                      |
| 注册输入       | enterRegistration           |
| 注册确认       | confirmRegistration         |
| 注册           | register                    |
| 列表显示       | list                        |
| 详细显示       | show                        |
| 删除确认       | confirmDeletion             |
| 删除           | delete                      |
| 下载           | download                    |
| 上传           | upload                      |

## 标签文件
### 放置位置的命名

- `/WEB-INF/tags/` + 功能名  
  示例：`/WEB-INF/tags/project/`

### 文件名

| 命名规范                               | 示例          |
| -------------------------------------- | ----------- |
| 简洁表示标签功能的单词 + .tag | projectListTable.tag |

## CSS
### 放置位置的命名

- `/css/`  
  将所有CSS文件放在此目录中。

### 文件名

| 命名规范                               | 示例          |
| -------------------------------------- | ----------- |
| 简洁表示CSS用途的单词 + .css | common.css |

## JavaScript
### 放置位置的命名

- `/javascripts/`  
  将所有JavaScript文件放在此目录中。

### 文件名

| 命名规范                               | 示例          |
| -------------------------------------- | ----------- |
| 简洁表示JavaScript用途的单词 + .js | common.js |
