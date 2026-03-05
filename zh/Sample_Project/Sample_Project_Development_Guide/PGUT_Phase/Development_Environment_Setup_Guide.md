# 开发环境构建指南

## 前提条件

### 开发用PC规格

| 必需/推荐 | 项目     | 规格              |
| --------- | -------- | --------------------- |
| 必需      | OS       | Windows 10 Pro 64bit  |
| 必需      | CPU      | Core i7-8550U 以上    |
| 必需      | 内存   | 8GB 以上              |
| 推荐      | 显示器   | 全高清 以上           |
| 推荐      | 磁盘 | SSD                   |


## 开发环境构建步骤

安装以下软件。

| 项目                                       | 名称                   | 版本、版本等           | 获取地址                                          | 补充                                                              |
| ------------------------------------------ | -------------------- | ----------------------- | -------------------------------------------- | --------------------------------------------------------------- |
| JDK                                        | Eclipse Temurin      | OpenJDK 21              | https://adoptium.net/temurin/                |                                                                 |
| RDBMS                                      | PostgreSQL           | 16                      | https://www.postgresql.org/download/windows/ | 实际项目中应固定版本。                                     |
| 构建工具                               | Apache Maven         | 3.9.9                   | https://maven.apache.org/                    |                                                                 |
| IDE                                        | IntelliJ IDEA        | Community Edition       | https://www.jetbrains.com/idea/              |                                                                 |
| 版本管理工具                       | Git                  | Git for Windows         | https://gitforwindows.org/                   |                                                                 |
| 浏览器                                   | Google Chrome        | -                       | https://www.google.com/chrome/               |                                                                 |
| 数据建模工具                     | SI Object Browser ER | SI Object Browser ER 23 | https://products.sint.co.jp/siob/trial       | 使用公司内部许可证。                                                   |
| 窗口大小指定工具                 | Sizer                | Sizer v3.34             | https://www.brianapps.net/sizer/             |                                                                 |
| 单元测试用数据转储工具             | YoyoTool             | 3.1-SNAPSHOT            | [Sample_Project/Design_Document/A1_Project_Management_System/080_Tools/DUMP_3.1-SNAPSHOT.zip](../../Design_Document/A1_Project_Management_System/080_Tools/DUMP_3.1-SNAPSHOT.zip) | 已针对本项目进行初始设置。请务必从此处获取。<br/>本工具需要配置Java 8路径后执行。 |
| 回归测试用请求记录工具 | Apache JMeter        | 5.6.3                   | http://jmeter.apache.org/download_jmeter.cgi |                                                                 |
| Office工具                               | Microsoft Office     | Microsoft 365           | -                                            | 使用公司内部许可证。                                      |


## 开发环境构建补充

对需要补充说明的安装工具进行解释。

### 窗口大小指定工具(Sizer)

安装后，按以下步骤设置。

#### 注册窗口大小

右键点击任务栏中的sizer图标，显示菜单。  
选择Configure sizer。
在`\Sample_Project\Design_Document\A1_Project_Management_System\020_Architecture_Design\020_Development_Standards\010_Design_Standards\UI_Standard(Screen).xlsx`的`5. 画面的基本设计指针`中设置记载的窗口大小。

### 回归测试用请求记录工具(JMeter)

安装后，按以下步骤设置。

#### 使用JMeter代理的Chrome快捷方式

在交易单元测试中，为了记录请求，将JMeter用作HTTP代理，但如果每次进行交易单元测试都设置HTTP代理会很麻烦，因此预先创建设置了代理的快捷方式。
另外，对于CSS和JavaScript，为了不使用缓存，设置以隐身模式启动。
1. 创建Chrome快捷方式
1. 右键点击快捷方式，按如下方式编辑链接目标。
   ```
   "[Chrome安装目录]\chrome.exe" --proxy-bypass-list= --proxy-server=localhost:8888 --incognito
   ```

#### 日语化批处理的初始设置

虽然启动后可以切换到日语显示，但由于无法保存设置，因此通过以下方式进行日语化。
将[JMeter批处理.bat](./ut/Transaction_Unit_Test_Tool/JMeter_startup_batch.bat)保存到任意位置并编辑。（JMeter本身的日志将输出到与该bat文件相同的位置。）
按以下示例设置`JMETER_HOME`为JMeter保存/解压的目录。
```
set JMETER_HOME=C:\tool\apache-jmeter-5.6.3
```

#### 代理设置

如果在代理环境下启动，请按如下方式编辑`jmeter.bat`以后的内容。
```
start %JMETER_HOME%\bin\jmeter.bat -H "[主机名]" -P "[端口]" -u "[用户名]" -a "[密码]" -N "127.0.0.1|localhost"
```
