# Changelog

## [1.0.0] - 2026-12-01

首个开源版本：把内部迭代的「3D 交互课件工坊」整理成**宿主无关的 Agent Skills 包**（此前是某个桌面 Agent 的插件形态，版本 0.9.0）。

### Added

- `AGENTS.md`：给 Codex / Cursor 等以文件为准的宿主做入口路由——按学科指向 `skills/courseware-<学科>/SKILL.md`，并复述四条不可协商的规则与交付前必跑的两道机检。
- `README.md` / `README.en.md`：产出形态、实拍成品、与「让模型画个动画」的区别、多宿主安装表、12 学科一览、加第 13 科的做法、已知边界。
- `docs/assets/`：5 张真实成品截图（历史地图 / 语文场景 / 物理电路 / RAG 实验 / 390px 窄屏），附拍摄参数说明。

### Changed

- **目录结构改为 Agent Skills 惯例**：`skills/<name>/SKILL.md`。总 skill 与 `references/`、`assets/`、`scripts/` 一起收进 `skills/interactive-3d-courseware/`，12 个学科子 skill 平铺在 `skills/` 下。
- **去掉插件清单** `manifest.json`（原为桌面 Agent 的插件注册用），安装方式改为「把 `skills/` 下的目录放进宿主 skills 目录」。
- **12 个学科子 skill 的母 skill 引用**从宿主机绝对路径改为相对路径 `../interactive-3d-courseware/`；`build_subjects.py` 里的生成模板同步修改。
- **模型闸门与模型路由文档改为宿主无关**：环境变量读取改为「宿主若提供就读，读不到就问用户」；宿主模型清单的获取改为「CLI 帮助 → 配置文件 → 问用户」，原有 id 表保留为格式示例并标注不可直接使用。
- **脚本依赖探测**：`smoke_courseware.cjs` 的 node 运行时探测从单一宿主目录改为 `runtimeRoots` 列表（宿主内置 / nvm / mise）；`build_subjects.py` 的路径推导改为从 `skills/` 反推仓库根，支持新的目录层级。
- `edulab` 相关章节改为「可选的外部计算内核技能包」，不再假设它已安装。

### Notes

- 技能 id 仍为 `interactive-3d-courseware`（学科子 skill 的 `parent` 字段与生成脚本都依赖它）；项目对外名称是「3D 课件工坊 / 3D Courseware Workshop」。
- 两条机检脚本未在本次发布中重跑（仓库内没有成品 HTML）；脚本改动仅限路径与依赖探测，已做 Python/Node 语法校验。
