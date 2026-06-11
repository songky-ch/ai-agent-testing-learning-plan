# 第 1 周第 3 天：TDD 第一次红绿循环

## 今日目标

完成今天的学习后，你应该能够：

1. 解释 TDD 的 RED、GREEN、REFACTOR。
2. 先写测试，再写生产代码。
3. 区分“测试失败”和“测试运行错误”。
4. 使用 pytest 运行一个精确测试。
5. 只实现测试要求的最小功能，避免需求扩张。

## 今日范围

今天只实现一个纯函数：

```python
count_non_empty_lines(text: str) -> int
```

规则：

- 使用 `str.splitlines()` 识别逻辑行。
- 只包含空格或制表符的行视为空行。
- 空行不计数。
- 其他行计数为 1。

今天不做：

- 命令行参数。
- 文件读取。
- 单词和字符统计。
- 中文分词。
- 多文件支持。
- Windows `.exe` 打包。

控制范围本身就是工程能力。先让一个行为可靠工作，再进入下一个行为。

## 60 分钟安排

| 时间 | 内容 |
| --- | --- |
| 10 分钟 | 创建虚拟环境并安装项目 |
| 10 分钟 | 理解 RED-GREEN-REFACTOR |
| 15 分钟 | 编写第一个失败测试并验证 RED |
| 15 分钟 | 编写最小实现并验证 GREEN |
| 10 分钟 | 补充边界测试、记录结果与复盘 |

## 一、准备隔离环境

在 W1D3 worktree 根目录运行：

```bash
python3 -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install -e '.[dev]'
.venv/bin/python -m pytest --version
```

为什么使用虚拟环境：

- 不污染系统 Python。
- 每个项目拥有独立依赖。
- 更容易复现开发和 CI 环境。
- 删除 `.venv` 即可重建，不需要提交到 Git。

## 二、TDD 的三个阶段

### RED：先写一个失败测试

先描述“代码应该做什么”，然后运行测试。

你必须看到测试因为功能尚未实现而失败。这样才能证明测试确实能够发现缺失行为。

RED 的有效失败：

```text
AssertionError: assert 0 == 2
```

RED 的无效错误：

```text
SyntaxError
ModuleNotFoundError
IndentationError
```

后者说明测试环境或代码结构有问题，还没有真正测试目标行为。

### GREEN：写最小实现

只写足以让当前测试通过的代码。

不要顺手增加：

- 文件路径参数。
- 配置系统。
- 日志框架。
- 多语言分词。
- 尚未被测试要求的通用抽象。

### REFACTOR：在全绿后整理

只有测试全部通过后，才可以：

- 改善变量名。
- 删除重复。
- 简化结构。

重构不能改变外部行为，重构后必须重新运行测试。

## 三、创建目录

你需要创建：

```text
src/
  text_stats/
    __init__.py
    counter.py
tests/
  test_counter.py
```

职责：

- `counter.py`：保存文本统计纯函数。
- `test_counter.py`：保存可重复执行的行为测试。
- `__init__.py`：声明 Python 包。

## 四、RED：第一个测试

先创建 `tests/test_counter.py`，写一个测试：

```python
from text_stats.counter import count_non_empty_lines


def test_counts_non_empty_lines() -> None:
    text = "first line\n\nsecond line\n"

    result = count_non_empty_lines(text)

    assert result == 2
```

为了让测试能够被导入，可以先创建函数签名，但函数必须返回明显错误的占位结果：

```python
def count_non_empty_lines(text: str) -> int:
    return 0
```

运行精确测试：

```bash
.venv/bin/python -m pytest tests/test_counter.py::test_counts_non_empty_lines -v
```

预期：

```text
FAILED
assert 0 == 2
```

如果测试直接通过，不要进入 GREEN。先检查测试是否真的覆盖了缺失行为。

## 五、GREEN：最小实现

确认 RED 后，再修改 `count_non_empty_lines`。

你需要自己完成实现，提示只有两条：

1. `text.splitlines()` 可以获得逻辑行。
2. `line.strip()` 可以判断一行是否只包含空白。

重新运行：

```bash
.venv/bin/python -m pytest tests/test_counter.py::test_counts_non_empty_lines -v
```

预期：`1 passed`。

## 六、补充两个边界测试

在第一个测试通过后，继续按 RED-GREEN 循环补充：

1. 空字符串返回 `0`。
2. 只包含空格、制表符和空行的文本返回 `0`。

每次只新增一个测试：

```text
新增测试
  -> 运行并观察结果
  -> 必要时修改最小实现
  -> 再运行全部测试
```

最终运行：

```bash
.venv/bin/python -m pytest -v
```

预期：3 个测试全部通过。

## 七、检查改动

运行：

```bash
git status -sb
git diff --check
git diff
```

确认：

- `.venv/` 没有出现在 Git 状态中。
- 没有提交 `.DS_Store`。
- 没有修改 W1D1、W1D2 的答案。
- 没有实现今天范围之外的功能。

## 今日练习记录

完成代码后填写：

```text
exercises/week01/day03/tdd-record.md
```

不要伪造命令输出。只记录你实际运行后看到的关键信息。

## 验收标准

- 使用项目虚拟环境运行 pytest。
- 第一个测试先出现预期失败。
- 能解释失败为何是有效 RED。
- 实现代码只覆盖非空行统计。
- 最终 3 个测试全部通过。
- `.venv/`、`.DS_Store` 未被 Git 跟踪。
- TDD 记录填写完整。

## 面试检查题

1. 为什么测试写完后必须先看到它失败？
2. `ModuleNotFoundError` 为什么通常不算有效的 RED？
3. GREEN 阶段为什么强调“最小实现”？

## 成本替代方案

今天不调用任何大模型 API，不消耗模型 Token Plan。除 Codex 陪学外，全部练习在本地完成。

