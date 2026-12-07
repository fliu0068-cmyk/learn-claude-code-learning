# s10 Task System：任务图、依赖、认领与解锁

> 日期：2026-12-07｜模型：DeepSeek `deepseek-chat`｜原始日志：`notes/evidence/s10-2026-12-07.txt`

## 1. 四个 prompt：预期 vs 实际

| # | Prompt | 预期 | 实际 | 原因 |
|---|---|---|---|---|
| 1 | 创建 4 个有依赖的任务 | `.tasks/` 生成 4 个 JSON，含 `blockedBy` | ✅ 4 个 JSON：schema/API/tests/docs；依赖关系正确 | 模型先 `create_task` 4 次，再用 `update_task` 加依赖 |
| 2 | 列出任务和状态 | 4 个 pending，只有 schema 是 unblocked | ✅ 全部 pending；只有 schema 可开始 | `list_tasks` 读 JSON 计算依赖 |
| 3 | 认领第一个 unblocked 并完成 | claim schema → complete → API/docs 解锁 | ✅ `claim task_e3c5902d` → complete → `[unblocked] Create API endpoints, Write docs` | `complete_task` 检查依赖并返回新解锁任务 |
| 4 | 再列一次，哪些解锁了 | API/docs 变 unblocked；tests 仍被 API 阻塞 | ✅ 模型回答 API/docs 已解锁，tests 仍 blocked | JSON 状态已经更新 |

## 2. `.tasks/` 实际内容

```json
{
  "id": "task_e3c5902d",
  "subject": "Setup database schema",
  "status": "completed",
  "owner": "agent",
  "blockedBy": []
}
```

其余三个：

- `Create API endpoints`：pending，blockedBy schema；
- `Write docs`：pending，blockedBy schema；
- `Write tests`：pending，blockedBy API。

**任务图正确，claim/complete/解锁行为正确。**

## 3. 意外发现：模型把“建任务”做成了“真实现”

Prompt 1 只是“创建任务：setup database schema”。  
模型除了写 `.tasks/`，还**真的创建了**：

- `task_tracker/schema.sql`（50 行，SQLite schema）
- `task_tracker/schema.py`（55 行）
- `task_tracker/__init__.py`

还跑了 SQLite 验证，才去 `complete_task`。

说明：

- 任务系统只负责“记账”，**不限制模型真的去做任务**；
- 模型看到 “setup database schema”，就顺手把 schema 写出来了；
- 这属于任务内容被“过度执行”，不是任务系统 bug，但会让工作区多出文件。

这些实验产物已删除；`.tasks/` 保留（gitignored），方便你打开看。

## 4. 其他观察

- 模型在 claim/complete 后，回答里混入了它自己写的 schema 验证细节（“FK enforcement/CHECK/ON DELETE CASCADE”），这是任务之外的额外行为；
- `rm -f /tmp/tt.db` 触发了权限 hook（因为含 `rm `），说明清理命令也会被 Gate 2 拦；
- `claim_task` 会检查依赖：有未完成依赖时不能 claim；`complete_task` 会算出新解锁的任务并打印。

## 5. 一句话

> s10 的任务图本身工作正常；但“任务描述”会被模型当成“要做的事”，它可能顺手把任务真的实现掉——任务系统管的是状态，不管副作用。
