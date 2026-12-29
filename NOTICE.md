# 来源、许可与适配

## 项目许可

本项目的原创部分采用 [Apache License 2.0](LICENSE)，包括入口与任务指引、中文说明、示例代码和截图中由本项目贡献的内容。此授权仅适用于本项目有权许可的部分。

Impeccable 和 PM-Skills 的原始材料采用 Apache-2.0。Interface Design、Longshot、UX Stranger 以及下文列出的 Platform Design Skills 资料采用 MIT。第三方材料的原有许可、版权与归属声明继续适用，详见 [licenses](licenses/) 和下方各项目说明。

Original contributions to this project are licensed under the [Apache License, Version 2.0](LICENSE). Third-party materials remain subject to their respective licenses and notices.

统一的 Codex 入口把五个来源中的产品设计方法与原始资料放在一起。上游未参与本版评审。分发时请连同原始许可和归属说明一起保留。原始文档中的命令、示例、角色和前置要求供理解使用，不会自动启用第三方插件或服务。

## 保留范围与路径

- 共保留 251 条原始文件路径对应的字节，包括下方原先 25 份方法文档和 6 份许可或声明。完整目录见[原文目录](references/library.md)。每篇来自下方同一仓库的固定提交。除顶层词条重命名、目录位置与新增的中文导航外，上游正文未改写。按需使用的旧版六篇中文说明继续保留。
- 入口统一由原路径的 SKILL.md 改名 guide.md，避免被识别为另一套独立 Skill。Impeccable 来自 .agents/skills/impeccable/，Interface Design 的 guide.md 与 commands 分别取自 .claude/skills/interface-design/ 和 .claude/commands/，reference 沿用原项目路径。Longshot 与 UX Stranger 来自相应的 skills 子目录。UX Stranger 根目录的 agents/ux-tester.md、PRIVACY.md 另按原位置保留。
- PM-Skills 沿用 skills/ 和 site/ 的相对位置，纳入 51 个主题及其参考目录，包含原始例子和模板。两份规范的概念页链接使用[中文跳转说明](references/originals/pm-skills/site/src/content/docs/concepts/workshop-sprints-vs-agile-sprints.md)。会议文书、发版维护等不相关主题不参与日常选择。没有引入各项目的执行程序。静态字体数据仅为索引，未包含字体文件。
- Impeccable 的 iOS、Android 章节源自 ehmo 的 [platform-design-skills](https://github.com/ehmo/platform-design-skills)，依据[其许可](licenses/platform-design-skills.txt)保留归属。详见[上游声明](licenses/impeccable-NOTICE.md)。

## 本地说明的改编依据

新增的[界面文案](references/copy.md)参照 Impeccable 的 [Clarify](references/originals/impeccable/reference/clarify.md)整理中文起草、连读与核对方法。视觉与评审指引结合 Interface Design 的 Subtle Layering，区分同一平面的信息和真正的浮层。对照评估另明确保留原始样本。以下旧版说明仍供核对来源。

下列各段记录旧版中文方法的改写范围。其提到的删减只作用于中文说明。上方原文目录另保留原始文件。

## [Impeccable](https://github.com/pbakaus/impeccable/tree/627cccb231eb9d83bd38ef8bcdbbae0fca7d3048) · [Apache-2.0](licenses/impeccable.txt)

Paul Bakaus，2025。适用于 interaction、visual、review。把 Shape、Clarify、Operate / Read、布局、字体、动效与 Critique 改写为关键状态、分用途构图、文案与内部双向复核。取消固定轮次、专用工具与落盘流程。

根据 [impeccable](https://github.com/pbakaus/impeccable/blob/627cccb231eb9d83bd38ef8bcdbbae0fca7d3048/.agents/skills/impeccable/SKILL.md)、[shape](https://github.com/pbakaus/impeccable/blob/627cccb231eb9d83bd38ef8bcdbbae0fca7d3048/.agents/skills/impeccable/reference/shape.md)、[critique](https://github.com/pbakaus/impeccable/blob/627cccb231eb9d83bd38ef8bcdbbae0fca7d3048/.agents/skills/impeccable/reference/critique.md)、[mode-operate](https://github.com/pbakaus/impeccable/blob/627cccb231eb9d83bd38ef8bcdbbae0fca7d3048/.agents/skills/impeccable/reference/mode-operate.md)、[mode-read](https://github.com/pbakaus/impeccable/blob/627cccb231eb9d83bd38ef8bcdbbae0fca7d3048/.agents/skills/impeccable/reference/mode-read.md)、[layout](https://github.com/pbakaus/impeccable/blob/627cccb231eb9d83bd38ef8bcdbbae0fca7d3048/.agents/skills/impeccable/reference/layout.md)、[typeset](https://github.com/pbakaus/impeccable/blob/627cccb231eb9d83bd38ef8bcdbbae0fca7d3048/.agents/skills/impeccable/reference/typeset.md)、[animate](https://github.com/pbakaus/impeccable/blob/627cccb231eb9d83bd38ef8bcdbbae0fca7d3048/.agents/skills/impeccable/reference/animate.md)、[clarify](https://github.com/pbakaus/impeccable/blob/627cccb231eb9d83bd38ef8bcdbbae0fca7d3048/.agents/skills/impeccable/reference/clarify.md) 改编。

保留[原项目第三方声明](licenses/impeccable-NOTICE.md)。本包没有携带其浏览器扩展、字体文件或自动同意脚本。iOS 和 Android 的资料与归属见上文。

## [PM-Skills](https://github.com/product-on-purpose/pm-skills/tree/aef06920755264927775ebe3524e5d40d3454223) · [Apache-2.0](licenses/pm-skills.txt)

Jonathan Prisant，2026。适用于 interaction、learning、usability。把问题定义、用户旅程、选题、独立构思和观察对照从工作坊改为个人项目可执行的短流程。保留未知项，不生成虚构访谈。

根据 [define-problem-statement](https://github.com/product-on-purpose/pm-skills/blob/aef06920755264927775ebe3524e5d40d3454223/skills/define-problem-statement/SKILL.md)、[discover-journey-map](https://github.com/product-on-purpose/pm-skills/blob/aef06920755264927775ebe3524e5d40d3454223/skills/discover-journey-map/SKILL.md)、[tool-design-sprint-map-and-target](https://github.com/product-on-purpose/pm-skills/blob/aef06920755264927775ebe3524e5d40d3454223/skills/tool-design-sprint-map-and-target/SKILL.md)、[tool-design-sprint-sketch](https://github.com/product-on-purpose/pm-skills/blob/aef06920755264927775ebe3524e5d40d3454223/skills/tool-design-sprint-sketch/SKILL.md)、[tool-design-sprint-test-and-score](https://github.com/product-on-purpose/pm-skills/blob/aef06920755264927775ebe3524e5d40d3454223/skills/tool-design-sprint-test-and-score/SKILL.md) 改编。

## [Interface Design](https://github.com/Dammyjay93/interface-design/tree/2f9be3206855bcb2d1d0af262c8bae25cba6658d) · [MIT](licenses/interface-design.txt)

Damola Akinleye，2026。适用于 visual、learning、review。精简领域联想、层次、比例、系统变量和一致性检查。按任务语境选择风格，设计记录增加证据、反例与停用条件。

根据 [interface-design](https://github.com/Dammyjay93/interface-design/blob/2f9be3206855bcb2d1d0af262c8bae25cba6658d/.claude/skills/interface-design/SKILL.md)、[system-template](https://github.com/Dammyjay93/interface-design/blob/2f9be3206855bcb2d1d0af262c8bae25cba6658d/reference/system-template.md) 改编。

## [Longshot](https://github.com/jongos/Longshot/tree/8b0412bf84fe7f777c639572fe4655614d515d82) · [MIT](licenses/Longshot.txt)

Jon Gosier，2026。适用于 usability、review、learning。采用首轮尝试与二次诊断、检查操作范围及完成后状态、保留相邻行为等步骤，合并为按任务选择的观察方法。

根据 [longshot-human-centered-ui](https://github.com/jongos/Longshot/blob/8b0412bf84fe7f777c639572fe4655614d515d82/skills/longshot-human-centered-ui/SKILL.md)、[walkthrough-protocol](https://github.com/jongos/Longshot/blob/8b0412bf84fe7f777c639572fe4655614d515d82/skills/longshot-human-centered-ui/references/walkthrough-protocol.md)、[finding-template](https://github.com/jongos/Longshot/blob/8b0412bf84fe7f777c639572fe4655614d515d82/skills/longshot-human-centered-ui/references/finding-template.md)、[prioritization-and-scope](https://github.com/jongos/Longshot/blob/8b0412bf84fe7f777c639572fe4655614d515d82/skills/longshot-human-centered-ui/references/prioritization-and-scope.md) 改编。

## [UX Stranger](https://github.com/BigDaveP/ux-stranger/tree/f65e23fa093ad02dd23d81f3fa579f3fd3404c92) · [MIT](licenses/ux-stranger.txt)

David Pigeon，2026。适用于 usability。改写目标式出题、信息隔离、首屏理解和自报结果与独立核实的比对。去掉模型与浏览器绑定、打分阈值和强制报告。

根据 [ux-stranger](https://github.com/BigDaveP/ux-stranger/blob/f65e23fa093ad02dd23d81f3fa579f3fd3404c92/skills/ux-stranger/SKILL.md)、[writing-tasks](https://github.com/BigDaveP/ux-stranger/blob/f65e23fa093ad02dd23d81f3fa579f3fd3404c92/skills/ux-stranger/references/writing-tasks.md)、[tester-prompt](https://github.com/BigDaveP/ux-stranger/blob/f65e23fa093ad02dd23d81f3fa579f3fd3404c92/skills/ux-stranger/references/tester-prompt.md)、[comprehension](https://github.com/BigDaveP/ux-stranger/blob/f65e23fa093ad02dd23d81f3fa579f3fd3404c92/skills/ux-stranger/references/comprehension.md)、[flag-rules](https://github.com/BigDaveP/ux-stranger/blob/f65e23fa093ad02dd23d81f3fa579f3fd3404c92/skills/ux-stranger/references/flag-rules.md) 改编。
