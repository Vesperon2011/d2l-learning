# CAICP & NOAI 模拟测试

**当前阶段（2026-12-27 起）：NOAI 2027 备考。** CAICP-J 两轮均已过一等奖线（第一轮 95/100、第二轮 131.75/150），CAICP 阶段结束；之前做过的卷子已清理，只保留错题本 [`mistakes.md`](mistakes.md)、复习资料 [`review.md`](review.md)、成绩 [`scores.md`](scores.md) 与覆盖/大纲文件（git 历史仍可找回）。

NOAI 的大纲见 [`outline-noai.md`](outline-noai.md)，与 d2l 的差距和补课优先级见 [`learning/gaps-noai.md`](learning/gaps-noai.md)，题型见 [`format-noai.md`](format-noai.md)，2026 真题任务题面整理见 [`learning/noai-2026-tasks.md`](learning/noai-2026-tasks.md) 与 [`learning/apoai-2026-tasks.md`](learning/apoai-2026-tasks.md)；2024–2026 第一轮真题与原卷分析见 [`learning/noai-past/`](learning/noai-past/) 与 [`learning/noai-past-analysis.md`](learning/noai-past-analysis.md)。

测试完全仿照官方真题的形式，题目原创，不抄真题原文。

## 日程与目标（2026-11-22 更新）

**不再固定日期**，改为**按需出卷**：学习者说"出一套"时再出。

| 项 | 规则 |
|---|---|
| 出卷时机 | 按需（学习者要求时） |
| 第一轮 | **NOAI 第一轮**（A、B 区），不再出 CAICP 第一轮 |
| 第二轮 | CAICP J + S 融合；NOAI 第二轮出题时机到后再融合 |
| 暂停 | 未要求时不出卷，不催 |

**目标线（一等奖水平）**：第一轮（NOAI）≥ 85 / 100，第二轮 ≥ 110 / 150。

难度按成绩递进（5 档，规则见 `CAICP&NOAI/scores.md`）：连续两次高出目标线 5 分以上升一档，
低于目标线则保持或降档。

## 每日一组是什么

| 卷 | 题型 | 分值 | 建议用时 |
|---|---|---|---|
| 第一轮 | 单选 10×5 + 多选 6×5 + 判断 10×2 | 100 | 45 分钟 |
| 第二轮 | 单选 10×5 + 多选 6×5 + 判断 10×2 + 编程 2×25 | 150 | 75 分钟 |

**第二轮涵盖第一轮内容**（官方就是这样设计的），所以第二轮的客观题会带第一轮的基础点。
难度按 **S 级**出（S 涵盖 J），J 级的考点在覆盖表里逐条登记。

## 目录

```
CAICP&NOAI/
  README.md        本文件
  format.md        CAICP 题型规范与出题纪律
  outline-j.md     J 级考纲条目（编号）
  outline-s.md     S 级考纲条目（编号）
  outline-noai.md  NOAI 2027 大纲条目（A/B/C/D 区）
  format-noai.md   NOAI 题型与出题时机
  coverage.md      覆盖矩阵：考纲条目 → 日期与题号
  learning/        与 d2l 的差距清单（CAICP 与 NOAI 各一份）
  review.md        复习资料（问过 + 错过）
  mistakes.md      错题本
  learning/        NOAI 差距清单、笔记
      round2.md         第二轮试卷
      topics-round1.md  第一轮知识点清单（先复习再做）
      topics-round2.md  第二轮知识点清单
      answers.md        答案与评分
```

## 评分

- 单选 5 分；多选 5 分（全对满分，少选得 3 分，错选 0 分）；判断 2 分
- 编程每题 25 分：正确性 20（5 组用例，每组 4 分）+ 代码风格 5
- 每天两卷合计 250 分。做完自己对答案，错题写进当天的错题清单

## NOAI 部分

- 大纲：`outline-noai.md`（A、B 区 = 第一轮省选；C、D 区 = 第二轮中国站）
- 形式：`format-noai.md`（2027 第一轮：单选/多选/材料分析/程序补全；第二轮：上机 4 道实践任务）
- **出题时机**：d2l 完成 B08 后开始出 NOAI 第一轮模拟；完成 B18 与 B24 后出第二轮任务。
  在那之前只维护大纲与差距清单，不出卷。

## 与 d2l 学习的关系

CAICP 模拟是**第二条线**，不替代 d2l 的主线。每天至少一课 d2l 新内容的要求不变；
CAICP 的卷子放在 d2l 之后做，或按当天精力分配。

## 复习资料

- [`review.md`](review.md)：问过 + 错过的点汇总（错题清单、Python API 速查、概念速查、易混对照、编程套路）
