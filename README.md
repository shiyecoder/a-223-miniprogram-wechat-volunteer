# 基于SpringBoot+微信小程序的帮一帮志愿者系统的设计与实现

**项目编号** `A-223`  
**技术栈** SpringBoot

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-223，基于SpringBoot+微信小程序的帮一帮志愿者系统的设计与实现」。具体材料以回复为准。

## 项目简介

本系统旨在构建一个连接社会公众与多元化公益服务需求的综合性数字化平台，通过微信小程序和后台管理系统，实现志愿服务的全流程数字化管理。

为管理员提供角色、用户、收货地址、任务、订单、Announcement等后台管理能力，保证基础数据可维护、业务记录可追溯。

**功能范围覆盖**　志愿任务发布、任务浏览与接单、服务确认与时长记录、积分累计、积分商城兑换、双向信用评价。

#### 核心功能

基于微信小程序的帮一帮志愿者系统的设计与实现。

志愿者注册（需填写额外信息）。

支持三级菜单（目录、菜单、按钮）。

**个人信息管理**

查看/编辑个人基本信息（昵称、头像、手机号、性别等）。头像通过图片上传组件上传。

提交志愿者认证申请（真实姓名、身份证号、技能标签等）。

填写任务标题、描述、分类、地址、图片（上传组件）、截止时间、奖励积分。

**订单管理（小程序）**

- 用户查看自己发布的任务订单。
- 志愿者查看自己接受的任务订单。
- **订单状态流转**　待接单→已接单→服务中→已完成→已评价。

**评价功能（小程序）**

用户对已完成订单的志愿者进行评价。评分（1-5星）+ 文字评价 + 图片上传。

积分明细查询（获取/消耗记录）。

兑换状态管理（待发货/已发货/已完成）。

**首页数据统计（后台Dashboard）**

- 用户增长趋势图（折线图）- 近30天用户注册数量趋势。
- 任务分类统计（饼图）- 各类型任务数量占比。
- 订单状态分布（柱状图）- 各状态订单数量。
- 志愿者服务时长排行（水平柱状图）- Top10志愿者服务时长。
- 积分发放趋势（折线图）- 近30天积分发放趋势。
- 月度任务完成率（折线图）- 近12个月任务完成率。
- 评价评分分布（饼图）- 1-5星评价数量分布。
- **同时展示关键指标卡片**　总用户数、总志愿者数、总任务数、总完成订单数。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

展示该模块的核心业务信息，字段与后端返回结构一致。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

**安全设计**

- **认证机制**　登录成功后签发 Token，后续请求在请求头携带。服务端拦截器统一校验。
- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。
- **连接池**　数据库连接由框架连接池统一管理（HikariCP），避免每次请求新建连接。

#### 系统设计

- **小程序端**　微信小程序原生语法。

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:07](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-223/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-223/01.jpg)
[![演示视频 00:15](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-223/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-223/02.jpg)

[![演示视频 00:46](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-223/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-223/03.jpg)
[![演示视频 00:54](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-223/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-223/04.jpg)

[![演示视频 01:09](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-223/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-223/05.jpg)
[![演示视频 01:25](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-223/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-223/06.jpg)

[![演示视频 01:56](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-223/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-223/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-223/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-223/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-223/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-223/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-223/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-223/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-223」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
