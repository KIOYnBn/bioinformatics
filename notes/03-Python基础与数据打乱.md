---
createdAt: 2026-11-27T07:50:43.017Z
updatedAt: 2026-11-27T07:52:00.401Z
lastViewedAt: 2026-11-27T07:52:42.030Z
field: 生物信息学基础
---
# Python 基础与数据打乱

> 零散的 Python 语法速查与常用数据处理小片段。

## 1. 基础语法速查

```python
a = 1
b = f'a = {a}'          # 输出 b = 'a = 1'
```

- `//`：整除。
- 其他类型转 dict：`dict(zip(('a', 'b'), (1, 2)))`，需要 `zip`。
- 查看函数内容：`print.__doc__`。
- `*args` 与 `**kwargs`：
  - `def a(*c)`：`c` 接收多个位置参数（元组）。
  - `def a(**c)`：`c` 初始化为一个字典（关键字参数）。

## 2. 常见内置函数

`filter()`、`map()`、`help()`、`dir()`、`globals()`、`locals()`、`exec()`、`eval()`。

## 3. 数据打乱

```python
import random

indices = list(range(num_example))
random.shuffle(indices)
```
