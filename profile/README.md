# Pokémon Battle Simulator

**From a two-week course project to a full-stack, Open-Core turn-based battle simulation platform.**

[![CI](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/actions/workflows/ci.yml/badge.svg)](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/actions/workflows/ci.yml)
[![Docker & CD Verify](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/actions/workflows/docker.yml/badge.svg)](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/actions/workflows/docker.yml)
[![GitHub Pages](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/actions/workflows/pages.yml/badge.svg)](https://pokemon-battle-sim-dev.github.io/pokemon-battle-sim/)
[![License](https://img.shields.io/badge/License-PolyForm_Noncommercial_1.0.0-blue.svg)](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/blob/main/LICENSE)

Independently evolved and maintained by **Yichen Wu**.

[Live Showcase (GitHub Pages)](https://pokemon-battle-sim-dev.github.io/pokemon-battle-sim/) ·
[Open-Core Showcase](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/blob/main/OPEN_CORE.md) ·
[Releases (`v1.0.2`)](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/releases/tag/v1.0.2) ·
[Architecture](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/blob/main/ARCHITECTURE.md)

---

## Story

What started as a **two-week course project** (a single-file Python/Streamlit prototype) grew through continuous engineering refactoring into a full-stack battle simulation platform with:

- A **modular, UI-agnostic Python rule engine** (7 acyclic subsystems, 937 moves cataloged, **1,025 National Dex species**)
- A **browser-first TypeScript local engine** locked to Python via shared parity vectors (`parity_vectors.json`), with IndexedDB caching, 4,100 local assets, & Service Worker offline support
- A **FastAPI contract layer** with per-battle concurrency isolation, SQLite+JWT Trainer Accounts, and deterministic `BattleEvent` streaming
- **Multi-tier tactical AI + PUCT Move & Switch MCTS Coach** (calibrated sigmoid win-rate deltas ranking both moves and reserve switches)
- **Rich Competitive & Casual Modes (v1.0.2+)**: endless **Battle Tower** (Floor-1 team lock, Home progress badge, floor settlement persistence & battle-summary history), **Champion Challenge** (5 League Champions), **Daily Challenge**, **Daily Mimic Puzzle**, **PvP invite-code lobbies**, **Online PvE** squad-size parity, **Pokémon Pool**, **Tier List Lab**, **Forum & Meta**, **Quiz**, **PokéPuzzle**, **Type Chart**, and **Damage Calc**
- **Automated Release Factory & Transfer Speed**: pytest, Vitest (`1,042+` tests across 92 files), ESLint, Playwright E2E, Docker `cd-verify`, green-PR auto-merge, post-merge `main` CI dispatch, nginx + FastAPI `gzip` compression (`-86.6%` on `catalog.json`), pre-release effective SLOC tracking, single-image monolith, and single-node **K3s + Public Deployment Plan**

---

## Product Preview

### Overview & Live Telemetry

<p align="center">
  <img src="https://raw.githubusercontent.com/pokemon-battle-sim-dev/pokemon-battle-sim/main/docs/assets/screenshot-landing.png?v=v102" alt="Landing overview and live telemetry" width="100%">
</p>

| Team Builder (Pre-Battle AI Picker) | Interactive 1,025-Species Pokédex |
|---|---|
| <img src="https://raw.githubusercontent.com/pokemon-battle-sim-dev/pokemon-battle-sim/main/docs/assets/screenshot-team-builder.png?v=v102" alt="Team Builder with pre-battle AI picker and 100/100 coverage matrix" width="100%"> | <img src="https://raw.githubusercontent.com/pokemon-battle-sim-dev/pokemon-battle-sim/main/docs/assets/screenshot-pokedex.png?v=v102" alt="Interactive 1025-species National Pokédex" width="100%"> |

### Unified Zero-Scroll Battle Arena — Desktop & Mobile

<table>
  <tr>
    <th align="center" width="76%">Desktop Arena (1280×720 · Zero Scroll · MCTS Coach)</th>
    <th align="center" width="24%">Mobile Arena (390×844)</th>
  </tr>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/pokemon-battle-sim-dev/pokemon-battle-sim/main/docs/assets/screenshot-battle.png?v=v102" alt="Redesigned zero-scroll desktop battle arena with MCTS Coach" width="100%"></td>
    <td align="center"><img src="https://raw.githubusercontent.com/pokemon-battle-sim-dev/pokemon-battle-sim/main/docs/assets/screenshot-battle-mobile.png?v=v102" alt="Dedicated zero-scroll mobile battle arena" width="100%"></td>
  </tr>
</table>

### Post-Battle Summary & Full Combat Record

<p align="center">
  <img src="https://raw.githubusercontent.com/pokemon-battle-sim-dev/pokemon-battle-sim/main/docs/assets/screenshot-battle-summary.png?v=v102" alt="Post-battle summary screen showing per-Pokémon damage stats, MVP badge, and filterable battle log" width="100%">
</p>

### Champion Challenge, Pokémon Pool & Tier List Lab

<p align="center">
  <img src="https://raw.githubusercontent.com/pokemon-battle-sim-dev/pokemon-battle-sim/main/docs/assets/screenshot-champion.png?v=v102b" alt="Champion Challenge gauntlet featuring five League Champions" width="100%">
</p>

| Grouped Pokémon Pool | Interactive Tier List Lab |
|---|---|
| <img src="https://raw.githubusercontent.com/pokemon-battle-sim-dev/pokemon-battle-sim/main/docs/assets/screenshot-pool.png?v=v102b" alt="Grouped Pokémon Pool management" width="100%"> | <img src="https://raw.githubusercontent.com/pokemon-battle-sim-dev/pokemon-battle-sim/main/docs/assets/screenshot-tierlist.png?v=v102b" alt="Interactive Tier List Lab" width="100%"> |

---

## Engineering Highlights

| Pillar | What It Demonstrates |
|---|---|
| **Battle Engine Architecture** | Strict layered DAG (`src/` → `src/session/` → `src/server/` → legacy `src/ui/`). Refactored a 3,153-line monolith into 7 focused modules while keeping test patch hooks compatible. |
| **Dual Runtime & Offline-First** | Online React client replays authoritative server `BattleEvent` streams; local mode bundles a `1,025`-species National Dex catalog (`-86.6%` gzip) + `4,100` preloaded assets in IndexedDB & Service Worker so disconnecting only affects online battles. |
| **Tactical AI & MCTS Coach** | 5 AI tiers (`easy` / `normal` / `hard` / `expert` / `mcts`) selected **before battle**, plus a calibrated sigmoid PUCT Coach Mode ranking **both moves and reserve switches** (including forced switches). |
| **Modes, Tower & PvP (v1.0.2)** | Bilingual (EN/ZH) Neon Sticker UI, endless **Battle Tower** with Home progress & summary history, **Champion Challenge** (5 Champions), **Daily Mimic Puzzle**, **PvP invite-code lobbies**, **Pokémon Pool**, **Forum & Meta**, Daily Challenge, Quiz, PokéPuzzle, Damage Calc, Tier List, continuous Lv.1–100 stat scaling, scrollable live feed, and color-coded summary logs. |
| **Release Factory & Verification** | GitHub Actions runs pytest, ESLint, TypeScript build, Vitest (`1,040+`), Playwright E2E, Docker `cd-verify`, **green-PR auto-merge**, **post-merge `main` CI dispatch**, and **pre-release effective SLOC tracking**. Daily deploys use Docker Compose / monolith; `deploy/k8s/` showcases K3s & Helm. |

---

## Documentation

- [Showcase Site](https://pokemon-battle-sim-dev.github.io/pokemon-battle-sim/)
- [Project README](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim)
- [Architecture](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/blob/main/ARCHITECTURE.md)
- [API Contract](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/blob/main/docs/api/API_CONTRACT.md)
- [Deployment](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/blob/main/DEPLOYMENT.md) · [Public Deployment Plan](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/blob/main/docs/public-deployment-plan.md) · [K3s / Helm Demo](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/blob/main/deploy/k8s/README.md)
- [Changelog](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/blob/main/CHANGELOG.md) · [Third-party notices](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/blob/main/THIRD_PARTY_NOTICES.md)

---

## License & Credits

**Open-Core portfolio**: releases `<= v1.0.2` remain Apache License 2.0 (irrevocable); commits and releases after `v1.0.2` are licensed under [PolyForm Noncommercial License 1.0.0](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/blob/main/LICENSE).
Pokémon and all related names, sprites, and trademarks belong to Nintendo, Game Freak, and The Pokémon Company. Non-commercial fan project.

<details>
<summary>中文 / 简体中文</summary>

# Pokémon Battle Simulator（宝可梦对战模拟器）

**从两周课程项目出发，持续演进的全栈回合制对战模拟平台。**

项目由 **Yichen Wu** 独立演进维护，围绕可复用的 Python 规则引擎、FastAPI 契约层、React + TypeScript 浏览器端本地运行时、多档 AI 与 MCTS 教学助手，以及完整的 CI/CD 与 Docker / Monolith / K3s(Helm) 部署体系构建。

- **在线展示站**：[GitHub Pages Showcase](https://pokemon-battle-sim-dev.github.io/pokemon-battle-sim/)
- **主仓库**：[pokemon-battle-sim](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim)
- **架构亮点**：引擎拆解为 7 个无循环依赖模块；收录 937 个招式；前端支持离线预加载、IndexedDB + Service Worker；提供玩家/对手双队伍拖拽构筑、实时属性覆盖评分、一屏免滚动战斗界面；AI 涵盖 `easy` / `normal` / `hard` / `expert` / `mcts` 五档并支持教学模式实时胜率提示。
- **工程质量**：`61,566+` 有效 SLOC；pytest + Vitest（`1,042+`）+ Docker `cd-verify` 冒烟校验 + 全绿 PR 自动合并 + 合并后 `main` 二次 CI + 发版前代码量统计 + 仅正式版触发的单镜像/部署流程；提供 4 步向导、独立队伍仓库悬停预览卡片、GitHub 风格训练家主页与积分头衔、Sigmoid 高灵敏度 PUCT 招式+换人双推荐教练模式、冠军挑战、每日百变怪谜题、宝可梦池及双方 MVP 结算。

</details>
