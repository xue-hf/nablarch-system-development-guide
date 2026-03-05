# 开发环境设置指南的准备


准备帮助开发人员设置本地开发环境的指南。

描述的主要内容如下。

- 先决条件
  - 开发所需的PC规格
  - OS版本
- 要安装的软件
  - 供应来源
  - 版本、版本
- 如果需要特殊设置，设置方法和设置值
  - 代理设置等

由于官方网站提供的安装步骤通常已经足够，
不需要详细的步骤，如截图。
它是基于是否存在特殊程序以及项目成员的熟练程度创建的。


可能使用的主要软件如下。

| 项目                  | 产品示例                |
|------------------------|-----------------------------|
| JDK                    | Eclipse Temurin             |
| RDBMS                  | PostgreSQL、Oracle Database |
| 构建工具           | Maven、Gradle               |
| IDE                    | Eclipse、IntelliJ IDEA      |
| 版本控制工具   | Git、SVN                    |
| 浏览器            | Google Chrome               |
| 数据建模工具 | SI Object Browser ER        |

-----

实际指南的形象如下所示。

# xxx项目开发环境构建指南

## 先决条件

### 开发用PC规格


| 必需/推荐 | 项目     | 规格              |
|-----------|----------|-----------------------|
| 必需      | OS       | Windows 10 Pro 64bit  |
| 必需      | CPU      | Core i7-8550U或更高    |
| 必需      | 内存   | 8GB或更多              |
| 推荐      | 显示器   | 全高清或更高           |
| 推荐      | 磁盘 | SSD                   |


## 开发环境构建步骤

| 项目                  | 名称                 | 版本、版本等  | 供应来源                                                                                                            |
|-----------------------|----------------------|-------------------------|--------------------------------------------------------------------------------------------------------------------------|
| JDK                   | Eclipse Temurin      | OpenJDK 21              | https://adoptium.net/temurin/                                                                                            |
| RDBMS                 | PostgreSQL           | 16                      | https://www.postgresql.org/download/windows/ <br>（实际项目应指导固定版本） |
| 构建工具           | Apache Maven         | 3.9.9                   | https://maven.apache.org/                                                                                                |
| IDE                   | IntelliJ IDEA        | Community Edition       | https://www.jetbrains.com/idea/                                                                                          |
| 版本控制工具 | Git                  | Git for Windows         | https://gitforwindows.org/                                                                                               |
| 浏览器               | Google Chrome        | -                       | https://www.google.com/chrome/                                                                                           |
| 数据建模工具    | SI Object Browser ER | SI Object Browser ER 23 | https://products.sint.co.jp/ober/trial <br>（使用内部许可证）                                                       |
| Office工具           | Microsoft Office     | Microsoft 365           | - <br>（使用内部许可证）                    f                                                                       |
