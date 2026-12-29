# Product Design · 产品设计与可用性测试

用这个 Skill，让 Codex 从需求开始设计并实现可操作的界面，再检验结果。也可以单独评审一张截图、改一句提示，或测试第一次接触页面的人能否找到入口。

[安装与试用](#安装与试用) · [四个离线案例](examples/README.md) · [Skill 入口](SKILL.md) · [原文目录](references/library.md)

想先看效果？下载后双击 `examples` 里的任意 HTML 就能试用，无需先安装 Skill。

![印刷博物馆展览导读。右侧是反刻的铅字，左侧将平日和夜场的开放时段、入场截止时间分列对齐。](examples/images/exhibition.png)

**4 月 2 日晚上八点半到馆，还能进吗？** 不能。虽然 21:00 才闭馆，夜场在 **20:15** 就停止入场了。导读把两种时间分列，再突出最影响出门决定的那一项。可以对照[手机画面](examples/images/exhibition-mobile.png)，看看缩窄以后，两条信息还能不能一眼分清。

## 安装与试用

1. 在仓库首页选择 **Code → Download ZIP** 并解压，或者用 Git 克隆仓库。
2. 将包含 `SKILL.md` 的整个文件夹命名为 `product-design`，放在下面任一位置。已有同名安装时避免重复安装。

| 使用范围 | 最终入口 |
| --- | --- |
| 当前项目 | `<项目根目录>/.agents/skills/product-design/SKILL.md` |
| 当前用户的各个项目 | `~/.agents/skills/product-design/SKILL.md` |

安装后，在自己的项目里打开 Codex，输入 `$product-design` 并描述任务。可以从下料台开始。

```text
$product-design 打开此 Skill 目录内的 examples/cutting.html，先别改代码。
只看操作前的画面，能否判断把 S2 移到 C 后，B 和 C 各会剩多少？
先记录预期，再实际操作核对。
```

例如，按项目安装时，文件位于 `.agents/skills/product-design/examples/cutting.html`。若列表尚未刷新，可新开会话或重启 Codex。详见 [OpenAI 的本地 Skill 指南](https://learn.chatgpt.com/docs/build-skills)。

![样柜饰条下料台。选中 S2 时，右侧同时显示原料 B 取下后的余量和移入 C 后的余量。](examples/images/cutting.png)

原料 B 现在超出 160 毫米。取下 S2 后，B 能剩 **423 毫米**。移到 C 后，C 能剩 **560 毫米**。操作者在移动前就能比较两边的结果。[试着排完最后一件并生成交接单](examples/README.md#样柜饰条下料台)。

## 按需要用

每次调用用 `$product-design` 开头。指定只设计、只评审或只测试，就可以把工作停在相应阶段。

| 想解决的问题 | 可以这样说 |
| --- | --- |
| [产品与交互](references/interaction.md) | 先设计如何对照昨天的版本、取出旧稿，再回到今天的编辑位置。路径明确后直接实现。 |
| [视觉与排版](references/visual.md) | 看这张截图，第一眼会看到什么？只改信息层次，保留功能和原文。 |
| [中文文案](references/copy.md) | 用户退出只影响自己，发起人退出影响全组。给两种身份各写一对看得懂后果的按钮。 |
| [内部评审](references/review.md) | 可以读实现。检查哪些改动会让原确认失效，找出界面和数据不一致的情况。 |
| [独立试用](references/usability.md) | 安排没看过实现的子代理，用练习副本取出旧稿并保留今天的修改。别提示入口，只测试。 |
| [匿名对照](references/evaluation.md) | 用相同内容和窗口比较两版，分别报告功能差别与视觉判断。保留原始样本。 |

完整开发时，先确定关键操作和成功条件，再设计和实现。遇到难以从文字判断的取舍，可以先试做局部交互。交付前用真实内容检查结果，把适合复用的经验留在[项目记录](references/learning.md)中。

## 示例与资料

[案例页](examples/README.md)收录展览导读、下料台、提花校样和电台对时。四份 HTML 都能在本地独立打开。案例来自开发期间的不同版本，画面和操作可复核。浏览器测试和 AI 试用不能代表真人的偏好或成功率。

Skill 按任务查阅 Impeccable、PM-Skills、Interface Design、Longshot 和 UX Stranger 的资料。实际操作、截图和独立试用取决于运行环境中的可用工具及授权。只提供截图时，评审范围限于画面能证明的内容。

[原始资料索引](references/library.md) · [来源与改动说明](NOTICE.md)

## 开源许可

本项目的原创内容，包括 Skill 指引、中文文档、HTML 示例和展示截图，采用 [Apache License 2.0](LICENSE)。你可以在遵守许可条款的前提下使用、修改、分发和商用。

第三方原文及其他上游材料保留各自的许可。改编内容中来自第三方的部分仍需遵守相应条款。各项来源、改动和归属见 [NOTICE.md](NOTICE.md) 和 [上游许可文件](licenses/)。
