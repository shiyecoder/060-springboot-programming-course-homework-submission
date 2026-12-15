# 编程课程作业提交与互评系统

**项目编号** `060`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 060，编程课程作业提交与互评系统」。具体材料以回复为准。

## 项目简介

代码作业分散在邮箱和群文件，收齐要催三天，附件重名还容易覆盖。

互评随机分配后无人核查质量，打分随手给满分，评语只有一句话。

抄袭判断依赖经验，缺少相似度和证据记录，处理时学生不认可。

#### 适用角色

- **学生**　查看作业、提交代码、查看运行结果与评语、参与互评、发起申诉。
- **任课教师**　发布作业、登记运行结果、分配互评、审核成绩、处理申诉。
- 角色权限按“菜单权限 + 按钮权限 + 数据范围”三层控制：普通用户在门户只看到与本人相关的数据。
- 业务人员按本人或本部门范围查看，管理员按授权组织范围查看。前端隐藏按钮不等于授权，所有写接口必须后端复核。

#### 核心功能

作业发布后题目描述不可修改，如需更正只能撤回重发，已提交记录保留在新作业下重新关联。

**互评分配**

按作业配置的互评份数随机分配，同一学生不能评自己的提交，同一份提交尽量分给不同评阅人。确认后生成互评任务并通知评阅人，已开始评分后不允许重新分配，只能追加补评任务。

互评截止前2小时未完成的评阅人收到提醒，超时未评计互评完成率并影响可信度分。

**评分与申诉**

成绩发布前教师可整体调整，调整需填写不少于10字说明。发布后学生只能通过申诉修改。申诉类型包括互评分偏低、查重误判、成绩计算错误，学生需在发布后7天内提交并附证据。申诉由非原评分教师处理，处理结果分驳回、改分、重新互评三种，改分必须写明新分数与依据。

**初始化数据要求**

业务字典（状态、类型、级别）写入 sys_dict_type 与 sys_dict_data，页面下拉统一从字典接口取。测试数据的时间分散在最近 6 个月，状态覆盖第 4 节的全部状态，金额和数量符合业务边界。

**统计看板**

- **看板规则**　默认展示最近 30 天，可切换本月、本季度、本年和自定义日期。筛选条件刷新后保持。
- 图表点击后跳转到带对应筛选条件的列表，统计总数必须与明细总数一致。首页按 1440×900 一屏设计，不出现横向滚动。

工程工具风格，深墨绿主色配等宽字体展示代码，界面以左右分栏为主，代码区使用浅色主题并保留行号。

状态不能只靠颜色表达，必须同时显示中文标签或图标。图表颜色从主色、辅助色、强调色和中性灰派生，同一含义跨页面保持一致。

#### 业务流程与规则

**业务流程与状态机**

- **主流程**　草稿→已发布→提交中→互评中→评分中→已归档。已发布→已撤回。
- 状态流转统一由后端 transition 服务校验：先判断当前状态是否允许目标状态，再校验操作人、数据范围和必填原因。
- 最后在同一事务内更新业务表、写状态流水和站内消息。禁止前端直接提交 status 字段绕过流转。

#### 系统设计

**技术选型与运行环境**

- **数据库**　MySQL 8.0，库名 new_060，字符集 utf8mb4，排序规则 utf8mb4_general_ci。
- **文件存储**　本地磁盘 uploads/ 目录，按业务类型分目录，数据库只存相对路径。
- **构建**　Maven 3.9 构建后端，npm 构建前端。JDK 必须为 17。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/060/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/060/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/060/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/060/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/060/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/060/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/060/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/060/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/060/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/060/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/060/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/060/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/060/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/060/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/060/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/060/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/060/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/060/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/060/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/060/10.jpg)

### 演示视频

原项目包含演示视频。联系时发送「领取项目 060」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
