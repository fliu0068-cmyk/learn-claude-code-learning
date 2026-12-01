# tool_use 和 bash 到底什么关系？

> 日期：2026-12-01｜对应 s01/s02

## 1. 先看一次真实调用

在 s02 里强制模型用 `read_file`：

```text
s02 >> > read_file
[English](./README.md) | ...
```

注意：这里显示的是 **`> read_file`**，不是 `$ bash`。
说明模型发出的 tool_use 名字是 `read_file`，harness 没有把它翻译成 bash 命令。

## 2. 模型发的是什么

模型只输出结构化 block：

```json
{
  "type": "tool_use",
  "id": "toolu_123",
  "name": "read_file",
  "input": {"path": "README.md", "limit": 5}
}
```

它没有 shell，也没有“发 bash 命令”这个动作。

## 3. harness 怎么执行

```python
TOOL_HANDLERS = {
    "bash": run_bash,
    "read_file": run_read,
    ...
}

handler = TOOL_HANDLERS[block.name]
output = handler(**block.input)
```

两个 handler 的实现完全不同：

```python
# read_file：直接读文件，没有 shell
def run_read(path, limit=None):
    lines = safe_path(path).read_text(encoding="utf-8").splitlines()
    ...

# bash：才启动 shell
def run_bash(command):
    subprocess.run(command, shell=True, ...)
```

所以：

- 工具名 = `read_file` → 走 Python 文件 API，**不启动 bash**；
- 工具名 = `bash` → 才把 `input.command` 交给 shell。

## 4. 那“哪一圈”是什么

```text
model --tool_use(read_file, {path})--> harness
harness --run_read()--> filesystem
filesystem --content--> harness
harness --tool_result--> model
model --继续推理--> ...
```

这一圈就是 **Agent Loop 的一次迭代**；工具名决定走哪个 handler，不是所有路都通向 bash。

## 5. 为什么 s01 看起来全是 bash

因为 s01 只定义了 **一个工具**：

```python
TOOLS = [{"name": "bash", ...}]
```

所以 `find`、`git` 只能是 bash 参数。s02 加了 `read_file`/`write_file`/`edit_file`/`glob`，模型才有别的路可走。

## 6. 一句话

> **tool_use 是模型发给 harness 的“函数调用请求”；bash 只是其中一个函数。read_file 是另一个函数，内部直接读文件，不经过 shell。**
