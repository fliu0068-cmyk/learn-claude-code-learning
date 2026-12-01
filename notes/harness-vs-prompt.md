# 提示词 vs Harness 代码：到底差在哪？

> 日期：2026-12-01｜对应 s03 Permission

## 1. 你的疑问

“我们设这些东西，不还是设置一堆提示词吗？没感觉有质的区别。”

对，**工具描述/系统提示确实是提示词**；但 s03 里真正拦住操作的不是这些文字，是 `check_permission()` 这些**代码**。

## 2. 五层东西，别混

| 层 | 是什么 | 能不能被模型“说服” | 有没有真实副作用 |
|---|---|---|---|
| system prompt | 给模型的角色/规则文字 | 能（概率性） | 没有 |
| tool description | 告诉模型工具能干什么 | 能（影响选择） | 没有 |
| input_schema | 参数结构，机器可校验 | 不能（格式错就拒绝） | 没有 |
| handler（run_read/run_bash） | 真正执行 | 不能 | **有** |
| gate/hook/sandbox | 执行前后的确定性策略 | 不能 | **有** |

**质变发生在第 4、5 层**：从“文字建议”变成“代码执行/强制拦截”。

## 3. s03 的代码证据

```python
DENY_LIST = ["rm -rf /", "sudo", ...]

def check_permission(block):
    if block.name == "bash":
        reason = check_deny_list(block.input.get("command", ""))
        if reason:
            print("[blocked]", reason)
            return False          # ← 直接返回，handler 不会执行
    ...
```

模型在对话里说“请允许我执行 sudo”没用；
模型在 system prompt 里被要求“不要请求审批”也没用；
**代码 return False，后面的 `run_bash` 就不会被调用。**

## 4. 类比

- 提示词 = 给员工的**操作手册**：“不要进机房”；
- tool description = **菜单**：“这是锤子，可以敲钉子”；
- handler = **真正干活的机器**；
- gate = **门禁/财务系统**：你说“我是好人”没用，刷卡不过就是不过；
- sandbox = **物理隔离**：门锁、围栏。

手册可以写得很严，但员工可能忘、可能误解、可能被说服；
门禁是确定性的。

## 5. 但提示词也不是没用

- 模型**选不选**某个工具、会不会乱来，确实受提示词影响；
- 提示词负责“引导”，harness 代码负责“兜底”；
- 只有提示词 = 靠自觉；只有代码 = 模型可能不会用/用错工具；两者都要。

## 6. s03 里哪些是提示词，哪些是代码

- 章节页文字、prompt 列表、system prompt：**提示词/文档**；
- `DENY_LIST`、`PERMISSION_RULES`、`check_rules()`、`ask_user()`、`return False`：**代码**；
- 截图里的 “bash + rm 会触发闸门 2” 不是提示词让它触发，是 `contains_destructive_command()` 这个正则命中后**代码触发**。

## 7. 一句话

> **提示词影响模型“想做什么”；harness 代码决定“能不能真的做”。** s03 的质变不是多写了几句提示，而是把“危险动作”从“模型自觉”变成了“代码拦截”。
