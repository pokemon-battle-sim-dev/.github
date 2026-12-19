# Pokémon Battle Simulator

**From a two-week course project to a full-stack, open-source turn-based battle simulation platform.**

[![CI](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/actions/workflows/ci.yml/badge.svg)](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/actions/workflows/ci.yml)
[![Docker & CD Verify](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/actions/workflows/docker.yml/badge.svg)](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/actions/workflows/docker.yml)
[![GitHub Pages](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/actions/workflows/pages.yml/badge.svg)](https://pokemon-battle-sim-dev.github.io/pokemon-battle-sim/)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/blob/main/LICENSE)

Independently evolved and maintained by **Yichen Wu**.

[Live Showcase (GitHub Pages)](https://pokemon-battle-sim-dev.github.io/pokemon-battle-sim/) ·
[Main Repository](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim) ·
[Releases](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/releases) ·
[Architecture](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/blob/main/ARCHITECTURE.md)

---

## Story

What started as a **two-week course project** (a single-file Python/Streamlit prototype) grew through continuous engineering refactoring into a full-stack battle simulation platform with:

- A **modular, UI-agnostic Python rule engine** (7 acyclic subsystems, 937 moves cataloged)
- A **browser-first TypeScript local engine** with IndexedDB catalog caching & Service Worker offline support
- A **FastAPI contract layer** with per-battle concurrency isolation and deterministic `BattleEvent` streaming
- **Multi-tier tactical AI + MCTS Coach Mode** (real-time win-rate estimation & per-move delta guidance)
- **Automated CI/CD & cloud-native packaging** (pytest, Vitest, Docker Compose `cd-verify`, release-only `cd-deploy`, single-image monolith, and K3s/Helm reference manifests)

---

## Product Preview

| Overview | Team Builder | Battle Arena | Pokédex |
|---|---|---|---|
| ![Landing](https://raw.githubusercontent.com/pokemon-battle-sim-dev/pokemon-battle-sim/main/docs/assets/screenshot-landing.png) | ![Team Builder](https://raw.githubusercontent.com/pokemon-battle-sim-dev/pokemon-battle-sim/main/docs/assets/screenshot-team-builder.png) | ![Battle Arena](https://raw.githubusercontent.com/pokemon-battle-sim-dev/pokemon-battle-sim/main/docs/assets/screenshot-battle.png) | ![Pokédex](https://raw.githubusercontent.com/pokemon-battle-sim-dev/pokemon-battle-sim/main/docs/assets/screenshot-pokedex.png) |

---

## Engineering Highlights

| Pillar | What It Demonstrates |
|---|---|
| **Battle Engine Architecture** | Strict layered DAG (`src/` → `src/session/` → `src/server/` → legacy `src/ui/`). Refactored a 3,153-line monolith into 7 focused modules while keeping test patch hooks compatible. |
| **Dual Runtime & Offline-First** | Online React client replays authoritative server `BattleEvent` streams; local mode runs a pure TypeScript engine inspired by `@pkmn/sim` with seeded PRNG, IndexedDB, and Service Worker caching. |
| **Tactical AI & MCTS Coach** | 5 AI tiers (`easy` / `normal` / `hard` / `expert` / `mcts`) plus a Teaching Mode that surfaces live win-rate bars and per-move win-rate deltas. |
| **Modern Full-Stack UX** | Bilingual (EN/ZH), 4 CSS-variable themes, drag-and-drop Player & Opponent team builders, live 0–100 type-coverage scoring, and a viewport-locked zero-scroll battle arena. |
| **DevOps & Verification** | GitHub Actions runs pytest, TypeScript build, Vitest, Docker image builds, and end-to-end `cd-verify` reverse-proxy smoke tests. Daily deploys use Docker Compose / monolith; `deploy/k8s/` showcases K3s & Helm. |

---

## Documentation

- [Showcase Site](https://pokemon-battle-sim-dev.github.io/pokemon-battle-sim/)
- [Project README](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim)
- [Architecture](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/blob/main/ARCHITECTURE.md)
- [API Contract](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/blob/main/docs/api/API_CONTRACT.md)
- [Deployment](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/blob/main/DEPLOYMENT.md) · [K3s / Helm Demo](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/blob/main/deploy/k8s/README.md)
- [Changelog](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/blob/main/CHANGELOG.md) · [Third-party notices](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/blob/main/THIRD_PARTY_NOTICES.md)

---

## License & Credits

Licensed under [Apache License 2.0](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim/blob/main/LICENSE).
Pokémon and all related names, sprites, and trademarks belong to Nintendo, Game Freak, and The Pokémon Company. Non-commercial fan project.

<details>
<summary>中文 / 简体中文</summary>

# Pokémon Battle Simulator（宝可梦对战模拟器）

**从两周课程项目出发，持续演进的全栈回合制对战模拟平台。**

项目由 **Yichen Wu** 独立演进维护，围绕可复用的 Python 规则引擎、FastAPI 契约层、React + TypeScript 浏览器端本地运行时、多档 AI 与 MCTS 教学助手，以及完整的 CI/CD 与 Docker / Monolith / K3s(Helm) 部署体系构建。

- **在线展示站**：[GitHub Pages Showcase](https://pokemon-battle-sim-dev.github.io/pokemon-battle-sim/)
- **主仓库**：[pokemon-battle-sim](https://github.com/pokemon-battle-sim-dev/pokemon-battle-sim)
- **架构亮点**：引擎拆解为 7 个无循环依赖模块；收录 937 个招式；前端支持离线预加载、IndexedDB + Service Worker；提供玩家/对手双队伍拖拽构筑、实时属性覆盖评分、一屏免滚动战斗界面；AI 涵盖 `easy` / `normal` / `hard` / `expert` / `mcts` 五档并支持教学模式实时胜率提示。
- **工程质量**：pytest + Vitest + Docker `cd-verify` 冒烟校验 + 仅正式版触发的 `cd-deploy.yml`；日常低成本运行使用 Docker Compose / 单镜像 Monolith，`deploy/k8s/` 提供 K3s 与 Helm 演示清单。

</details>
