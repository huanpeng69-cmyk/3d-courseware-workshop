# 3D Courseware Workshop

> Turn one textbook chapter or concept into a **single-file, offline, double-click-to-open 3D interactive courseware HTML**.

An **Agent Skills package**: one hub skill owns the shared craft rules and routes by subject, twelve subject sub-skills each carry their own prototypes, layer trees, textbook red lines and acceptance criteria. Host-agnostic — works with Claude Code, Codex, Cursor, PI-Desktop and anything else that can read files. See [Install](#install).

[中文说明](README.md) · [AGENTS.md](AGENTS.md) · [Hub skill](skills/interactive-3d-courseware/SKILL.md)

---

## What it produces

One HTML file, always the same **five-panel** shell:

```
┌──────────────────────── chapter navigation (top) ────────────────────────┐
│ steps (left) │          3D stage: drag / rotate / zoom          │ live data (right) │
└───────────────── timeline + sliders + playback (bottom) ─────────────────┘
```

- **Offline**: three.js inlined as a data URI — 0 CDN, 0 external links, opens by double-click with no network
- **Interactive**: layer toggles, timeline, parameter sliders — not an autoplaying animation
- **Teaching-first**: conclusions come from what the student operates, not from one "play" button

## Real output

Both rows below are real courseware, captured locally with system Edge + `playwright-core` (1440×900, local static server, no external requests) — not mockups:

| <img src="docs/assets/history-map.png" width="100%" alt="history 3D map courseware"> | <img src="docs/assets/chinese-scene.png" width="100%" alt="Chinese poem 3D scene"> |
|:--:|:--:|
| **History / Geography**: 3D territory map driven by a year axis (explainer) | **Chinese**: Tang-poem scene rebuild in seven scenes (explainer) |

| <img src="docs/assets/physics-circuit.png" width="100%" alt="physics circuit courseware"> | <img src="docs/assets/tech-rag-lab.png" width="100%" alt="RAG lab courseware"> |
|:--:|:--:|
| **Physics**: six wirings sharing one physics model (lab) — the reading must still be 0.30 A after switching | **IT / CS**: RAG pipeline in seven steps (lab) — 3D blocks + step strip + explanation card |

Same courseware at 390px: [`docs/assets/mobile-390.png`](docs/assets/mobile-390.png) — labels overlap there, which is exactly why narrow screens must be checked visually.

## Why this is not "ask a model to draw a 3D animation"

| The usual way | This skill pack |
|---|---|
| Describe the picture → get a pretty spinning animation | Fix the one indispensable interaction and the textbook wording first; visuals serve teaching |
| Hand-drawn colour blocks as textures | **Hard rule 1**: real imagery textures, inlined as data URIs |
| Teleporting transitions, per-frame accumulation | **Hard rule 2**: all motion on a time axis, reversible, dt-based |
| Readings from one formula, rendering from another | **Hard rule 3**: one source of truth per quantity, asserted by probes |
| Lab chapters that reveal everything with one click | Explainer vs lab decided first; a lab must leave the observation to the student |
| "Machine checks passed, so we're done" | Machine checks + probes + **eyeball on screenshots** |

## Layout

```
3d-courseware-workshop/
├── AGENTS.md                      # entry router for file-based hosts (Codex, Cursor, …)
├── skills/
│   ├── interactive-3d-courseware/ # hub skill: craft rules + subject routing
│   │   ├── SKILL.md
│   │   ├── references/            # visual quality / lab design / model routing / acceptance / prototypes
│   │   ├── assets/                # five-panel skeleton, audio probe
│   │   └── scripts/               # two machine checks + subject-skill generator
│   └── courseware-<subject>/SKILL.md   # 12 subject sub-skills
├── docs/assets/                   # real captures
└── README.md / README.en.md
```

## Install

A skill is just a folder with a `SKILL.md`. Copy the folders under `skills/` into your host's skills directory, keeping the names:

```powershell
$skills = '<your skills dir>'   # see the table below
Copy-Item -Recurse .\skills\* $skills
```

| Host | Where | How it triggers |
|---|---|---|
| Claude Code | project `.claude/skills/` or user `~/.claude/skills/` | by `description`, or `Skill(skill="courseware-physics")` |
| Codex (and other `AGENTS.md` hosts) | keep this repo in the workspace | root [`AGENTS.md`](AGENTS.md) routes to `skills/.../SKILL.md` |
| Cursor / Copilot / others | same, files first | ask the agent to read `AGENTS.md`, or the hub `SKILL.md` directly |
| Any host, zero install | none | "read `skills/interactive-3d-courseware/SKILL.md` and follow it" |

## Usage

Just state the need; no skill name required:

- "Make a 3D courseware for Earth's rotation and day/night"
- "A titration pH virtual lab, apparatus per the PEP textbook"
- "Rebuild the scene of *Quiet Night Thought* as a rotatable seven-scene piece"
- "Solid geometry: let students drag the cross-section to see the dihedral angle"

The hub skill asks two questions first (**answered by a human, never invented**): slot A — the one indispensable interaction; slot B — the exact textbook wording. Then it runs the seven-step workflow and finishes with two machine checks plus a visual acceptance pass.

## Two machine checks + one eyeball pass

```bash
python skills/interactive-3d-courseware/scripts/verify_courseware.py out.html --strict   # static
node   skills/interactive-3d-courseware/scripts/smoke_courseware.cjs out.html --out ./shots  # runtime
```

`smoke_courseware.cjs` needs `playwright-core`: `npm i -g playwright && npx playwright install chromium`, or set `PW_CORE=<abs path>`.

**Passing both still does not mean the visuals are good.** This skill has seen machine-check-PASS output with visibly faceted 3D bodies.

## Twelve subjects

`courseware-geography / physics / chemistry / biology / math / chinese / english / history / politics / pe / art / music`

Explainer-leaning: geography, Chinese, art. Lab-leaning: physics, chemistry, biology, politics. Special: math (numeric-figurative), history (timeline / dual track), PE (parametric motion), music (audio-first, 2D main canvas allowed).

## Adding a 13th subject

Add a row to `SUBJECTS` in `scripts/build_subjects.py`, create `skills/courseware-<key>/SKILL.md`, then run `python scripts/build_subjects.py --init`. The shared rules live in exactly one place in that script — regenerate instead of hand-copying.

## Known limits

- The output is a **teaching aid**, not a replacement for a teacher or practice; the handoff note must say so.
- The 3D code step goes through a **model gate**: the user picks a strong model first, then the code is routed to it.
- Textbook wording (which edition, which chapter) comes from the user; the skill never invents it.
- Scripts need Python 3 + Node 18+; both checks were run on Windows PowerShell and bash, other platforms are unverified.

## License

[MIT](LICENSE) © 2026 huanpeng69-cmyk

## Acknowledgements

Thanks to the folks at [linux.do](https://linux.do/) for the feedback and encouragement.
