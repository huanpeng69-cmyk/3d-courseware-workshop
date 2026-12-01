# 3D 课件工坊

> 把一个教材章节或知识点，做成**单文件 HTML、双击即开、断网可用**的 3D 交互课件。

一套面向 Agent 的**技能包（Agent Skills）**：1 个总 skill 管共享工艺规范并把学科路由出去，12 个学科子 skill 各自带原型、图层、教材红线与验收口径。宿主无关——Claude Code、Codex、Cursor、PI-Desktop 等都能用，见 [安装](#安装)。

[English README](README.en.md) · [AGENTS.md](AGENTS.md) · [总 skill](skills/interactive-3d-courseware/SKILL.md) · [验收清单](skills/interactive-3d-courseware/references/acceptance.md)

---

## 它产出什么

一个 HTML 文件，交付形态固定为**五面板**：

```
┌──────────────────────────── 顶部：章节导航 ────────────────────────────┐
│ 左侧：步骤引导   │        中间：3D 舞台（拖拽旋转/滚轮缩放）      │ 右侧：实时数据面板 │
└──────────────────── 底部：时间轴 + 滑块 + 播放控制 ────────────────────┘
```

- **离线**：three.js 内部化为 data URI，0 CDN、0 外链，断网双击就能讲
- **可交互**：图层开关、时间轴、参数滑块——不是自动播放的动画片
- **教学导向**：结论由学生动手得出，不是点一下「播放」就全部给完

## 实拍成品

下面全是真做出来的课件，用系统 Edge + `playwright-core` 在本机实拍（1440×900，本地静态服务，无外网请求），不是效果图：

| <img src="docs/assets/history-map.png" width="100%" alt="历史 3D 地图课件"> | <img src="docs/assets/chinese-scene.png" width="100%" alt="语文 静夜思 3D 场景"> |
|:--:|:--:|
| **历史 / 地理**：3D 疆域地图，年份轴驱动疆域与标注（展示型）<br>章节导航 + 年份滑块 + 图例三件套 | **语文**：唐诗场景复原，七幕推进（展示型）<br>相机与光照按幕切换，右栏同步讲解与词注 |

| <img src="docs/assets/physics-circuit.png" width="100%" alt="物理 电路课件"> | <img src="docs/assets/tech-rag-lab.png" width="100%" alt="信息技术 RAG 课件"> |
|:--:|:--:|
| **物理**：六种接法共用一套电路参数（实验型）<br>改接法后读数必须仍是 0.30 A——单一真相源 | **信息技术**：RAG 检索增强生成的七步流程（实验型）<br>3D 方块场景 + 步骤条 + 讲解卡 + 伪代码 |

手机 390px 下的同一课件：[`docs/assets/mobile-390.png`](docs/assets/mobile-390.png)——图中标注已重叠，窄屏必须验遮挡，见 [`references/acceptance.md`](skills/interactive-3d-courseware/references/acceptance.md)。

## 为什么不是「让模型画个 3D 动画」

| 普通做法 | 本技能包 |
|---|---|
| 描述画面，产出一个转着好看的动画 | 先定「非它不可的交互」和「教材口径」，画面服从教学 |
| 贴图靠手绘色块 | **硬规范一**：主体表面必须真实影像贴图，内嵌 data URI |
| 动效用瞬移、每帧累加 | **硬规范二**：一切运动落在时间轴上、可逆、dt 增量 |
| 读数一套公式、渲染另一套 | **硬规范三**：一个物理量只有一个真相源，探针断言 |
| 实验课做成「点一下全给你」 | 展示型 / 实验型先分档；实验型的观测动作不许替学生做 |
| 机检过了就说合格 | 机检 + 探针 + **目视截图**，三道都算 |

## 目录结构

```
3d-courseware-workshop/
├── AGENTS.md                      # 给 Codex 等以文件为准的宿主：入口路由
├── skills/
│   ├── interactive-3d-courseware/ # 总 skill（工艺规范 + 学科路由）
│   │   ├── SKILL.md
│   │   ├── references/            # 视觉质量 / 实验设计 / 模型路由 / 验收 / 原型 / 学科模板
│   │   ├── assets/                # 五面板骨架 courseware-skeleton.html、音频探针
│   │   └── scripts/               # 两道机检 + 学科 skill 生成器
│   └── courseware-<学科>/SKILL.md # 12 个学科子 skill
├── docs/assets/                   # 实拍成品截图
└── README.md / README.en.md
```

## 安装

技能包就是「一个目录 + 一份 `SKILL.md`」。把 `skills/` 下的目录放进宿主的 skills 目录即可，目录名保持不变：

```powershell
$skills = '<你的 skills 目录>'   # 见下表
Copy-Item -Recurse .\skills\* $skills
```

| 宿主 | 放哪里 | 怎么触发 |
|---|---|---|
| Claude Code | 项目 `.claude/skills/` 或用户 `~/.claude/skills/` | 按 `description` 自动触发，或 `Skill(skill="courseware-physics")` 点名 |
| Codex（及其他读 `AGENTS.md` 的宿主） | 把本仓库放进工作区即可 | 根目录的 [`AGENTS.md`](AGENTS.md) 会把工作路由到 `skills/.../SKILL.md` |
| Cursor / Copilot / 其他 | 同上，文件为准 | 让 Agent 读 `AGENTS.md` 或直接读 `skills/interactive-3d-courseware/SKILL.md` |
| 任意宿主兜底 | 不用安装 | 直接说「读 `skills/interactive-3d-courseware/SKILL.md`，按它做」 |

## 怎么用

对 Agent 说需求就行，不需要点名 skill：

- 「做一节地球自转与昼夜更替的 3D 课件」
- 「中和滴定与 pH 计算的虚拟实验，器材按人教版」
- 「把《静夜思》做成可旋转的场景，七幕」
- 「立体几何：二面角的平面角，学生自己拖动截面」

总 skill 会先问两件事（**必须人来回答，不许编**）：槽 A「非它不可的交互」、槽 B「教材口径原话」；然后走七步流程，最后跑两道机检 + 目视验收。

## 两道机检 + 一次目视

```bash
python scripts/verify_courseware.py 成品.html --strict      # 静态：结构/五件套/贴图/动效/单一真相源/模块存在性
node   scripts/smoke_courseware.cjs 成品.html --out ./shots # 运行时：控制台零错误 + 画面真画出来 + 控件在位
```

脚本在 `skills/interactive-3d-courseware/scripts/`。`smoke_courseware.cjs` 需要 `playwright-core`：`npm i -g playwright && npx playwright install chromium`，或设 `PW_CORE=<playwright-core 绝对路径>`。

**两道都过仍不等于是画面达标。** 目视那一关不能省——实测有机检 PASS 但 3D 主体明显折面的成品。

## 12 个学科子 skill

| 学科 | 子 skill | 默认档位 | 学科 | 子 skill | 默认档位 |
|---|---|---|---|---|---|
| 地理 | `courseware-geography` | 展示型 | 历史 | `courseware-history` | 时间轴 / 双轨 |
| 物理 | `courseware-physics` | 实验型 | 政治 | `courseware-politics` | 实验型 |
| 化学 | `courseware-chemistry` | 实验型 | 体育 | `courseware-pe` | 动作参数化 |
| 生物 | `courseware-biology` | 实验型 | 美术 | `courseware-art` | 展示型为主 |
| 数学 | `courseware-math` | 数形结合 | 音乐 | `courseware-music` | 音频优先 |
| 语文 | `courseware-chinese` | 命中率最低 | 英语 | `courseware-english` | 允许 2D 主画面 |

## 加第 13 科

在 `scripts/build_subjects.py` 的 `SUBJECTS` 表里加一行，建 `skills/courseware-<key>/SKILL.md`，再跑：

```bash
python scripts/build_subjects.py --init      # 首次生成
python scripts/build_subjects.py             # 只刷新头部，正文保留
```

「共享铁规速记」只有脚本里那一份是真相源，改一次全体重生成——**不要手抄 13 份**。

## 已知边界

- 产出的课件是**教学辅助**，不替代老师讲课与练习；交付说明里必须写清这一点。
- 3D 代码环节走「模型闸门」：先问用户用哪个强模型写代码，再路由出去。弱模型写的 3D 会「能转但不对味」。
- 12 个学科的教材口径（人教/沪教/北师…）需要用户提供，技能不替你选版本。
- 脚本是 Python 3 + Node 18+，两道机检在 Windows PowerShell 与 bash 下都跑过，其他平台未逐条验证。

## License

[MIT](LICENSE) © 2026 huanpeng69-cmyk

## 致谢

感谢 [linux.do](https://linux.do/) 社区佬友们的反馈与鼓励。
