# 界面原型制作指南

界面原型用于以下用途。

- 与客户确认界面形象
- 系统功能设计书的界面形象
- PG工程JSP制作的输入

## 文件夹结构

以project、login等功能名创建目录，并在其中放置HTML文件。
关于目录命名，请参照JSP放置位置的命名规则。

## HTML模板

请使用现有的HTML作为模板。

## 编码规则

### 关于布局

部件布局使用Semantic UI标准的16columns网格系统。

参考： https://semantic-ui.com/collections/grid.html

### 使用的CSS类

请使用Semantic UI规定的CSS类或现有HTML中定义的CSS。

- [Semantic UI Elements](https://semantic-ui.com/elements/button.html)
- [Semantic UI Collections](https://semantic-ui.com/collections/form.html)

上述链接是因为网站没有合适的索引页面，所以链接到特定部件的页面。 
页面显示后左侧会显示菜单，请从该菜单中寻找部件。

如果无法用上述CSS实现，请咨询架构师。 
如果协商结果需要画面固有的CSS类，请在HTML的head元素内定义CSS类。

### 格式

使用VSCode的格式化程序。  
提交前请使用格式化程序。

参考：https://qiita.com/rubytomato@github/items/d4716c41a2d15c64f791

## 其他规则

- 请仅使用HTML标签。不要使用JSP标签。
- 请使用可以转换为JSP标签的部件。  
  例如，请不要使用a标签或form系标签以外的按钮部件。
- 请不要添加不必要的CSS类。  
  因为会根据HTML创建JSP，这会导致JSP中进行不必要的样式指定。
