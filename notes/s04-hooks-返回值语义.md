# s04 Hooks：返回值到底控制什么？

> 日期：2026-12-01｜对应 s04 Hooks

## 1. 四个 Hook 的控制权

| Hook | 触发时机 | 返回值参与控制流？ | 非 None 的含义 |
|---|---|---|---|
| `UserPromptSubmit` | 用户输入后、送给 LLM 前 | ❌ 不参与 | 只做副作用（日志/注入上下文） |
| `PreToolUse` | 工具执行前 | ✅ 参与 | 返回“拒绝理由” → 本次工具不执行 |
| `PostToolUse` | 工具执行后 | ❌ 不参与 | 只做副作用（日志/告警） |
| `Stop` | 模型不再调工具、循环将退出时 | ✅ 参与 | 返回“继续指令” → 不退出，继续循环 |

## 2. 代码怎么写的

```python
def trigger_hooks(event, *args):
    for hook in HOOKS[event]:
        result = hook(*args)
        if result is not None:
            return result
    return None
```

### PreToolUse

```python
blocked = trigger_hooks("PreToolUse", block)
if blocked:
    results.append({"type":"tool_result", ..., "content": str(blocked)})
    continue          # 跳过 handler，工具不执行
```

- 返回 `None` → 放行，执行 handler；
- 返回非 None（比如 `"Permission denied by user"`）→ 阻止，把这句话作为 tool_result 回给模型。

### Stop

```python
force = trigger_hooks("Stop", messages)
if force:
    messages.append({"role":"user","content": force})
    continue          # 不退出，继续循环
return                # 真退出
```

- 返回 `None` → 允许退出；
- 返回非 None（比如 `"测试还没跑"`）→ 把这句话当用户消息追加，**强制继续一轮**。

### UserPromptSubmit / PostToolUse

```python
trigger_hooks("UserPromptSubmit", query)   # 返回值丢掉
trigger_hooks("PostToolUse", block, output) # 返回值丢掉
```

它们只做日志/告警/上下文注入，**返回值不改变 loop 走向**。

## 3. 类比

- `PreToolUse` = **安检门**：返回值是“拒绝理由”，有理由就拦；
- `Stop` = **下班闸机**：返回值是“还不能走，继续干”的指令；
- `UserPromptSubmit` = **前台登记**：只记录，不影响流程；
- `PostToolUse` = **事后巡检**：只记录/告警。

## 4. 文档 vs 实现的小差异（值得记录）

文档写：“返回**非 None** 时阻止/继续”。

但代码用的是 **truthiness**：

```python
if blocked: ...
if force: ...
```

所以：

- 返回 `""`、`0`、`False` 这些“非 None 但 falsy”的值，**不会**阻止/继续；
- 只有 truthy 的非 None 值（非空字符串、非零数、True、非空 dict/list）才生效。

要么文档改成“返回 truthy 值”，要么代码改成 `is not None`；当前实现两者不一致。

## 5. 一句话

> `None` = “我没意见，按默认走”；非 None = “我有意见/有指令”。  
> 但只有 `PreToolUse` 和 `Stop` 的意见会被 loop 采纳；另外两个只是旁路记录。
