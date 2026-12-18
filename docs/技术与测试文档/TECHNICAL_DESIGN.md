# 技术架构

> 状态：草稿（阶段 2 完善）

## 1. 技术选型（规划）

| 层次 | 选型 | 说明 |
| --- | --- | --- |
| 后端 | Java + Spring Boot + Maven | 业务接口、权限、流程控制 |
| 前端 | Vue 3 | 管理端页面 |
| 数据库 | MySQL | 业务数据存储 |
| 异常检测 | Python | 规则检测、模拟数据注入、Isolation Forest |

## 2. 系统架构图

```mermaid
flowchart LR
    U[浏览器用户] --> F[frontend<br/>Vue 3]
    F -->|REST /api| B[backend<br/>Spring Boot]
    B --> DB[(MySQL<br/>database/)]
    B --> FS[附件存储]
    B -->|HTTP / 调用| A[anomaly-service<br/>Python]
    A --> DB
```

## 3. 模块划分

### 3.1 backend

（待补充：分层结构、模块划分、认证鉴权方案）

### 3.2 frontend

（待补充：目录结构、路由、状态管理）

### 3.3 anomaly-service

（待补充：服务形态、接口、与主系统的数据交换方式）

### 3.4 database

（待补充：脚本组织、初始化方式）

## 4. 关键技术方案

（待补充：登录认证、附件存储与权限、任务状态机、多轮整改留痕、Excel 导出）

## 5. 部署架构

（待补充，详见 `DEPLOYMENT.md`）
