# Changelog

All notable changes to **Swarm Director** are documented in this file.

## [1.1.0] - 2026-12-27

### Added
- **Parallel-Everything Invariant:** Enforces parallel Swarm / subagent execution across every parallelizable phase — builds, heavy test suites, multi-vector adversarial probes, and multi-defect fixes.
- **Build-Once, Sharded Parallel Testing:** Compile once (`dotnet build`, `cargo test --no-run`, `npm run build`), then fan out 2–4 read-only `--no-build` test shards partitioned by module/filter/category so slow acceptance suites run concurrently without build-lock contention or redundant reruns.
- **Parallel Fix Swarm:** When Verifiers, Test Shards, or Judge surface 2+ confirmed defects across disjoint files, Manager 2 dispatches 1 parallel fix worker per disjoint defect cluster (surgical patch + permanent regression test + fast targeted slice test) instead of a single sequential Solver.
- **Swarm-Powered Parallel SVL (Default for Level 2):** Runs 2–4 parallel multi-vector read-only Breakers → Independent Courtroom Judge (clusters confirmed defects into disjoint file sets) → Parallel Fix Swarm → Build-Once Parallel Sharded Re-Verify → Judge sign-off (max 3 rounds).
- **Unified Final Gate Policy:** Multi-wave / multi-milestone projects run fast parallel sharded verifiers on intermediate waves and execute one unified Adversarial SVL gate after all waves integrate.

### Changed
- **Worker Scope (`builder_swarm_worker`):** Build and fix workers now execute fast targeted slice tests only rather than re-running multi-minute full acceptance suites.
- **Verifier Roles (`builder_swarm_verifier`):** Expanded strictly read-only verifier into four explicit modes: `Sharded Test Runner`, `Contract Verifier`, `Adversarial Breaker`, and `Independent Judge`.
- **Boost Escalation (`boost_coordinator`):** Reserved sequential `boost_coordinator` for Level 3 tightly-coupled single-core tasks or explicit `/boost` user requests, with anti-redundancy constraints against re-running unchanged heavy suites.

## [1.0.0] - 2026-12-27

### Added
- Initial release of **Swarm Director**: two-tier coordinator hierarchy (`Manager 1 — Executive Coordinator` → `Manager 2 — Builder Team Coordinator` → parallel disjoint workers + read-only verifier).
- Deterministic Level 0–3 Complexity Triage with natural-language overrides (`"do it directly"`, `"no swarm"`, `"enable boost"`).
- Dual execution engine supporting Native Swarm (live Swarm Board) and MCP-capable subagent fallback (`builder_lead_coordinator`, `builder_swarm_worker`, `builder_swarm_verifier`).
