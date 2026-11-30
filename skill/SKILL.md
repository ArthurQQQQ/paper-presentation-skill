---
name: artifact-template-reasoningbank-research-slides
description: "Create academic paper talks, research proposals and advisor updates with question-led storytelling and visual explanations. Use for paper-to-slides requests, Academic Research Slides, the approved RPT/GFT or ReasoningBank styles, or $artifact-template-reasoningbank-research-slides. Not for writing a manuscript."
---

# Academic Research Slides

把论文变成听众能跟上的报告：先让任务和困难可见，再解释机制，让实验回答开场问题。**用户最新明确要求优先；旧稿、旧提示和历史页例不恢复已被替换的规则。**

## 主流程

1. **论文与时长。** 只补缺失的论文、演讲和Q&A时间。若用户只要评估或sketch，就只分析，不生成幻灯片。
2. **确定本次主线。** 从材料推断是论文报告还是proposal／研究更新，简述贯穿问题、内容取舍和预计时间，然后制作。按 [内容与模式](references/paper-to-talk.md) 和 [时长](references/duration-planning.md) 调整深度。
3. **让同一案例走完。** 通常沿“具体场景 → 可见任务／目标 → 为什么难 → 方法怎样解决 → 对照证据 → 结论或下一步”推进。按依赖合并或拆页，不强制每篇都有同样章节。对象、符号和颜色跨页稳定；方法按输入、操作、输出逐步展开。
4. **按关系选图。** 场景可用生成插画；数学、机制和实验对照可用可编辑教学图；原图适合时直接用；结果可按已核对数据重排图表。见 [图型与生成](references/image-playbook.md)、[机制与案例](references/diagram.md)、[实验证据](references/experiment-figures.md)。
5. **完成两轮修订。** 先 [复核内容和讲述](references/content-review.md)，再 [逐页看实际渲染并修字号排版](references/typography-review.md)。改完重渲染、复看；同步备注、转场、备份页号和时长。

## 表达与来源

- 每页回答一个主要问题。标题说清主旨，图表承担关系和证据，备注负责详细解释、读图顺序与完整来源。
- 用可见反例或小算例解释抽象困难；用图说明实验固定什么、改变什么、比较什么。不要把本该看见的机制全藏进备注。
- 区分论文事实、忠实改绘、教学假设、实测结果和拟议实验。示例身份在画面可见；数据、误差范围与比较条件可追溯，不编造实录、分数或结论。
- 是否扩成general topic由目的、理解依赖、来源和时间决定；不默认扩大成领域综述。Proposal把已完成证据、缺口与下一项可检验实验分开。

## 风格与可选配置

本次明确选定的参考优先。未另选时采用新认可的 **RPT/GFT浅色教学风格**：大图、清楚的字级、轻量章节导航和蓝／青重点，详见 [视觉规范](references/visual-system.md)。ReasoningBank极简仍可明确选择，讲述逻辑不绑定某套模板。

保留的 `assets/reference.pptx`、PDF和页例是原ReasoningBank档案，**不是RPT/GFT原件**。有本次模板时复用实际源；仅有RPT规范时按规范复建可编辑版式，并如实区分复建与原件。机构、导航、页码、字体和画幅按本次参考配置，不盲套旧稿。

姓名、学校／institution、自定义模板、字号和自动配色是内容确定后的可选配置，见 [个性化](references/personalization.md)。已有设置直接沿用适用项，缺项集中补问，正文继续；不把机构信息变成开工门槛。

## 交付门槛

听众能认出任务、跟上一个完整机制路径，并判断证据支持到哪里；完成内容和最终逐页视觉修订，实际修复发现的问题。关键限定和图内标签可读，讲者备注与最终画面一致。预计时长不冒充实讲；没有检查到的部分如实说明。制作与检查遵循用户现行环境和授权，不由skill增加资源或API权限。

用 [Presentations](plugin://presentations@openai-primary-runtime) 制作并按其流程交付。历史分析仅在查阅原稿时读 [原稿索引](references/reference-map.md)，不作为新的默认指令。
