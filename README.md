<p align="center">
  <img src="assets/logo.svg" alt="Swarm Director Logo" width="96" height="96" />
</p>

<h1 align="center">Swarm Director</h1>

<p align="center">
  <strong>Two-tier coordinator orchestration for Google Antigravity — Executive Coordinator &rarr; Builder Lead &rarr; Parallel Worker Swarm, with automatic complexity-driven Boost (Solve-Verify Loop) escalation.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-blue.svg" alt="License: Apache-2.0" /></a>
  <img src="https://img.shields.io/badge/Antigravity-Plugin_v1.0.0-0EA5E9.svg" alt="Antigravity Plugin v1.0.0" />
  <img src="https://img.shields.io/badge/Workflow-Two--Tier_Swarm_%2B_Boost-F59E0B.svg" alt="Two-Tier Swarm + Boost" />
</p>

---

## Why Swarm Director?

When you start a substantial software project, game build, or multi-file architecture in a normal chat, the main agent quickly gets buried in implementation details. Your primary conversation context bloats, steering mid-flight gets noisy, and you have to remember to manually invoke `/swarm` or `/boost` every time.

**Swarm Director** turns a clean **two-manager + parallel worker team** model into your **default** Antigravity workflow:

- **Your main chat stays clean and executive.** The agent you talk to never dives into monolithic coding loops on project work — it stays responsive, frames crisp specs, tracks milestones, and relays your course corrections.
- **Work splits into parallel, collision-free micro-tasks.** A dedicated Builder Team Coordinator decomposes specs into disjoint file slices, defines shared interfaces first, fans out parallel workers + read-only verifiers, and integrates everything cleanly.
- **High-complexity work gets automatic adversarial QA.** On high-stakes or complex systems (netcode, concurrency, auth/security, physics, parsers, strict benchmarks), the Executive Coordinator automatically escalates to the official **Boost** Solve-Verify Loop (Solver &rarr; Adversarial Breaker &rarr; Courtroom Judge) sequentially after the build — or directly for tightly-coupled core problems.
- **Zero lock-in & automatic MCP fallback.** Native Antigravity Swarms power standard engineering work with the live Swarm Board; MCP-heavy projects (e.g., Roblox Studio, CAD, Vercel, Cloudflare) seamlessly fall back to an MCP-enabled subagent team.

---

## Architecture

```text
You (User)
   │
   ▼
┌─────────────────────────────────────────────────────────────┐
│  Manager 1 — Executive Coordinator (User-Facing Agent)      │
│  • Clarifies intent & writes a crisp Mission Brief          │
│  • Classifies complexity (Level 0 / 1 / 2 / 3)              │
│  • Delegates execution — never writes project code directly │
│  • Shares live Swarm Board & relays mid-flight steering     │
└──────────────┬──────────────────────────────┬───────────────┘
               │                              │
   [Levels 1 & 2: Parallel Build]    [Level 2 post-build / Level 3 direct]
               │                              │
               ▼                              ▼
┌─────────────────────────────────┐  ┌────────────────────────────────┐
│  Manager 2 — Builder Lead       │  │  Boost Solve-Verify Loop (SVL) │
│  (`builder-lead` /              │  │  (`boost_coordinator`)         │
│   `builder_lead_coordinator`)   │  │  • Solver                      │
│  • Surveys repo & sets contracts│  │  • Adversarial Breaker         │
│  • Assigns disjoint file slices │  │  • Courtroom Judge             │
│  • Manages waves & integration  │  │  • Deterministic calibration   │
└──────────┬─────────────┬────────┘  └────────────────────────────────┘
           │             │
           ▼             ▼
  ┌──────────────┐ ┌──────────────────────┐
  │   Parallel   │ │  Read-Only Verifier  │
  │   Workers    │ │  • Full build/tests  │
  │ (slice 1..N) │ │  • Contract checks   │
  └──────────────┘ └──────────────────────┘
```

---

## Complexity Tiers & Automatic Boost Escalation

Before delegating, Manager 1 classifies each request into one of four tiers and states its choice concisely:

| Tier | When It Triggers | Execution Strategy |
| :--- | :--- | :--- |
| **Level 0 — Fast-Path** | Greetings, quick conceptual Q&A, read-only explanations, trivial 1-file tweaks, or explicit opt-out | Handled directly by Manager 1 — **no Swarm, no Boost** |
| **Level 1 — Standard Broad Project** | Multi-file software apps, websites, game prototypes, standard gameplay/UI/API modules, structured refactors | **Manager 1 &rarr; Manager 2 &rarr; Parallel Worker Swarm + Verifier** |
| **Level 2 — High-Complexity Broad Project** | Multi-module builds involving multiplayer netcode, anti-cheat/economy, concurrency, security/auth, DB migrations, deterministic physics, parsers/compilers, or strict latency/accuracy targets | **Parallel Swarm first** (fast construction) &rarr; followed sequentially by **Boost (`boost_coordinator`)** adversarial verification & hardening |
| **Level 3 — Deep / Tightly-Coupled Critical Task** | Hard single-core algorithms, subtle race conditions, numerical/scientific optimization where parallel sharding adds collision overhead | **Direct Boost Escalation** (`boost_coordinator`) |

