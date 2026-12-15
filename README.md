# 基于SpringBoot+Vue的二手市场交易系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向高校校园闲置物品流转场景的二手市场交易系统，针对校园闲置交易信息分散、检索低效、缺乏面交下单留痕及纠纷无处仲裁等痛点，将商品发布、分类浏览、求购对接、面交下单、退款仲裁与交易评价整合于统一平台，构建“闲置发布—供需撮合—面交履约—评价沉淀—维权仲裁”的完整交易闭环。

系统采用 Spring Boot + Vue 3 + TypeScript 前后端分离架构，结合 Pinia 与路由守卫实现普通用户与管理员双端隔离；内置线下面交订单状态流转、退款维权审核仲裁及商品收藏留言等业务规则，并配备后台统计看板辅助监管，适合作为毕业设计、课程设计与校园电商实践参考。

## 主要功能模块

- **用户认证与角色隔离**：支持普通用户与管理员登录注册，基于 Pinia 持久化登录态及 Vue Router 守卫实现买家卖家前端与管理后台权限隔离
- **闲置商品发布与管理**：卖家可上传多图、填写成色价格与分类标签发布闲置好物，支持随时编辑、下架或管理个人在售商品列表
- **分类检索与详情交互**：前台提供商品分类导航、关键词搜索与详情页展示，支持买家收藏心仪商品并在商品详情下留言咨询沟通
- **求购广场需求对接**：支持用户发布闲置求购信息说明预算与需求细节，其他用户可浏览求购列表实现供需双向高效匹配
- **线下面交下单与跟踪**：买家可在详情页约定校内面交地点提交下单，买卖双方在我的订单中协同跟进接单、交割与确认完成状态
- **退款维权与平台仲裁**：支持买家在交易异常时提交退款申请并附带说明，卖家审核或由管理员介入退款仲裁，保障交易双方权益
- **交易评价与消息通知**：订单完成后买家可提交评分与交易评价沉淀信誉反馈，用户中心同步接收订单变更与维权处理系统通知
- **平台商品与分类监管**：管理员可对全站商品分类进行增删改查，巡检违规商品并执行强制下架，同时统筹查阅平台历史交易订单
- **用户信誉与运营看板**：支持管理员维护平台用户账号与状态，并在管理仪表盘直观查看全站商品规模、交易订单及退款统计态势

## 技术架构

- **后端**：Spring Boot 2.6.13 + MyBatis-Plus + Lombok
- **前端**：Vue 3.4 + TypeScript + Vue Router + Pinia + Element Plus + Vite 5
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/secondhandmarket/%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/secondhandmarket/%E7%94%A8%E6%88%B7%E9%A6%96%E9%A1%B5.png" alt="用户首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/secondhandmarket/%E5%95%86%E5%93%81%E5%88%97%E8%A1%A8.png" alt="商品列表" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/secondhandmarket/%E5%95%86%E5%93%81%E8%AF%A6%E6%83%85.png" alt="商品详情" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/secondhandmarket/%E5%8F%91%E5%B8%83%E5%95%86%E5%93%81.png" alt="发布商品" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/secondhandmarket/%E6%88%91%E7%9A%84%E8%AE%A2%E5%8D%95.png" alt="我的订单" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/secondhandmarket/%E5%95%86%E5%93%81%E7%AE%A1%E7%90%86.png" alt="商品管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/secondhandmarket/%E7%AE%A1%E7%90%86%E5%91%98%E4%BB%AA%E8%A1%A8%E7%9B%98.png" alt="管理员仪表盘" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/secondhandmarket/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/secondhandmarket/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/secondhandmarket/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
