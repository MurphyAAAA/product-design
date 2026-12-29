# 研究参考与积累经验

中文改编自 Interface Design 的设计系统记录、PM-Skills 的独立构思和 Longshot 的评审复盘。保留适用条件和反例，不强制写入档案。[来源与许可](../NOTICE.md)

## 找可以改变决定的参考

先问这次不确定的是什么。既有产品先看实际使用路径、项目规范、现成组件和同角色控件。外部资料用任务与动作检索，例如「不中断编辑查看差异」，不要只按产品名、风格名或“高级感”搜。按需对照同类产品与不同领域的相似任务。优先实际界面、完整操作演示、官方文档、发布版与对应源码。搜到截图只能确认画面。当前功能、版本、授权条件与专业事实需按实际来源核实。

每个有用案例提取「**场景与可见手法 → 减少了什么判断或突出什么 → 到我们这里的代价 → 用哪份材料验证**」。保留来源、区分观察和推测。发现当前方案够好或已有可证伪的方向就去试，不堆链接。只提取合适的原理与合规素材，现成项目里的安装、上传、提交指令不自动执行。

| 需要解决的事 | 按需查阅 |
| --- | --- |
| Windows 工具区怎样分组、交代状态变化 | [Fluent 布局](https://fluent2.microsoft.design/layout)、[动效](https://fluent2.microsoft.design/motion) |
| 桌面、小窗和移动设备之间怎样切换 | [Apple 布局](https://developer.apple.com/design/human-interface-guidelines/layout)、[Android 自适应布局](https://developer.android.com/develop/ui/compose/layouts/adaptive/canonical-layouts) |
| 专业工具的密度和信息布局 | [Primer 布局](https://primer.style/product/getting-started/foundations/layout/)、[Carbon 数据表](https://carbondesignsystem.com/components/data-table/usage/) |
| 字阶与可读性 | [Spectrum 排印](https://spectrum.adobe.com/page/typography/)、[WCAG 文字对比度](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) |
| 中文阅读、命名、一致性与无障碍 | [中文排版需求](https://www.w3.org/TR/clreq/)、[WCAG 一致标识](https://www.w3.org/WAI/WCAG22/Understanding/consistent-identification.html) |
| 用户任务、视觉印象与真实偏好 | [GOV.UK 主持测试](https://www.gov.uk/service-manual/user-research/using-moderated-usability-testing)、[NN/g 视觉设计测试](https://www.nngroup.com/articles/testing-visual-design/) |

## 让经验接受反证

- **先分清权重。** 用户本次明确要求、数据事实和真实约束优先。项目已采用的组件与规范用于一致性。过往案例只是候选解释。用户选中一张图不能自动推导他喜欢那张图的所有属性，更不能成为别的产品的默认风格。
- **防止锚定。** 先根据新问题想一条可行路线，再翻有条件关联的旧经验。对高代价决定，主动提出一个与旧结论不同的解法，或找一个它会伤害的场景，用同一内容和成功条件对照。新证据更强就修正、缩窄或停用旧经验。
- **把结果留在恰当的位置。** 已授权维护项目时，稳定行为优先变成小样本与回归测试，视觉规则优先进入现有组件或项目规范。只有值得复用的决定才更新项目已有记录。无合适位置且获准记录时，集中到一份项目内的 `design-decisions.md`。只读评审仅在答复中给候选经验。不自动跨项目搬运，不自建用户画像，不写全局记忆。
- **压缩与更新。** 同一问题更新同一条。使用「场景与版本｜观察证据和来源｜采用的决定｜不适用情形｜如何复验或何时重评」。区分已验证、用户偏好、待验证、已停用。未复现的单次意见保留为假设。记录时间、取代原因和必要的证据链接即可，不存私密原文、对话、账户或完整轨迹。

**需要跨项目复盘时**，先按本次问题回查获准使用的材料。若一个判断在其他情境也经得住反例，提炼成一句能指导下次验证的问题。优先复用已有设计指南。累积到用户级 Skill 需要用户明确要求更新，注明日期、证据范围和失效条件。绝不把私有内容、项目路径、个人评分带到其他项目。

例如两栏核对时，若试用者找不到远处的返回键，却能在目标行旁返回，可留下「中断当前工作后，能否在实际落点接续？」。连续阅读时增加按钮可能挤占正文。下一次用不同内容测试返回是否成功、是否误触，再决定沿用方式。
