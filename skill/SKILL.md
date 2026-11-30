---
name: artifact-template-reasoningbank-research-slides
description: "Create business presentations, company training, humanities/history/art/literature talks, and academic research slides. Use for slide-making requests or Presentation Ready Slide Maker, including its former Academic Research Slides and ReasoningBank/RPT/GFT names. Ask the use case and route to the matching narrative and visual style. Not for writing manuscripts or building websites."
---

# Presentation Ready Slide Maker

按用途选择讲法与视觉模板，共用内容和可读性底线。这是轻量场景路由，不是训练或调用新的MoE模型。**用户最新明确要求优先；旧参考不恢复已被替换的规则。**

## 工作流程

1. **先问场景。** 用途尚未明确时，集中问“这次用于什么场景、给谁看、讲多久？”提供商业／培训、文史艺术、学术研究三个建议方向，接受自由描述或混合用途。已经明确的场景、听众和时间不重复问。材料是paper不代表一定做学术报告。
2. **选择主分支。** 按 [场景路由](references/scenario-router.md) 选一个主分支，只加载本次需要的专门规则。可借用另一分支的表达手法，整稿仍保持一致的主风格；不用商业、艺术、学术三套版式拼盘。
3. **选内容与图形。** 读取已有材料，补必要缺项。围绕听众需要理解、记住或能做什么组织主线，按 [图型策略](references/image-playbook.md) 选原图、真实作品、场景插画、教学图或核验数据图表。按 [时长](references/duration-planning.md) 取舍，不靠缩字塞满。
4. **两轮修订后交付。** 先 [检查内容](references/content-review.md)，再 [逐页看实际画面并修排版](references/typography-review.md)。改完重渲染、复看，备注、转场、备份与时长同步。用户只要分析或sketch时不生成幻灯片。

## 场景分工

| 主场景 | 重点 | 专门规则 |
|---|---|---|
| 商业／公司培训 | 决策、建议、操作、案例与练习；匹配企业或职业化模板 | [商业与培训](references/business-training.md) |
| 文史／艺术／文学 | 图片、作品、史料、空间与叙事；少字、少表格，原文重要时用大字短摘录 | [文史艺术](references/humanities-arts.md) |
| 学术研究 | 问题、难点、机制、受控证据与下一步；可选RPT/GFT或指定研究模板 | [学术研究](references/academic-research.md) |

## 所有场景共用的底线

- **不用小字，不加副标题或小标题。** 一页一个主标题，加大图或少量大字内容；不放kicker、eyebrow、卡片式小标题、装饰性标签和小字脚注。封面也不另加一行副标题。图内必要的轴、节点名称、日期或术语是内容，必须同样清楚可读，不能用“标签”名义恢复小字。
- **放不下就取舍或拆页。** 不自动缩字。关键比较、假设身份和限制融入主标题或大字正文；完整来源、长解释与密集原表进备注或独立附件。备份页也不能成为小字仓库。
- **风格按场景选。** 本次提供的真实模板优先，但其中的小字和副标题也要按以上底线适配。没有模板时按该分支的视觉规范复建，不冒称官方模板或原件。RPT/GFT只作为学术分支默认，不套到商业或艺术报告上。
- **事实与示意分清。** 真实作品／史料、忠实改绘、教学假设、实测、商业预测和未来计划各自可追溯。必要身份标记用可读的大字；不编造数字、引文、事件、实验或真实记录。

[视觉规范](references/visual-system.md) 统一大字与留白；姓名、公司／学校／institution、模板、配色是 [内容确定后的可选配置](references/personalization.md)，已知设置直接用。制作与检查遵循用户环境和授权，不由skill增加资源或API权限。

用 [Presentations](plugin://presentations@openai-primary-runtime) 的实际制作与交付流程。包内PPTX、PDF和页例是历史ReasoningBank学术档案，不是商业或文史艺术模板，也不覆盖当前可读性规则；查原稿时才读 [索引](references/reference-map.md)。
