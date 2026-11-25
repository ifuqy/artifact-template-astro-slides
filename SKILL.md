---
name: artifact-template-astro-slides
description: "Create a presentation using the Astro Slides 天体物理文献汇报 template and its retained reference file. Use when the user selects this template, names Astro Slides 天体物理文献汇报, or explicitly invokes $artifact-template-astro-slides. 沿用白底、蓝色细线、论文原图和可编辑彩色标注的学术 PPT 风格。用于天体物理、射电天文和其他图表主导的中文文献汇报。"
---

# Astro Slides 天体物理文献汇报

Create a presentation from this template. Keep the reference file unchanged.

## Workflow

1. Read `artifact-template.json` and resolve its paths relative to this skill directory.
2. Load [@presentations](plugin://presentations@openai-primary-runtime) and invoke its reference/template workflow with the retained file.
3. Treat the user's prompt and available sources as the content input. Do not invent facts merely to fill a template slot.
4. Clone or import the reference instead of replacing its visual system with generic defaults.
5. Render and verify the finished presentation, then return the final artifact.

## Fidelity

Preserve source slides, layouts, masters, typography, geometry, images, charts, tables, and recurring slide chrome.

User instructions control requested content and explicit deviations. The retained reference controls layout and formatting where the user has not requested a change.


## 版式与层级

- 用 16:9 白底。以 1280 × 720 的参考尺寸计，正文左、右至少留约 30 px。页眉与页脚用细蓝线贯穿内容区，可分别参考 y=42 与 y=680。页眉左侧放简短汇报主题，右侧放当页主题或波段标签。页脚左侧列当页图源，右下用小号蓝字标页码。
- 用 Microsoft YaHei（微软雅黑）排中文，用 Bahnschrift 排英文标题、数字和短标签。以参考尺寸计，主标题约 44–54 px，定义或导语约 24 px，分区标题约 27–28 px。醒目数字可用约 60–67 px，旁边就近注明它的含义、样本或单位。页脚约 15–16 px。
- 每页用一个明确的科学问题或结论组织内容。主标题下可用一句话交代定义或观察结果。让论文图占据正文的主要空间，文字贴近它解释的图。内容适合两组证据时，参考左窄右宽双栏。单张关键图可放大居中，时间线可横贯正文，比较页可用并排对齐的图。延续页眉、标题层级和页脚，随图的形状调整正文布局。
- 使用少量原生 PowerPoint 元素做标题、页眉页脚、数字、图注和箭头。用留白与对齐划分区域，避免圆角卡片、大面积底色、阴影和无实际含义的图标。

## 配色与论文图

| 元素 | 参考色 | 用法 |
| --- | --- | --- |
| 底色 | `#FFFFFF` | 全页白底 |
| 学术蓝 | `#35588D` | 标题、分区标题、细线、页码 |
| 深墨蓝 | `#1E304A` | 正文和定义 |
| 灰蓝 | `#59687A` | 页脚图源 |
| 青绿 | `#167F76` | 整体趋势或连续谱形状 |
| 珊瑚红 | `#BA4F45` | 核心数字、发射线或主要观测结果 |
| 紫色 | `#784A90` | 吸收、跃变或另一组独立特征 |

- 优先采用有出处的论文原图。裁切只取相关面板并保留它的坐标轴、单位、刻度、必要图例和原曲线颜色。使用全图及局部面板时，分别保持原来的纵横比。需要可读性时放大证据图或减少面板数量。
- 彩色箭头与短标签分别保留为可编辑对象。一种强调色对应一组特征，箭头尖端指向实际证据的位置。优先将标签放在图外留白，避免遮住刻度、图例、数据和误差棒。波长轴涉及观测系与静止系时保留原图的标法。涉及归一化、纵向偏移、拟合或多条数据曲线时，用简短图注或讲者备注说明图例的含义，避免把原图配色解释为幻灯片注释配色。
- 正文默认用中文，保留 Little Red Dots、LoTSS、VLASS 等标准英文名称与符号。页脚用“作者 et al. 年份, Fig. 编号”标出图源，讲者备注可补充 DOI 或原文链接和相关限定条件。LRD 图像、源名、数字和论文结论属于参考示例，制作新页时使用当前任务的内容。
- 渲染后按放映尺寸检查中文、坐标和图例能否读清，箭头是否准确，页面有无重叠或截断，图源是否对应。确认能在 PPT 中单独编辑版式文本和标注。
