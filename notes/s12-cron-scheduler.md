# s12 Cron Scheduler：定时任务、持久化、重启恢复

> 日期：2026-12-07｜模型：DeepSeek `deepseek-chat`
> 日志：`notes/evidence/s12-2026-12-07.txt`、`s12-restart-a/b-2026-12-07.txt`

## 1. 教程为什么这么设计，为什么叫这些名字

s11 解决了“慢任务不阻塞”，s12 解决“**到点自动跑**”。

- **`schedule_cron`**：把自然语言“every 2 minutes”转成 cron 表达式 `*/2 * * * *`；
- **`.scheduled_tasks.json`**：持久化任务，重启后还能加载；
- **`[Scheduled] <prompt>`**：到点后注入 messages 的 user 消息，让 Agent 开始一轮；
- **scheduler 线程 / cron_queue**：后台轮询，到点把任务放进队列，Agent Loop 下一轮消费。

名字的含义：

- `cron` = 定时表达式；
- `durable` = 落盘，重启还在；
- `delivered` = 任务已经被注入到某一轮 Agent。

## 2. 三个 prompt：分别测什么

| Prompt | 测试目标 | 通过标准 |
|---|---|---|
| 1 | 自然语言→cron、durable 落盘、到点触发、递归执行 | `.scheduled_tasks.json` 有 job；到点出现 `[cron] due/delivered`；Agent 执行 `date` |
| 2 | `list_crons` 能读出持久化 job | 列表显示 ID、cron、prompt、durable |
| 3 | `cancel_cron` 能删 job 并更新持久化文件 | 列表为空，`.scheduled_tasks.json` 变 `[]` |

## 3. 实际结果

### Prompt 1：调度 + 到点触发

```text
[cron] scheduled cron_650d4cc4: */2 * * * * -> run date
[cron] due cron_650d4cc4: run date
[cron] delivered cron_650d4cc4: run date
[HOOK] bash(['date'])
Mon Dec  7 18:48:03 CST 2026
```

- cron 表达式：`*/2 * * * *`（每 2 分钟）；
- 18:48 触发一次，18:50 又触发一次；
- 每次触发都开了一轮 Agent，执行 `date`；
- `.scheduled_tasks.json` 里 `durable: true`。

### Prompt 2：list

```text
| cron_650d4cc4 | */2 * * * * | run date | recurring, durable |
```

### Prompt 3：cancel

```text
[cron] cancelled cron_650d4cc4
```

`.scheduled_tasks.json` 变成 `[]`。

## 4. 重启持久化测试

- 会话 A：只 schedule，然后 `q` 退出；
  - `.scheduled_tasks.json` 留下 `cron_f413ab5c`，`pending_delivery: true`；
- 会话 B：新进程启动；
  - `[cron] loaded 1 durable job(s)`；
  - 立刻 `[cron] delivered cron_f413ab5c`（因为退出时已到期未投递）；
  - `list_crons` 显示 1 个 job；
  - `cancel_cron` 后文件变 `[]`。

**结论：durable 持久化 + 重启恢复是成立的。**

## 5. 和教程预期不一致的点

教程说“观察到期后出现的 `[Scheduled] run date` 消息”。

实际终端里看到的是：

```text
[cron] due ...
[cron] delivered ...
[HOOK] bash(['date'])
```

**没有直接打印 `[Scheduled] run date` 原文。**

原因：

- 代码在 `s12_cron_scheduler/code.py:653` 把 `[Scheduled] {job.prompt}` 作为 **user message 注入 messages**；
- 终端只打印 `[cron] delivered`；
- 模型能看到 `[Scheduled] run date`，但用户从 stdout 看不到。

这和 s11 的 `<task_notification>` 一样：**通知是 messages 注入，不是终端输出。**

## 6. 另一个关键点：进程必须活着

- `.scheduled_tasks.json` 只是“账本”，不会自己执行；
- 必须有 Agent 进程在跑，scheduler 线程才会轮询、入队、投递；
- 所以教程说“测试一分钟级任务时，Agent 进程需要保持运行”。

## 7. 一句话

> s12 = 把“到点执行”做成 cron + durable 文件 + scheduler 线程；到点后以 `[Scheduled]` 消息注入下一轮，而不是直接打印终端；任务能跨重启恢复，但必须有进程活着才会真正跑。
