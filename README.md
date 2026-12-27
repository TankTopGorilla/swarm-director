<p align="center">
  <img src="assets/logo.svg" alt="Swarm Director Logo" width="96" height="96" />
</p>

<h1 align="center">Swarm Director</h1>

<p align="center">
  <strong>Two-tier parallel-everything coordinator for Google Antigravity — Executive Coordinator &rarr; Builder Lead &rarr; parallel builds, sharded tests, multi-vector breakers, and parallel fix swarms.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-blue.svg" alt="License: Apache-2.0" /></a>
  <img src="https://img.shields.io/badge/Antigravity-Plugin_v1.1.0-0EA5E9.svg" alt="Antigravity Plugin v1.1.0" />
  <img src="https://img.shields.io/badge/Workflow-Parallel--Everything_Swarm_%2B_SVL-F59E0B.svg" alt="Parallel-Everything Swarm + SVL" />
</p>

---

## Why Swarm Director v1.1.0?

When you start a substantial software project, game build, CAD/simulation kernel, or multi-file architecture in a normal chat, two bottlenecks kill velocity:

1. **Main-chat context bloat:** Your primary conversation drowns in implementation noise and steering mid-flight gets messy.
2. **Serial verification & fix bottlenecks:** Even when you build in parallel, handing 4 bugs to a single sequential Solver or letting consecutive agents serially re-run a slow 8-minute test suite 4 times can turn a 15-minute job into a 90-minute wait.

**Swarm Director v1.1.0** makes **parallel-everything orchestration** your default Antigravity workflow:

- **Your main chat stays clean and executive.** Manager 1 frames crisp specs, triages complexity (Levels 0–3), relays mid-flight course corrections, and never dives into monolithic coding loops.
- **Every parallelizable phase runs in a Swarm — builds, tests, red-team probes, AND fixes.**
  - **Parallel Build Waves:** Disjoint file slices with contracts first.
  - **Build-Once, Sharded Parallel Testing:** Compile once, then run slow/heavy test suites concurrently across parallel read-only test shards (`--no-build --filter ...`) with zero redundant serial reruns.
  - **Parallel Multi-Vector Adversarial Breakers:** 2–4 read-only specialists probe concurrency, security, numerics/geometry, and contract edges simultaneously.
  - **Parallel Fix Swarm:** Whenever 2+ confirmed defects span disjoint files, Manager 2 dispatches parallel fix workers (1 per defect cluster) — never a single sequential Solver.
- **Unified final gate on multi-wave builds.** Intermediate waves stay fast with parallel sharded verifiers; Level 2 runs **one** unified Swarm-Powered Parallel SVL gate at the end.
- **Automatic MCP fallback & Level 3 Boost hook.** Native Antigravity Swarms power standard engineering work; MCP-heavy workflows use bundled MCP-inheriting subagents; tightly-coupled single-core Level 3 tasks escalate directly to official **Boost (`boost_coordinator`)**.

---

## Architecture

```text
You (User)
   │
   ▼
┌──────────────────────────────────────────────────────────────────────┐
│  Manager 1 — Executive Coordinator (User-Facing Agent)               │
│  • Clarifies intent & writes a crisp Mission Brief                   │
│  • Classifies complexity (Level 0 / 1 / 2 / 3)                       │
│  • Delegates execution — never writes project code directly          │
│  • Shares live Swarm Board & relays mid-flight steering              │
└──────────────────┬───────────────────────────────────┬───────────────┘
                   │                                   │
   [Levels 1 & 2: Parallel-Everything Swarm]   [Level 3 / Explicit /boost]
                   │                                   │
                   ▼                                   ▼
┌─────────────────────────────────────────────┐  ┌──────────────────────────────┐
│  Manager 2 — Builder Team Coordinator       │  │  Official Boost SVL          │
│  (`builder-lead` / `builder_lead_coord`)    │  │  (`boost_coordinator`)       │
│  • Fast survey & Contracts First            │  │  • Deep tightly-coupled      │
│  • Parallel Build Workers (disjoint files)  │  │    single-core subsystems    │
│  • Build-Once + Parallel Test Shards        │  │  • Explicit user /boost gate │
│  • [L2 Final Gate] Parallel Breakers ->     │  └──────────────────────────────┘
│    Read-Only Judge -> Parallel Fix Swarm -> │
│    Parallel Sharded Re-Verify -> Judge      │
└─────────────────────────────────────────────┘
```

---

## Complexity Tiers & Escalation Policy

Before delegating, Manager 1 classifies each request into one of four tiers and states its choice concisely:

| Tier | When It Triggers | Execution Strategy |
| :--- | :--- | :--- |
| **Level 0 — Fast-Path** | Greetings, quick conceptual Q&A, read-only explanations, trivial 1-file tweaks, or explicit opt-out | Handled directly by Manager 1 — **no Swarm, no SVL** |
| **Level 1 — Standard Broad Project** | Multi-file software apps, websites, game prototypes, standard gameplay/UI/API modules, structured refactors | **Manager 1 &rarr; Manager 2 &rarr; Parallel Builders + Build-Once Sharded Tests + Parallel Fix Swarm** |
| **Level 2 — High-Complexity Broad Project** | Multi-module builds with netcode, anti-cheat/economy, concurrency, security/auth, DB migrations, CAD/physics/mesh kernels, parsers, or strict SLAs | **Parallel Swarm waves** (fast sharded verifier per intermediate wave) &rarr; **ONE unified final Swarm-Powered Parallel SVL Gate** (Parallel Breakers &rarr; Read-Only Judge &rarr; Parallel Fix Swarm &rarr; Sharded Re-Verify &rarr; Judge) |
| **Level 3 — Deep / Tightly-Coupled Core Task** | Hard single-core algorithms, subtle single-file race conditions, or numeric kernels where parallel write-sharding collides | **Direct Boost Escalation** (`boost_coordinator`, with sharded read-only tests where applicable) |

