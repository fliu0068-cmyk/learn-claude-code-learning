# s08 Context Compact：归档、缩短、摘要

> 日期：2026-12-07｜模型：DeepSeek `deepseek-chat`
> 日志：`notes/evidence/s08-2026-12-07.txt`、`notes/evidence/s08-compact-2026-12-07.txt`

## 1. 三个实验的实际结果

| # | 实验 | 实际发生 | 产物 |
|---|---|---|---|
| 1 | 读 s01–s05 README，比较一级标题 | 模型用 `glob` + `bash` 读取/提取；给出标题表和命名规律 | 无 transcript（消息数不到 50） |
| 2 | 分析 `web/src/data/generated/docs.json` | 文件约 487KB；`tool_result_budget` 把完整输出存到 `.task_outputs/tool-results/`，上下文只留预览 | `.task_outputs/tool-results/` 9 个文件，约 88KB |
| 3 | 比较 s08 与 s09 的上下文/记忆 | 模型回答了 s08 四级压缩、s09 持久记忆，结构清楚 | 无 `[auto compact]`；`.transcripts/` 未生成 |

**结论：前两个实验正常；第三个实验没有触发 `[auto compact]`。**

## 2. 为什么实验 3 没触发压缩

s08 的顺序是：

1. `tool_result_budget`：单条大结果先转存，上下文只留预览；
2. `snip_compact`：消息数 ≥ 50 才归档；
3. 如果 `estimate_chars(messages) > 50000`，才 `micro_compact` → `fit_tool_results` → `compact_history`（打印 `[auto compact]`）。

三个 prompt 跑完，消息数和字符数都没到阈值，所以只看到 `.task_outputs`，没有 `.transcripts` / `[auto compact]`。

## 3. 补一个“强制大读取”实验

Prompt：

```text
请用 bash 一次性读取 s01_agent_loop 到 s17_goal_loop 所有 README.md 的全文（cat），不要总结，完整保留在上下文里。
```

实际结果：

- `.task_outputs/tool-results/` 约 **1.4MB**；
- `.transcripts/` **11 个文件，约 568KB**；
- 模型只拿到部分内容：s01–s15 的大输出被 `tool_result_budget` 转存成占位符，**模型只看到 s16/s17 全文**；
- 模型明确说：“The larger cat output did not actually stay in my context... saved into .task_outputs...”，没有编造 s01–s15 的内容。

**仍然没有打印 `[auto compact]`。** 说明这次是 `tool_result_budget` + `snip_compact` 先把上下文压下去了，没走到 LLM 摘要那一步。

## 4. 新奇/值得注意

1. **压缩不是一步，是四层**：大结果转存 → 消息归档 → 就地缩短 → LLM 摘要；不同层有不同的触发条件。
2. **工具结果转存会“骗”模型**：模型看到的是 `[persisted-output]` 预览，不是全文；它可能误以为自己读到了，或像这次一样明确报告没读到。
3. **`.transcripts/` 不等于 `[auto compact]`**：11 个 transcript 是 `snip_compact` 的归档；auto compact 的 LLM 摘要没触发。
4. **模型这次表现很好**：它没有编造 s01–s15，而是说“我没拿到全文，只能确认 s16/s17”，这是可观测性/诚实性的正面案例。
5. **想真正读全 17 章，要分块读**：一次 cat 太大，会被转存；应该按文件/按行分页读，或让模型自己分块。

## 5. 一句话

> s08 的核心不是“一个摘要函数”，而是**分层压缩**：先转存大结果，再归档旧消息，再缩短，最后才让 LLM 摘要；触发哪一层，取决于消息数和字符数。
