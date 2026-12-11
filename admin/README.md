# admin/ — 日常运维

本分类收录日常管理知识：参数基线与核对、用户与权限、版本升级、巡检清单。

已有内容：
- `g100-standard-params.md` — G100 标准化参数基线（3.0.8 PSU4 / 3.0.9 PSU1，
  54 项高危、参数地雷清单；xlsx 原件在 workspace，不入 Git；用户通知后重生成）
- `howto-add-column-safely.md` — how-to 系列首件：生产环境安全给表加字段
  （锁检查→默认值三查→lock_timeout→验证/回退）

**how-to 系列**（2026-12-02 用户令立项）：生产安全运维操作的操作配方层，
命名 `howto-<topic>.md`、放对应分类目录；机制原理引 internals，本层只讲
可执行步骤。后续候选：安全 drop column、加 NOT NULL、扩列长、建索引
在线化、分区运维。

计划主题（落地后删除本清单）：
- `users-privileges.md` 用户/角色/权限模型
- `upgrade.md` 版本升级路径与兼容检查
- `guc-management.md` 参数分级、生效方式与变更管理
- `health-check.md` 巡检清单