> **Workspace Safety Guarantee:** Concurrent writers always own strictly disjoint files, build-once precedes `--no-build` parallel test shards, and read-only Breakers/Judge/Boost never run concurrently with active Swarm writers.

---

## Dual Execution Engine (Native Swarm + MCP Fallback)

Swarm Director automatically picks the right execution engine for Manager 2:

| Engine | When Used | Capabilities |
| :--- | :--- | :--- |
| **Track A — Native Swarm** *(Default)* | Code, web apps, game source files, CLIs, backends, CAD/math kernels, multi-module repositories | Uses Antigravity's native `swarm` tool, live **Swarm Board** UI, zero-token sleeping (`swarm_wait`), automatic stall monitor, parallel sharded test runners, parallel breakers, and parallel fix swarms |
| **Track B — MCP Subagent Team** *(Automatic Fallback)* | Projects whose core work relies on MCP tools that native swarm workers do not inherit (e.g., live Roblox Studio, CAD/SolidWorks/Tripo, Vercel, Cloudflare), or environments where `swarm` is disabled | Invokes bundled `builder_lead_coordinator` (`inheritMcp: true`), which dispatches parallel `builder_swarm_worker` + parallel read-only `builder_swarm_verifier` subagents |

---

## Installation

### Option 1: Install Directly via Antigravity CLI (Recommended)

```bash
agy plugin install https://github.com/TankTopGorilla/swarm-director
```

### Option 2: Manual Local Install (Antigravity Desktop App / IDE / CLI)

Clone the repository directly into your global Antigravity plugins directory:

**macOS / Linux:**
```bash
git clone https://github.com/TankTopGorilla/swarm-director.git ~/.gemini/config/plugins/swarm-director
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/TankTopGorilla/swarm-director.git "$env:USERPROFILE\.gemini\config\plugins\swarm-director"
```

### Recommended Companion Plugin

- **Boost (Official Antigravity Marketplace Plugin):** Powers Level 3 direct deep-core escalation and explicit user-requested `/boost` courtroom gates (`boost_coordinator`).
- *Works fully standalone too:* Level 2's **Swarm-Powered Parallel SVL** runs natively inside the Swarm with zero external plugin dependencies.

---

## Quick Controls & Overrides

- **Bypass for one message:** Say `"do it directly"`, `"no swarm"`, `"kendin yap"`, or `"swarm kullanma"` to force Level 0.
- **Force Parallel Adversarial QA:** Say `"adversarial QA"`, `"hatasız olsun"`, or `"boost aç"` to force Level 2 Swarm-Powered Parallel SVL.
- **Force Official Sequential Boost Gate:** Say `"use official /boost"` or `"resmi boost_coordinator kullan"` to run `boost_coordinator` once at the very end.
- **Pause or steer mid-flight:** Message your main chat as usual — Manager 1 relays clean directives to Manager 2 without touching files behind the team's back.

---

## Included Components

| Path | Type | Role |
| :--- | :--- | :--- |
| `rules/AGENTS.md` | Always-On Rule | Sets Manager 1 executive posture, Parallel-Everything Invariant, Level 0–3 routing, and unified final gate policy |
| `skills/swarm-director/SKILL.md` | Skill | Full two-tier parallel-everything playbook: parallel builds, build-once sharded tests, parallel breakers, parallel fix swarms, and Boost handoff |
| `agents/builder_lead_coordinator.md` | Subagent (Hidden) | MCP-capable Manager 2 coordinator for Track B / fallback environments |
| `agents/subagents/builder_swarm_worker.md` | Subagent (Hidden) | Disjoint-slice parallel build & parallel fix-swarm worker (fast targeted tests only) |
| `agents/subagents/builder_swarm_verifier.md` | Subagent (Hidden) | Strictly read-only sharded test runner, contract verifier, adversarial breaker, or independent judge |
| `assets/logo.svg` | Asset | 128&times;128 dual-theme vector icon |

---

<details>
<summary><strong>Türkçe Özet (v1.1.0 Yenilikleri)</strong></summary>

<br />

**Swarm Director v1.1.0**, paralel yapılabilecek **tüm** adımları (kodlama, ağır test paketleri, düşmanca kırılma testleri ve çoklu hata onarımları) tekil ajan yerine paralel Swarm ekiplerine dağıtır:

1. **Tek Derleme + Paralel Test Parçaları (Sharded Tests):** Çok dakikalık ağır testler (ör. CAD/mesh/entegrasyon) her ajanda baştan seri çalıştırılmaz; bir kez derlenir, ardından `--no-build --filter` ile birden fazla salt-okunur test ajanında eşzamanlı koşulur.
2. **Paralel Çok-Vektörlü Breaker Ajanları:** Tek bir Breaker'ın tüm riskleri sırayla 20 dk taraması yerine 2–4 salt-okunur Breaker ajanı farklı risk eksenlerini aynı anda test eder.
3. **Paralel Fix Swarm (Hata Onarım Sürüsü):** Verifier veya Judge birden fazla bağımsız dosyada hata bulduğunda tek bir Solver sırayla düzeltmez; her çakışmayan hata kümesi için ayrı paralel onarım işçisi aynı anda yama + regresyon testi yazar.
4. **Çok Dalgalı Projelerde Tek Birleşik Final Kapısı:** Ara dalgalarda hızlı paralel doğrulama koşulur; ağır Adversarial SVL kapısı her dalga sonunda tekrar tekrar değil, tüm dalgalar birleşince en sonda **tek seferde** çalıştırılır.

</details>

---

## License

Licensed under the [Apache License 2.0](LICENSE).
