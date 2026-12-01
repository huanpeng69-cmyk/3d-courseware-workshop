# 3D 课件工坊 · AGENTS.md

本仓库是**面向 Agent 的技能包**，不是一个可运行的应用。你（Agent）读到这里时，按下面的路由走。

## 这个仓库是干什么的

把教材章节或知识点做成**单文件 HTML、双击即开、断网可用**的 3D 交互课件：五面板布局（顶部章节导航 / 左侧步骤 / 中间 3D 舞台 / 右侧实时数据 / 底部时间轴），图层可开关、参数可拖动。

## 触发条件

用户提到下列任一诉求时启用：

- 3D 课件、交互课件、虚拟实验、可旋转教学模型
- 「把这节课做成能拖动的」「让学生自己调参数看变化」
- 指定学科的课件制作（地理/物理/化学/生物/数学/语文/英语/历史/政治/体育/美术/音乐）

## 必须先读的文件（按顺序）

1. `skills/interactive-3d-courseware/SKILL.md` —— **总 skill：工艺规范 + 学科路由，必读**
2. `skills/courseware-<学科>/SKILL.md` —— 对应学科子 skill（学科 → 目录名见下）
3. 按总 skill 的指路，再读 `skills/interactive-3d-courseware/references/` 里的：
   - `visual-quality.md`（三条视觉硬规范的正本与反例）
   - `lab-design.md`（实验型课件的五条硬要求）
   - `acceptance.md`（验收清单与交付说明）
   - `prototypes.md`（四类知识原型）、`model-routing.md`（模型闸门）、`prompt-template.md`

## 学科 → 目录

| 学科 | 目录 | 学科 | 目录 |
|---|---|---|---|
| 地理 | `skills/courseware-geography/` | 历史 | `skills/courseware-history/` |
| 物理 | `skills/courseware-physics/` | 政治 | `skills/courseware-politics/` |
| 化学 | `skills/courseware-chemistry/` | 体育 | `skills/courseware-pe/` |
| 生物 | `skills/courseware-biology/` | 美术 | `skills/courseware-art/` |
| 数学 | `skills/courseware-math/` | 音乐 | `skills/courseware-music/` |
| 语文 | `skills/courseware-chinese/` | 英语 | `skills/courseware-english/` |

用户没说学科时**先问是哪个学科、哪一册哪一章**，不要自己挑一个最像的顶替。

## 不可协商的四条（违反即返工）

1. **两个槽必须人来填**：槽 A「非它不可的交互」、槽 B「教材口径原话」。缺了先问，不许编口径。
2. **模型闸门**：写 3D 代码前，先问用户用哪个强模型写，然后按精确 id 把代码环节路由出去；用户不换会话、不复制粘贴。
3. **三条视觉硬规范**：真实影像贴图（内嵌 data URI）、运动落在时间轴上且可逆（dt 增量）、一个物理量只有一个真相源。没有「这次简单点」的例外。
4. **实验型的观测动作不许替学生做**：按住一个演示按钮就能看到全部结论的，不合格。

## 交付前必跑

```bash
python skills/interactive-3d-courseware/scripts/verify_courseware.py 成品.html --strict
node   skills/interactive-3d-courseware/scripts/smoke_courseware.cjs 成品.html --out ./shots
```

两道都过之后**还要人眼看截图**。机检 PASS ≠ 画面达标。

## 工作约定

- 产物是单文件 HTML：0 CDN、0 外链、three.js 内联为 data URI。
- 截图与控制台日志写到临时目录，不要污染用户项目。
- 交付说明里写清：这节课的边界（辅助教学，不替代讲课）、哪些结论需要老师补充、教材版本依据。
- 不要把「模拟通过」写成「真实链路已验证」。

## 更多

- 项目说明与实拍成品：[`README.md`](README.md)
- 验收口径：[`skills/interactive-3d-courseware/references/acceptance.md`](skills/interactive-3d-courseware/references/acceptance.md)
