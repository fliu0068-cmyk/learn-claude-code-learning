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

---

## 5. 按“教程意图 → 预期 → 实际 → 偏差 → 根因”重讲

### 5.1 教程为什么这么设计，为什么叫这些名字

s11 要解决的是：**慢命令（npm install、跑全量测试、build）会阻塞 Agent Loop**。  
所以教程引入两个东西：

- **`run_in_background`**：`bash` 工具新增的布尔参数。名字的意思是“这次 bash 不要在当前工具调用里等，丢到后台线程去跑”。
- **`<task_notification>`**：后台任务完成后的通知格式。名字的意思是“这是一个独立事件通知”，它**不复用原来的 `tool_use_id`**，因为原来的 tool_use 已经用一个“占位结果”回过了；一个 tool_use 只能有一个 tool_result。

设计意图是：

```text
Turn 1: LLM 调 bash(run_in_background=true)
        → 立即返回占位结果 + bg_id
        → LLM 继续做别的事
Turn 2: 做另一件同步的事（读文件）
Turn 3: 开始新一轮前，collect 后台结果
        → 以 <task_notification> 注入 messages
```

**关键点：后台任务不会主动“叫醒” Agent；它只在下一次 Agent Loop 开始时被收集。**

### 5.2 教程预期我们得到什么

| Prompt | 教程预期 |
|---|---|
| 1 | `pip list` 被送到后台，返回 `bg_id`；同时 `glob` 找到 .py；后续轮次收到 `task_notification`，任务 completed |
| 2 | `npm install` 在后台跑；当前轮立刻 `read_file package.json`，不被 install 阻塞；后续收到完成通知 |
| 3 | `sleep` 在后台跑；同时列 `.md`；后续轮次收到 `task_notification` |

### 5.3 我们实际得到什么

| Prompt | 实际 |
|---|---|
| 1 | `bg_0001` 启动；`glob` 找到 60 个 .py；下一轮 `[background] collected bg_0001: completed`。**基本符合预期**，但模型只说了“completed”，没有把 pip list 内容完整展开 |
| 2 | `npm install` 在**仓库根**执行，立刻失败：`ENOENT ... package.json`；`read_file package.json` 也失败；模型发现真正的 `package.json` 在 `web/`。**没有出现“install 在后台跑、同时读配置”的场景** |
| 3 | `bg_0003` 启动；下一轮模型报告 sleep 完成；终端只打印 `[background] started/collected`，**没有打印 `<task_notification>` 原文**；`.md` 列表被 `web/node_modules` 污染（325 个匹配，178 个是依赖 README） |

### 5.4 为什么没按教程预期得到

**Prompt 2 的根因：CWD / 仓库布局不匹配教程假设。**

- 教程的示例假设“当前目录是一个 npm 项目”，所以 `npm install` 会跑；
- 这个仓库根目录是 **Python 项目**（`requirements.txt`、`.venv`），Node 项目在 `web/`；
- 根目录只有 `package-lock.json`（很可能是历史遗留），没有 `package.json`；
- 所以 `npm install` 立即报 `ENOENT`，根本不存在“后台等待”这个慢任务。

**Prompt 3 的根因：通知是“消息注入”，不是“终端打印”。**

- `collect()` 生成 `<task_notification>`，由 `inject_background_results()` 塞进 messages；
- 终端只打印 `[background] collected bg_0001: completed`；
- 所以按“终端观察”永远看不到 XML 原文；只能从模型下一轮回答推断它收到了。
- 另外我们第一次跑时在 `q` 之后立刻退出，`bg_0003` 还没被下一轮收集；补跑“等待收集”才看到模型报告完成。

**Prompt 1 基本符合，但有两个小偏差：**

- `pip list` 太快/后台完成，模型没有展示完整 list，只报告 completed；
- `glob('**/*.py')` 的 60 个结果里没有明显 `.venv` 噪声（s11 的 glob 可能过滤了隐藏目录），但 `.md` 那次就没过滤 `node_modules`。

### 5.5 一句话总结

> **教程预期**是“后台慢任务 + 立即做别的事 + 下一轮收通知”；  
> **实际**是 Prompt 1 基本成立、Prompt 2 因仓库根没有 `package.json` 直接失败、Prompt 3 通知被注入 messages 而不是打印终端；  
> **根因**不是 s11 机制坏了，而是**教程示例假设的 CWD/仓库布局与实际不一致**，以及**通知的可观测方式与教程观察点的假设不一致**。

---

## 6. 每个 prompt 到底在测试什么

教程这三个 prompt 不是随便举例，而是**三层递进测试**：

### Prompt 1：后台 API 的“冒烟测试”

```text
Run pip list in the background and find all Python files in this directory
```

**测试目标：**

1. `run_in_background=True` 是否真的把命令送进后台（而不是仍然同步阻塞）；
2. 是否立即返回 `bg_id` 和占位 tool_result；
3. 同一轮里，同步的 `glob` 是否还能继续执行；
4. 下一轮是否能把 `bg_0001` 的结果收集回来。

**通过标准：** 看到 `[background] started bg_0001` + `glob` 结果 + 后续 `[background] collected bg_0001: completed`。

**为什么用 `pip list`：** 它比 `sleep` 真实（确实要启动 Python、读环境），又比 `npm install` 快，适合做“最小可用”的冒烟测试。

### Prompt 2：慢任务与同步任务的“重叠测试”

```text
Run npm install (use run_in_background) and while waiting, read package.json
```

**测试目标：**

1. 一个真正慢的任务（`npm install`）放后台后，主循环是否**不被阻塞**；
2. 同一轮/下一轮能不能继续做同步任务（`read_file package.json`）；
3. 两个任务的结果是否都能拿到：读文件立即返回，install 完成后再通知；
4. 验证“慢操作不挡路”这个核心卖点。

**通过标准：** install 还在跑时，`read_file` 已经返回内容；后续收到 install 的完成通知。

**为什么用 `npm install`：** 它是教程里“慢操作”的典型代表；而且 `read_file` 是快的，能形成明显对比。

> 我们这次失败在“仓库根没有 package.json”，所以**还没测到重叠，就先在环境假设上失败了**。

### Prompt 3：后台生命周期与通知收集的“时序测试”

```text
Run a short sleep in the background, then list all Markdown files
```

**测试目标：**

1. 短后台任务能否正常启动、完成；
2. 完成结果是否在**下一轮**以 `<task_notification>` 形式被收集；
3. 任务不会主动叫醒 Agent，而是等下一次 Loop 开始才注入；
4. 列 Markdown 时，是否会被依赖目录噪声干扰（`web/node_modules`）。

**通过标准：** `bg_0003` 启动；下一轮模型能报告 sleep 完成；理想情况下能看到 `<task_notification>` 的内容（实际只在 messages 里，终端不打印）。

**为什么用 `sleep`：** 时间可控（5 秒），能稳定制造“后台还没完成 → 下一轮收集”的时序，不像 npm install 那样长短不可控。

## 7. 教程为什么这样设计

| Prompt | 测试层级 | 设计意图 |
|---|---|---|
| 1 | **API 冒烟** | 先证明 `run_in_background` 这条路能通 |
| 2 | **非阻塞重叠** | 再证明慢任务不会挡住主循环 |
| 3 | **通知时序** | 最后证明完成结果会在后续轮次被收集 |

这就是典型的“先最小可用，再核心价值，再边界时序”的测试设计。  
我们这次的偏差也正好说明：**如果环境假设不成立（Prompt 2 没有 package.json），测试会先死在环境上，而不是死在机制上。**