> **Workspace Safety Guarantee:** Swarm workers and `boost_coordinator` never mutate the same workspace concurrently. On Level 2 tasks, Boost always runs strictly *after* Manager 2 completes and lands all swarm work.

---

## Dual Execution Engine (Native Swarm + MCP Fallback)

Swarm Director automatically picks the right execution engine for Manager 2:

| Engine | When Used | Capabilities |
| :--- | :--- | :--- |
| **Track A — Native Swarm** *(Default)* | Code, web apps, game source files, CLIs, backends, multi-module repositories | Uses Antigravity's native `swarm` tool, live **Swarm Board** UI, zero-token sleeping (`swarm_wait`), automatic stall monitor, and disjoint/shared workspaces |
| **Track B — MCP Subagent Team** *(Automatic Fallback)* | Projects whose core work relies on MCP tools that native swarm workers do not inherit (e.g., live Roblox Studio, CAD/SolidWorks/Tripo, Vercel, Cloudflare), or environments where `swarm` is disabled | Invokes bundled `builder_lead_coordinator` (`inheritMcp: true`), which dispatches parallel `builder_swarm_worker` + read-only `builder_swarm_verifier` subagents |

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

The plugin is enabled immediately on your next turn. You can toggle it on or off live at any time under **Plugins &rarr; Installed &rarr; Swarm Director** in Antigravity.

### Recommended Companion Plugin

- **Boost (Official Antigravity Marketplace Plugin):** Enables Level 2 and Level 3 adversarial Solve-Verify escalation (`boost_coordinator`).
- *Works standalone too:* If Boost is not installed or disabled, Swarm Director notifies you cleanly and runs an enhanced read-only Red-Team verification pass through Manager 2 instead.

---

## Quick Controls & Overrides

Because Swarm Director is an always-on default policy while enabled, simple natural-language overrides give you instant per-message control:

- **Bypass for one message:** Say `"do it directly"`, `"no swarm"`, `"kendin yap"`, or `"swarm kullanma"` to handle a request directly without spawning a swarm.
- **Force Boost verification:** Say `"enable boost"`, `"adversarial QA"`, `"boost aç"`, or `"must be airtight"` to guarantee Boost escalation even on moderate tasks.
- **Pause or steer mid-flight:** Just message your main chat as usual — Manager 1 translates your feedback into clean directives for Manager 2 without touching files behind the team's back.
- **Toggle globally:** Flip the **Swarm Director** switch in **Plugins &rarr; Installed** (live reload, no restart required).

> **Quota & Token Note:** Multi-agent swarms and Boost Solve-Verify loops consume more tokens and quota than single-agent runs. Level 0 fast-path keeps quick questions lightweight, and you can disable the plugin or opt out per message anytime when working under tight quota limits.

---

## Included Components

| Path | Type | Role |
| :--- | :--- | :--- |
| `rules/AGENTS.md` | Always-On Rule | Sets Manager 1 hands-off executive posture, Level 0–3 routing, and Boost policy |
| `skills/swarm-director/SKILL.md` | Skill | Full two-tier orchestration playbook, self-contained Manager 2 brief template, and dynamic Boost handoff |
| `agents/builder_lead_coordinator.md` | Subagent (Hidden) | MCP-capable Manager 2 coordinator for Track B / fallback environments |
| `agents/subagents/builder_swarm_worker.md` | Subagent (Hidden) | Disjoint-slice parallel implementation worker with MCP inheritance |
| `agents/subagents/builder_swarm_verifier.md` | Subagent (Hidden) | Strictly read-only integration & QA verifier |
| `assets/logo.svg` | Asset | 128&times;128 dual-theme vector icon |

---

<details>
<summary><strong>Türkçe Özet (Turkish Overview)</strong></summary>

<br />

**Swarm Director**, Antigravity sohbetlerinde yazılım, oyun ve geniş kapsamlı projeler için **iki müdür + paralel çalışan takımı** yapısını varsayılan hale getirir:

1. **Müdür 1 (Üst Koordinatör):** Sizinle konuşan ana ajan kod yazmaya dalmaz; gereksinimi netleştirir, karmaşıklık seviyesini (Seviye 0–3) belirler ve görevi Müdür 2'ye devreder.
2. **Müdür 2 (Yapıcı Takım Koordinatörü):** Görevi çakışmayan mikro görevlere böler, ortak sözleşmeleri belirler, paralel çalışan ajanları ve salt-okunur doğrulayıcıyı yönetip entegre eder.
3. **Otomatik Boost Yükseltmesi:** Yüksek karmaşıklık veya kritik sistemlerde (netcode, ekonomi/anti-cheat, eşzamanlılık, güvenlik, katı performans/doğruluk hedefleri) resmi **Boost** (`boost_coordinator`) adversarial doğrulama döngüsünü otomatik devreye alır.
4. **Tek Mesajda Kontrol:** İstediğiniz mesajda `"kendin yap"` / `"swarm kullanma"` diyerek hızlı moda geçebilir veya `"boost aç"` diyerek Boost'u zorunlu kılabilirsiniz.

</details>

---

## License

Licensed under the [Apache License 2.0](LICENSE).
