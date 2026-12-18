# 自救器自查填报与整改管理系统（SelfRescuer-System）

面向生产单位与矿山单位的自救器自查填报、复核整改与异常检测的可视化管理平台（毕业设计项目）。

> 当前阶段：阶段 1 — 需求分析与项目规划（文档体系搭建中，各文档内容待随阶段推进逐步完善）

## 目录结构

```
SelfRescuer-System/
├── docs/                          # 项目文档
│   ├── 项目管理文档/
│   │   ├── PROJECT_OVERVIEW.md    # 项目总览
│   │   ├── DEVELOPMENT_PLAN.md    # 开发计划
│   │   ├── PROGRESS.md            # 开发进度
│   │   └── CHANGELOG.md           # 变更记录
│   ├── 需求与设计文档/
│   │   ├── REQUIREMENTS.md        # 需求分析
│   │   ├── BUSINESS_FLOW.md       # 业务流程
│   │   ├── ROLE_PERMISSION.md     # 角色权限
│   │   ├── FORM_FIELDS.md         # 自查字段字典
│   │   ├── DATABASE_DESIGN.md     # 数据库设计
│   │   ├── API_DESIGN.md          # 接口设计
│   │   └── UI_DESIGN.md           # 页面设计
│   └── 技术与测试文档/
│       ├── TECHNICAL_DESIGN.md    # 技术架构
│       ├── ANOMALY_DETECTION.md   # 异常检测方案
│       ├── TEST_PLAN.md           # 测试计划
│       ├── TEST_REPORT.md         # 测试报告
│       └── DEPLOYMENT.md          # 部署说明
├── backend/                       # 后端服务（Spring Boot）
├── frontend/                      # 前端应用（Vue 3）
├── anomaly-service/               # 异常检测服务（规则 / Isolation Forest）
├── database/                      # 数据库脚本（建表、初始化数据）
└── README.md
```

## 技术栈（规划）

| 层次 | 选型 |
| --- | --- |
| 后端 | Java、Spring Boot、Maven、MySQL |
| 前端 | Vue 3 |
| 异常检测 | Python（规则检测、模拟数据注入、Isolation Forest） |
| 数据库 | MySQL |

## 文档导航

- 项目管理：`docs/项目管理文档/PROJECT_OVERVIEW.md`、`docs/项目管理文档/DEVELOPMENT_PLAN.md`、`docs/项目管理文档/PROGRESS.md`、`docs/项目管理文档/CHANGELOG.md`
- 需求与设计：`docs/需求与设计文档/REQUIREMENTS.md`、`docs/需求与设计文档/BUSINESS_FLOW.md`、`docs/需求与设计文档/ROLE_PERMISSION.md`、`docs/需求与设计文档/FORM_FIELDS.md`、`docs/需求与设计文档/DATABASE_DESIGN.md`、`docs/需求与设计文档/API_DESIGN.md`、`docs/需求与设计文档/UI_DESIGN.md`
- 技术与测试：`docs/技术与测试文档/TECHNICAL_DESIGN.md`、`docs/技术与测试文档/ANOMALY_DETECTION.md`、`docs/技术与测试文档/TEST_PLAN.md`、`docs/技术与测试文档/TEST_REPORT.md`、`docs/技术与测试文档/DEPLOYMENT.md`

## 开发路线

详见 `docs/项目管理文档/DEVELOPMENT_PLAN.md`（共 8 个阶段：需求分析 → 总体设计 → 基础框架 → 核心业务 → 复核整改与附件 → 异常检测与统计 → 测试部署 → 论文答辩）。
