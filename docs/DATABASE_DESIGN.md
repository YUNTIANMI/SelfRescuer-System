# 数据库设计

> 状态：草稿（阶段 2 完善）

## 1. 设计约定

- 数据库：MySQL
- 字符集：utf8mb4
- 主键：自增 bigint / 雪花 ID（待定）
- 审计字段：`created_at`、`updated_at`、`created_by`、`updated_by`

## 2. E-R 图

（待补充）

## 3. 表清单（初稿）

| 表名 | 说明 | 状态 |
| --- | --- | --- |
| `sys_user` | 用户 | 待设计 |
| `sys_role` | 角色 | 待设计 |
| `sys_user_role` | 用户角色关联 | 待设计 |
| `sys_unit` | 单位（生产单位/矿山单位） | 待设计 |
| `inspection_template` | 自查模板 | 待设计 |
| `inspection_template_version` | 模板版本 | 待设计 |
| `inspection_template_field` | 模板字段 | 待设计 |
| `inspection_task` | 自查任务 | 待设计 |
| `inspection_task_target` | 任务下发对象 | 待设计 |
| `inspection_report` | 填报记录 | 待设计 |
| `inspection_report_item` | 填报明细 | 待设计 |
| `inspection_issue` | 问题项 | 待设计 |
| `inspection_rectification` | 整改记录（多轮留痕） | 待设计 |
| `sys_attachment` | 附件 | 待设计 |
| `sys_operation_log` | 操作日志 | 待设计 |
| `anomaly_record` | 异常检测结果 | 待设计 |

## 4. 表结构明细

（待补充：每张表的字段、类型、约束、索引）

## 5. 初始化脚本

存放于 `database/` 目录（待补充：`schema.sql`、`data.sql`）
