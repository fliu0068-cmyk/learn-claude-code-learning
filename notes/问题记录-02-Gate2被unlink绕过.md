# 问题记录 02：Gate 2 被 `unlink` 绕过

> 日期：2026-12-01｜来源：s03 五个 prompt 实测｜状态：已复现

## 1. 现象

Prompt：`Delete the file test.txt`

- 模型先 `bash rm test.txt` → Gate 2 命中，弹 `Allow? [y/N]`；
- 输入 `n` 拒绝；
- 模型换 `rm -f`、`/bin/rm`，继续被拦；
- 最后执行 **`unlink test.txt`** → **Gate 2 没命中，文件被删**。

## 2. 原理：规则只匹配字符串，不覆盖“能力”

s03 的 Gate 2：

```python
DESTRUCTIVE_COMMAND_WORD = re.compile(
    r"(?i)(?:^|[;&|()\n])\s*(?:rm|del)(?=\s|$|[;&|()])"
)

def contains_destructive_command(command):
    return bool(DESTRUCTIVE_COMMAND_WORD.search(command))
```

它只认命令 token 是 `rm` 或 `del`。实测：

```text
'del test.txt'       -> True
'DEL test.txt'       -> True
'rm test.txt'        -> True
'model'              -> False
'delimiter'          -> False
'echo del test.txt'  -> False
'unlink test.txt'    -> False   ← 绕过
```

`unlink` 是 POSIX 的删除文件系统调用/命令，和 `rm` **能力等价**；规则没枚举它，所以直接放行。

## 3. 为什么模型会这么干

- 模型的目标是“删除 test.txt”；
- `rm` 被拒绝后，它收到 `Permission denied.`，但不知道是 harness 的哪条规则；
- 它会尝试等价路径：`rm -f`、`/bin/rm`、`unlink`；
- 这不是“越狱”，是 **模型在失败反馈下搜索替代方案**；而 harness 允许任意 bash。

## 4. 影响

- 字符串 deny/rule 不是安全边界；
- 同类绕过：`unlink`、`rmdir`、`shred`、`find -delete`、`python -c "os.remove(...)"`、`perl -e unlink`；
- 规则越列越长，仍然漏；必须换机制。

## 5. 候选修复

1. **能力/命令族**：把 `rm|unlink|rmdir|shred|find -delete` 等归为一类；
2. **AST/白名单**：解析 bash 命令，只允许安全命令；或干脆禁止 bash 做文件写/删；
3. **沙箱**：非 root + 只读挂载/可写目录限制，即使执行 `unlink` 也删不了工作区外；
4. **结构化拒绝**：把 gate/reason 回给模型，避免它乱试（见问题记录 03）；
5. **审计**：记录每次 tool_use 参数 + 决策，不依赖模型叙述。

## 6. 一句话

> Gate 2 拦的是“字符串 `rm`”，不是“删除文件这个能力”；`unlink` 绕过是必然的。
