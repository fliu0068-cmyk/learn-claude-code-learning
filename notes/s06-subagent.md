# s06 Subagent：给子任务一个独立上下文

> 日期：2026-12-07｜模型：DeepSeek `deepseek-chat`

## 1. 之前有什么问题

主 Agent 在排查/探索时，会读很多文件、跑很多命令；**每一次 tool_use 和 tool_result 都留在主对话的 `messages[]` 里**。  
任务做完后，这些中间细节大多没用了，但仍然占上下文：贵、慢、容易把重要信息挤掉。

## 2. s06 做了什么

新增一个工具 `task`：

```python
TASK_TOOL = {"name":"task", "description":"Run a subagent with fresh conversation context and return its final text."}
```

调用 `task(prompt)` 时，`run_subagent()`：

1. 新建 `messages = [{"role":"user","content":prompt}]` —— **全新的 message 列表**；
2. 跑一个嵌套的 agent loop（最多 30 轮）；
3. 子 Agent 用 base tools（bash/read/write/edit/glob），**没有 task 工具**；
4. 只把**最终文本**返回给主 Agent，作为 `task` 的 tool_result。

## 3. 边界（很重要）

| 决策 | 选择 | 原因 |
|---|---|---|
| 对话 | 全新 `messages[]` | 主历史不复制给子 Agent |
| 执行 | **同一个进程、同一个 WORKDIR** | 不是进程/文件系统隔离；写文件两边都看得到 |
| 返回值 | 只回最终文本 | 子 Agent 的 tool calls/results 不进主 messages |
| 委派深度 | 子 Agent 没有 `task` | 只允许一层委派 |
| 权限 | 共用 Hooks | 子 Agent 也走同样的权限检查 |

## 4. 实际跑一遍

Prompt：

```text
Use a subtask to find what testing framework this project uses
```

日志：

```text
[Subagent started]
[HOOK] bash(...)  × 9
  [sub] bash: ...
[Subagent done]
[HOOK] Stop: session used 9 tool calls     ← 子 Agent 的 9 次
[HOOK] Stop: session used 1 tool calls     ← 主 Agent 只有 1 次（task）
```

主 Agent 最后只看到 `task` 的返回值（结论：pytest），**没有**子 Agent 读过的 9 次工具调用细节。

## 5. 代价/限制

- 多一次/多次 LLM 调用：更慢、更贵；
- 子 Agent 只回最终文本，细节丢失；prompt 写不好会答偏；
- **不是沙箱**：子 Agent 仍能改同一个工作区；
- 30 轮上限；不能递归委派；
- 子 Agent 也会吃到 `.venv` 噪声（本次日志里就出现了）。

## 6. 后面谁修

- **s08 context compact**：主 Agent 自己的上下文压缩；
- **s13 agent teams**：多 Agent 并行/任务认领/worktree 隔离；
- **s07 skill loading**：按需加载知识，避免 system prompt 膨胀。

## 7. 五问速答

1. 之前什么问题？主上下文被工具细节撑大。
2. 做了什么？`task` 工具 + 嵌套 loop + fresh messages。
3. 为什么现在？先有单 Agent loop，才能谈委派。
4. 代价？token/延迟/摘要丢失/非沙箱/单层。
5. 后面谁修？s08 压缩、s13 团队、s07 技能。

---

## 8. subagent 在 loop 里的位置（结构图）

**父 loop 的结构没变**，只是工具表里多了一项：

```text
父 Agent loop
  LLM(messages=A, tools=base+task)
    → tool_use(task, prompt)
    → handler: run_subagent(prompt)
         ┌─ 子 Agent loop（嵌套）
         │   messages=B = [prompt]
         │   LLM(B, tools=base)
         │     → tool_use(bash/read/...)
         │     → execute
         │     → tool_result 回填 B
         │   ... 直到没有 tool_use
         └─ return final_text
    → 把 final_text 作为 task 的 tool_result 回填 A
  LLM(A) 继续
```

- 父 loop 仍然只有：LLM → tool_use → 执行 → 回填 → 再 LLM；
- `task` 和其他工具一样，走 `TOOL_HANDLERS` 查表；
- 区别只在：`run_subagent` 这个 handler 内部又跑了一个 loop；
- 子 Agent 的 `messages=B` 是全新的，父的 A 不会传进去；
- 子 Agent 没有 `task` 工具，所以不能再委派；
- 父 Agent 阻塞等待子 Agent 结束，不是并行。

## 9. 一句话

> subagent 不是 loop 的新阶段，而是 **一个“内部会跑 loop 的工具”**；父 loop 不变，工具表 +1。

---

## 10. 进程 / 线程 / 函数调用：subagent 到底怎么跑

### 结论

- 同一个 Python 进程；
- **同一个线程**；
- **同步函数调用**：父 Agent 调 `run_subagent()` 后会**阻塞等待**，直到子 Agent 返回；
- 不是并行，不是两个线程，也不是两个进程。

### 调用栈

```text
主线程
  agent_loop(A)                  ← 父 Agent 的 loop
    LLM(A)
    tool_use(task, prompt)
    run_subagent(prompt)         ← 普通函数调用，进入子 Agent
        agent_loop(B)            ← 子 Agent 的 loop（嵌套）
          LLM(B)
          tool_use(bash/read/...)
          execute
          ...
        return final_text        ← 子 Agent 结束
    tool_result = final_text
    LLM(A) 继续
```

- 只有一个“执行流”；
- 父 Agent 在 `run_subagent` 这一行**暂停**，子 Agent 在栈顶跑；
- 子 Agent 返回后，父 Agent 从下一行继续。

### agent 不是线程

- agent = 一个 **loop + 自己的 messages 状态**；
- 它跑在某个线程上，但本身不是线程；
- 所以一个线程里可以有嵌套的多个 agent（通过函数调用栈），但它们**不是同时跑**；
- `messages=A` 和 `messages=B` 是不同栈帧里的局部变量，所以“上下文隔离”是**逻辑隔离**，不是内存/进程隔离。

### 一个线程只能同时跑一个 agent 吗？

是的，对 s06 这种同步代码：**同一时刻只有一个 agent 在推进**。  
父 Agent 调子 Agent 时，父暂停；子返回后父继续。不是“两个人同时干活”。

### 想并行怎么办？

- 线程/进程/async：每个 agent 一个执行流；
- 但共享 `WORKDIR` 会带来写冲突；
- s13 Agent Teams 才处理“多 agent 并行 + 任务认领 + worktree 隔离”。

### 一句话

> **subagent 是一次普通的同步函数调用；函数内部有一个 loop。父 Agent 在调用处阻塞，所以同一线程同一时刻只有一个 agent 在跑。**
