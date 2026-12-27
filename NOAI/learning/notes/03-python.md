# 模块 03：Python 基础补缺

> 难度 ★★　覆盖：NA-03/04/05/06　建议 60 分钟

NOAI A 区要求：基本语法（算术/关系/输入输出）、程序结构（顺序/分支/循环）、字符串/列表/字典/元组等数据结构、函数/模块/包、内置函数与 `os`/`math`/`random`/`sys`、在文档帮助下用第三方库、读懂代码、排序查找等简单算法。d2l 前面只覆盖了其中一部分，这一模块把剩下的一次补齐。

## 1. 模块与标准库

```python
import math                 # 整个模块
from random import randint  # 只拿一个函数
import os
```

| 模块 | 函数 | 作用 |
|---|---|---|
| `math` | `sqrt`、`pi`、`gcd`、`floor`、`ceil` | 数学运算 |
| `random` | `random()`、`randint(a,b)`、`choice(seq)`、`shuffle(lst)`、`seed(x)` | 随机数与打乱 |
| `os` | `listdir`、`path.exists`、`path.join`、`path.basename`、`getcwd`、`makedirs` | 文件系统与路径 |
| `sys` | `argv`、`exit` | 命令行参数与退出 |

`if __name__ == "__main__":` 让“被导入时不执行测试代码”。模块搜索路径由 `sys.path` 决定：当前目录、标准库、第三方包（`site-packages`）。包是带 `__init__.py` 的目录，可以用 `包.模块` 的形式导入。

## 2. 元组、字典、集合

```python
t = (1, 2, 3)         # 元组：不可变，可作字典键
d = {"a": 1}          # 字典：键值对，按键查
s = {1, 2, 3}         # 集合：不重复，支持交并差
```

| 结构 | 有序 | 可变 | 适用 |
|---|---|---|---|
| 列表 | 是 | 是 | 顺序数据、可重复 |
| 元组 | 是 | 否 | 固定记录、字典键 |
| 字典 | 是（3.7+ 保插入序） | 是 | 按键查找、计数 |
| 集合 | 否 | 是 | 去重、交并差 |

字典访问不存在的键会抛 `KeyError`；用 `d.get(k, 默认值)` 更安全。字典底层是哈希表，按键的哈希值定位，平均 $O(1)$，所以键必须可哈希（字符串、数字、元组可以；列表不行）。

集合运算：`|` 并集、`&` 交集、`-` 差集、`^` 对称差；`remove` 删除不存在的元素会抛 `KeyError`，`discard` 不抛。

## 3. lambda 与 map / filter / reduce

```python
list(map(lambda x: x * 2, [1, 2, 3]))          # [2, 4, 6]
list(filter(lambda x: x > 1, [1, 2, 3]))       # [2, 3]
from functools import reduce
reduce(lambda a, b: a + b, [1, 2, 3])          # 6
```

`map`、`filter` 返回迭代器，要 `list()` 才看得到列表；`reduce` 需要导入。

闭包的坑：lambda 捕获的是变量本身，不是当时的值。`fs = [lambda x: x + i for i in range(3)]` 里三个 lambda 共享同一个 `i`，循环结束时 `i=2`，`[f(0) for f in fs]` 得 `[2, 2, 2]`。要固定值就写 `lambda x, i=i: x + i`。

## 4. 列表推导式

```python
[x * x for x in range(4)]              # [0, 1, 4, 9]
[x for x in range(6) if x % 2 == 0]    # [0, 2, 4]
{x: x + 1 for x in range(3)}           # {0: 1, 1: 2, 2: 3}
```

## 5. 排序与查找（NA-06）

```python
nums = [5, 2, 8, 1]
nums.sort()                       # 原地排序，返回 None
sorted(nums, reverse=True)        # 返回新列表
sorted(words, key=len)            # 按长度排
```

`sorted` / `sort` 是稳定排序：key 相同的元素保持原顺序。常见排序：冒泡（相邻比较、每轮把最大送到末尾）、选择（每轮选最小放到前面）、插入（逐个插入已排序部分，基本有序时很快）、快速（选基准分左右）。二分查找要求数组有序，比较中间元素后缩小一半，复杂度 $O(\log n)$。

```python
def binary_search(a, target):
    lo, hi = 0, len(a) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if a[mid] == target:
            return mid
        if a[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1
```

## 6. 读代码与第三方库（NA-05/06）

读代码先看函数签名与返回值，再看循环边界与条件分支；遇到 `try/except`、`with open(...)` 知道是异常处理与文件操作。在文档帮助下使用第三方库时，重点是查清：**函数名、参数、返回值、以及它要求的数据格式**——例如 `sklearn.linear_model.LinearRegression` 用 `fit(X, y)` 训练、`predict(X)` 预测。

## 7. 自测

1. `random.seed(3)` 的作用是什么？
2. `d = {"a": 1}`，`d["b"]` 与 `d.get("b", 0)` 各会怎样？
3. 二分查找对数组有什么要求？为什么复杂度是 $O(\log n)$？
4. `sorted(["banana", "apple", "cherry"], key=len, reverse=True)` 的结果？
5. `map` 返回的是什么？要得到列表怎么办？

> [!note]- 答案
> 1. 固定随机数序列，使结果可复现。
> 2. `d["b"]` 抛 `KeyError`；`d.get("b", 0)` 返回 0。
> 3. 数组必须有序；每次比较把范围缩小一半。
> 4. `['banana', 'cherry', 'apple']`（banana 与 cherry 同为 6，稳定排序保持 banana 在前）。
> 5. 迭代器；`list(map(...))`。
