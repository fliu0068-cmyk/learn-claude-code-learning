# s11 Background Tasks：后台命令与通知收集

> 日期：2026-12-07｜模型：DeepSeek `deepseek-chat`
> 日志：`notes/evidence/s11-2026-12-07.txt`、`notes/evidence/s11-collect-2026-12-07.txt`

## 1. 三个 prompt：预期 vs 实际

| # | Prompt | 预期 | 实际 | 原因 |
|---|---|---|---|---|
| 1 | 后台跑 `pip list`，同时找所有 .py | `run_in_background` 启动，返回 bg_id；后续收集 | ✅ `bg_0001` 启动；glob 找到 60 个 .py；下一轮 `[background] collected bg_0001: completed` | `bash` 工具有 `run_in_background` 参数，命令交给后台线程 |
| 2 | 后台跑 `npm install`，同时读 package.json | npm install 在后台跑；读 package.json | ❌ npm install 失败：`ENOENT ... package.json`；read_file 也失败；模型发现 `web/package.json` 才是真的 | 命令在**仓库根**执行，根目录是 Python 项目；`web/` 才是 Node 子项目 |
| 3 | 后台 `sleep`，然后列所有 .md | sleep 后台跑；后续 `<task_notification>` 收集 | ✅ `bg_0003` 启动；下一轮模型报告 sleep 完成；但终端只打印 `[background] started/collected`，**没有打印 `<task_notification>` 原文** | 通知是注入 messages 的 `<task_notification>` 字符串，不是 stdout |

## 2. 关键细节

### 2.1 `run_in_background` 在哪

```python
TOOLS = [{
  "name": "bash",
  "input_schema": {
    "properties": {
      "command": {"type": "string"},
      "run_in_background": {"type": "boolean"}
    }
  }
}]
```

`should_run_background()` 检查 `tool_input["run_in_background"] is True`，是才送后台。

### 2.2 后台完成怎么回到模型

`BackgroundManager.collect()` 生成：

```xml
<task_notification>
  <task_id>bg_0001</task_id>
  <status>completed</status>
  <command>pip list</command>
  <summary>...</summary>
</task_notification>
```

然后 `inject_background_results(messages)` 把它作为 user 消息注入。  
所以模型“看得到”，但**终端不打印原文**，只打印 `[background] collected`。

## 3. 值得注意

1. **`npm install` 的坑**：根目录没有 `package.json`，真正的 Node 项目在 `web/`；应该 `cd web && npm install`。
2. **后台任务不是“自动后台”**：必须显式 `run_in_background=True`；普通 `bash` 仍阻塞。
3. **通知注入不等于模型会主动汇报**：这次模型在下一轮报告了 sleep 完成；如果用户不问，它可能不会主动提。
4. **`.md` 噪声**：`glob('**/*.md')` 命中 `web/node_modules` 325 个文件，必须排除依赖目录。
5. **`bash(['wait'])` 是前台等待**：模型有时会用 `wait` 等后台，但正确机制是下一轮自动注入通知。

## 4. 一句话

> s11 = 给 `bash` 加一个 `run_in_background` 开关；命令丢到后台线程，完成结果以 `<task_notification>` 注入下一轮 messages，而不是打印在终端。
