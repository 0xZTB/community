# 0xZTB Technical Roadmap / 技术路线图

> **Never Trust, Always Verify. · Shatter the Ceiling.**
> Below are our three active R&D tracks inside **0xZTB (Zero-Trust Brigade)**. Each track welcomes RFC proposals, benchmark datasets, and engineering PRs from community contributors.

---

## Track 1 · Autonomous Sandbox Agents（自主攻防与断网沙箱智能体）

- [x] **Multi-Role Blackboard Architecture**: Separate `Manager`, `Solver`, and `Observer` loops via a shared Fact-Intent-Hint DAG rather than noisy raw message broadcasting.
- [x] **Offline Container Determinism**: Zero runtime downloads, strict target allowlists, and `SIGTERM`-safe SQLite WAL persistence.
- [ ] **Cross-Platform Target Ranges (`Open`)**: Expand reproducible local Docker Compose target scenarios across Web, Intranet, Binary, and Cloud misconfiguration tracks.
- [ ] **Bounded Telemetry & Trace Replay (`Open`)**: Standardized offline replay viewer for multi-agent trajectories without exposing private environment variables.

## Track 2 · Zero-Trust Vulnerability Verification（零信任漏洞核验与评测）

- [x] **Evidence-Guarded Verification**: Enforce commit-pinned Git reads, SHA-256 snippet hashing, and fail-closed `uncertain` fallback when tools fail.
- [x] **Structured Output Repair Loop**: Compact schema injection and sanitized validation-feedback retries across heterogeneous model gateways.
- [ ] **Zero-Hallucination Benchmark Suite (`Open · Good First Issue`)**: Curate minimal synthetic test cases measuring `incorrect` recall and `uncertain` discipline under missing/shifted evidence.
- [ ] **Multi-Language Lexical & AST Checks (`Open`)**: Extend lightweight bounded structural checks beyond Python AST to TypeScript, Go, and Rust snippets.

## Track 3 · LLM Guardrails & Modular `SKILL.md` Ecosystem（护栏与模块化战术技能）

- [x] **Injection Boundary Sanitizers**: Untrusted-content wrapping and bounded tool-output truncation (`4KB` summary + evidence artifact storage).
- [ ] **Modular Security `SKILL.md` Standard (`Open RFC · Good First Issue`)**: Define YAML frontmatter contracts (`name`, `domain`, `match_tags`, `priority`), tag-matching scoring, and an offline CLI linter.
- [ ] **Prompt-Injection Red-Teaming Corpus (`Open`)**: Build reproducible offline adversarial prompts targeting tool-output poisoning and privilege escalation inside agent loops.

---

👉 想主导或认领以上任一开放方向？[**提交技术提案**](https://github.com/0xZTB/community/issues/new?template=idea-proposal.yml) 或 [**申请加入组织**](https://github.com/0xZTB/community/issues/new?template=join-organization.yml)。
