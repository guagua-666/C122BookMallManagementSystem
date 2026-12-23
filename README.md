<p><h1 align="center">122.图书商城管理系统</h1></p>

###  获取完整源码和sql数据库文件（完全免费）: 微信: littlepinia88 qq：1104515926
###  所有项目以及源代码本人均调试运行无问题 可支持远程安装部署调试、定制修改、代码讲解

## 项目介绍

基于ssh的图书商城管理系统：前端 jsp、js，后端 struts、spring、hibernate，角色分为管理员、用户；集成图书浏览，购物车，在线购买等功能于一体的系统。

### 访问与账号

- 用户端地址：http://localhost:8080/index/index.action
- 管理后台地址：http://localhost:8080/admin/login.jsp
- 用户：user 123456
- 管理员：admin 123456

### 技术实现

- 前端：JSP / jQuery
- 后端：Struts2 + Spring
- 数据访问：Hibernate
- 项目类型：Struts2 Web 应用

### 核心代码模块

- 核心类：AdminAction、BaseAction、IndexAction、UserAction、AdminDao、BaseDao、BookDao、CategoryDao、IndentDao、UserDao、AdminService、BookService
- 页面文件：center.jsp、down.jsp、login.jsp、main.jsp、admin-add.jsp、admin-list.jsp、admin-reset.jsp、book-add.jsp、book-list.jsp、book-update.jsp

### 主要功能

#### 用户

- 基本功能：登录、注册、退出
- 网站首页：图书全局搜索，精品推荐，书店简介，最新出版，优惠促销，图书分类导航
- 图书购买：图书列表展示，图书详情，购物车，填写收货地址，在线购买
- 我的订单：订单列表查询

#### 管理员

- 订单管理：前台用户购买图书下单记录，后台管理员查看订单列表，对订单信息进行标记处理和删除
- 顾客管理：顾客列表查询，顾客由用户在前台自行注册，对已注册用户信息修改，删除，重置密码，也可以在后台由管理员创建
- 图书管理：图书信息的增删改查，推荐列表，最新列表，促销列表，封面上传，设为推荐，设为最新，设为促销
- 类目管理：类目信息的增删改查
- 系统用户管理：系统用户信息的添加，此处添加的用户只能在管理后台登录使用

## 环境

- <b>IntelliJ IDEA 20021.3</b>

- <b>Mysql 5.7.26</b>

- <b>Tomcat 7.0.73</b>

- <b>JDK 1.8</b>

## 运行截图
![](screenshot/1.png)

![](screenshot/2.png)

![](screenshot/3.png)

![](screenshot/4.png)

![](screenshot/5.png)

![](screenshot/6.png)

![](screenshot/7.png)

![](screenshot/8.png)

![](screenshot/9.png)