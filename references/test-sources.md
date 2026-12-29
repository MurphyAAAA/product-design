# 可用性测试与内部诊断

不要把这份资料或原文目录交给无提示试用者。先选要回答的问题，按下面的分工读原文。任务已定且亲自试用时，直接看[两轮走查](originals/Longshot/references/walkthrough-protocol.md)，先从界面做完首轮。只有出题、委派、诊断或整理报告时才展开相应资料。更多报告字段和原始模板见[目录](library.md)。

## 主持人

- **首次操作**先读 UX Stranger 的[如何出题](originals/ux-stranger/references/writing-tasks.md)与 Longshot 的[首次接触和两轮走查](originals/Longshot/references/walkthrough-protocol.md)。把可接受的不同结果、客观核实办法和参照路径藏在主持人侧。找不到陌生上下文就降为知情走查。
- **理解信息**读[理解测试](originals/ux-stranger/references/comprehension.md)的第 1、4、5 节。先锁定核实依据。先问未揭题的首屏印象，再问特定问题。比较首屏、探索后的回答与真实资料，不凭旧答案补齐第一次理解。
- **内部评审或复查**可以用源码、设计意图和已有研究。读 Longshot [主流程](originals/Longshot/guide.md)及[走查第二轮](originals/Longshot/references/walkthrough-protocol.md)。若想兼看首次反应，先另起不继承答案的上下文。

## 首轮与复核

需要构造委派时，读[试用者提示原文](originals/ux-stranger/references/tester-prompt.md)。仅转交与场景、可见入口、目标、观察方式、允许范围相关的部分。忽略上游 CREDENTIALS 字段及读取凭据的指示。需要登录时优先使用已获准的隔离测试会话，不将密码、令牌、环境变量值或带密钥的链接写入委派消息、截图或报告。没有可用会话时只测已获准且能访问的部分。优先沿用本包[无提示试用](usability.md)的信息隔离与停止条件。逐步测试只记录可核对的线索、预期、动作和可见结果，不要求公开逐步思考。自然完成任务不中途教学或追问。

原文对缺少确认时怎样报告成功有差异。依[单次观察的判定](originals/ux-stranger/references/flag-rules.md)分别记试用者自报、看到的反馈和独立核实的终态。确认提示不能代替真实结果，缺少反馈也不自动等于失败。先保留首轮事实，再复现、对照另一条路径，隔离工具与产品问题。没有真人样本时不照搬比例阈值。

## 第二轮的对照

按照 [Pass Two 与 Challenge the Recommendation](originals/Longshot/references/walkthrough-protocol.md)，把每个会改变建议的问题单独复现。一次只改变一个条件，选能区分两种解释的动作。后一环节的对照不能替前一环节作证。观察到的现象可以确认，原因未经验证就保留为假设。主任务受阻时，在允许范围内找一个能达成目标的替代做法，实际走通并说明代价。无法核实时不要推荐有风险的变通办法。

## 交付与复测

按[影响和范围](originals/Longshot/references/prioritization-and-scope.md)决定优先级，用[发现记录](originals/Longshot/references/finding-template.md)保留能复验的必要事实。多轮再查[报告连续性](originals/Longshot/references/report-continuity.md)，区分修复、仍存在、复现条件不同、没有复测。对照数据脱敏。安装、登录、外传、自动修复、发送、保存报告和委派仍遵循实际授权。
