# 基于SpringBoot+Vue的多角色协同图像标注平台设计与实现

**项目编号** `A-103`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-103，基于SpringBoot+Vue的多角色协同图像标注平台设计与实现」。具体材料以回复为准。

## 项目简介

因此，构建一个支持多角色协同工作、具备完整标注工作流和质量管控机制的图像标注平台，具有重要的研究和应用价值。

为管理员提供任务、用户、仪表盘、图片、分类、公共等后台管理能力，保证基础数据可维护、业务记录可追溯。

后端由 AnnotationController、AnnotationTaskController 承载，对应前端页面 1 个。

#### 适用角色

- **管理员**　系统最高权限，负责全局监管、用户管理、数据维护、统计分析。
- **普通用户**　注册登录后使用系统的核心业务功能。

#### 核心功能

上传用户的首页展示与上传相关的统计数据，采用与管理员首页相同的布局框架，但图表数量更精简。

数据统计模块通过 DashboardController 提供多个统计接口，为前端仪表盘提供数据支撑。

级联删除机制确保在删除图片、任务或标注时，关联数据被正确清理，避免产生孤立数据和状态不一致。

删除图片时，需要先清理该图片的所有标注数据（包括标签和区域），再删除关联任务，最后删除图片记录。

删除任务时，需要清理该任务的标注数据，删除任务记录，然后检查图片是否还有其他关联任务，若无则将图片标注状态重置为未标注。

删除标注时，需要清理标签和区域数据，并将关联的任务状态回退为进行中，图片标注状态回退为标注中。

后端分页基于 MyBatis PageHelper 插件实现，采用"先启动分页、再执行查询、后封装结果"的标准模式。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

- **单设备登录**　通过 ConcurrentHashMap 记录每个用户的活跃 Token，新登录覆盖旧 Token，旧设备立即失效。

- **OSS 云端存储**　图片文件存储于阿里云 OSS，使用 PublicRead ACL，客户端直接通过 URL 访问，减轻应用服务器带宽压力。

#### 业务流程与规则

**标注任务流程**

- **创建任务**　管理员选择待标注图片，创建标注任务，设置任务优先级（低/中/高）和截止日期。
- **智能分配**　系统根据标注人员的历史质量评分进行智能推荐，高评分标注人员优先展示。

- **质量评分**　对标注质量打分（0-100分），分数将影响该标注用户后续的任务分配优先级。

- **标注系统中存在三层状态联动**　任务状态（annotation_task.status）、标注状态（annotation.status）和图片标注状态（image.annotation_status）。

任务审核功能实现了管理员对已完成任务的审批操作，包括审核通过、审核驳回和重置待分配三种状态变更。每种状态变更都会级联更新标注记录状态和图片标注状态，确保数据一致性。

getters：提供登录状态判断和四种角色的快速判断方法，供组件和路由守卫使用。

## 界面截图

[![演示视频 00:11](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-103/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-103/01.jpg)
[![演示视频 00:13](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-103/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-103/02.jpg)

[![演示视频 00:16](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-103/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-103/03.jpg)
[![演示视频 00:18](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-103/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-103/04.jpg)

[![演示视频 00:53](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-103/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-103/05.jpg)
[![演示视频 01:27](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-103/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-103/06.jpg)

[![演示视频 01:43](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-103/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-103/07.jpg)
[![演示视频 02:00](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-103/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-103/08.jpg)

[![系统登录页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-103/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-103/09.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-103」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
