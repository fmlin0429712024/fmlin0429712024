# Project Showcase

Client deliverables and production artifacts are protected by confidentiality obligations; the projects below are intentionally synthetic, concise examples created to communicate my workflow and solution-design approach.

## Featured — LinkHealth VAS Showcase on DeepSeek Harness (DSH)

An AI service company for healthcare operations, built as composable plugins on DeepSeek Harness. Big picture: every capability is a plugin, every **product** is a DSH **profile** — a specific bundle of plugins wired to one interaction model. Two profile categories:

**🔗 Source of truth: [linkhealth-dsh-platform](https://github.com/fmlin0429712024/linkhealth-dsh-platform)** — the monorepo that owns **all** LinkHealth DSH plugins going forward. Every push is CI-tested (unit + contract + headless E2E gate) and auto-deployed to the GCP VM. The earlier capability repos are early exploration, kept for reference only.

### LinkHealth — web-interface profile

Chat-driven: a person opens the DSH web UI and talks to the agent.

| Capability | What it does | Status |
| --- | --- | --- |
| **Triage** · [plugin](https://github.com/fmlin0429712024/linkhealth-dsh-platform/tree/main/plugins/dsh-triage-plugin) | Classifies, scores, and routes inbound business enquiries — with a PHI guardrail (no auto-dispatch on patient data) | ✅ running |
| **Clinical Audit (CDI)** · [plugin](https://github.com/fmlin0429712024/linkhealth-dsh-platform/tree/main/plugins/dsh-cdi-plugin) | Clinical-documentation integrity auditing against deterministic SOP rules (SQLite-backed) | ✅ running |
| **Vision Insights** · [plugin](https://github.com/fmlin0429712024/linkhealth-dsh-platform/tree/main/plugins/dsh-vision-insights-plugin) | Reads structured events (zone occupancy, retail item add/remove, mask-wearing compliance) from OpenVINO edge apps over HTTP — deterministic facts, LLM narrates only. The mask-compliance model was trained in-house and benchmarked against an adopted baseline before shipping | ✅ running |
| **Front Door (GUI)** · [plugin](https://github.com/fmlin0429712024/linkhealth-dsh-platform/tree/main/plugins/dsh-linkhealth-gui-plugin) | Branded DSH web front door — capability launcher (Triage & CDI Audit cards) | ✅ running |
| **Vision Multimodality** · [integration](https://github.com/fmlin0429712024/linkhealth-dsh-platform#vision-ai-two-integration-patterns-one-future-direction) | Gives the text-only main model image understanding by adopting an existing DSH-ecosystem plugin, configured to call a self-hosted Phi-3.5-vision model (OpenVINO, local inference) — zero custom plugin code, config only | ✅ running |

### LinkHealth Headless — event/schedule-triggered profile *(planned)*

No chat UI — workflows and agents triggered by events or a schedule instead of a person typing a message (e.g. automated monitoring, scheduled audits, event-driven alerts). Same plugin architecture, a different profile. Not yet built — no plugin developed for it yet; placeholder for what's next.

## Featured — Supplemental Benefits Scorecard *(v0.2 released)*

**🔗 [supplemental-benefits-scorecard](https://github.com/fmlin0429712024/supplemental-benefits-scorecard)** · **[Live demo](https://scorecard-web-dev-51058313466.us-central1.run.app)** (synthetic data)

A governed executive scorecard for a Medicare Advantage supplemental benefits card — taken from proof of concept to production on Google Cloud by one engineer. Five systems run by different teams and vendors (eligibility, card processor, card service desk, rewards, contact center) each see part of the story; the scorecard joins them into one report where every number traces to a source field and a written rule.

| | What it shows |
| --- | --- |
| **Build** | Code, config and data kept apart · raw → staging → presentation · a readiness gate that runs the pipeline exactly once, only when all five sources have landed · JSON-Schema contract between pipeline and front end |
| **Ship** | CI on every PR · CD to Cloud Run with keyless (OIDC) login · GitOps: Terraform planned on the PR, applied on merge · branch protection, CODEOWNERS, issues → PRs → releases |
| **Run** | GCP platform as code · one least-privilege identity per job · event-driven trigger (Eventarc) · late-delivery alert · access as code |

Domain first · deterministic first · AI does the work, a human approves. **Next:** full KPI set and source mapping for all six scorecard areas.

## Featured — MA Bid Pricing Agent *(v0.4 released)*

**🔗 [ma-bid-pricing-agent](https://github.com/fmlin0429712024/ma-bid-pricing-agent)** (synthetic data)

Agentic Medicare Advantage + Part D bid pricing. Every year health plans price their bids in the CMS Bid Pricing Tool — traditionally Excel macros and SAS across several teams. Here a business leader states a goal (*5% margin, $0 premium*), Claude Code skills and sub-agents set the assumptions, and a small deterministic engine does the actuarial math and writes the bid into the official CMS workbooks.

| | What it shows |
| --- | --- |
| **Actuarial skeleton** | IBNR completion (chain ladder) · trend projection · credibility blending · induced utilization · revenue requirement · benchmark, rebate and premium · goal seek · Part D priced by drug class (GLP-1, oncology, …) |
| **Decouple data from Excel** | A JSON bid package is the contract; Excel is only the publishing format. Input cells are patched in place, so CMS macros and validations stay intact — and the templates' own formulas reproduce the engine (MA $1,018.78 vs $1,018.83 PMPM; Part D to the cent) |
| **Agents decide, tools compute** | Deterministic use cases (MA $0 premium, trend shock, Part D new-drug launch) with golden results locked in CI · scenario & sensitivity in one command · milestones → issues → PRs → releases |

Domain first · deterministic first · AI does the work, a human approves. **Next:** open-ended conversation — a business leader asks anything, agents turn it into new use cases.

## Selected showcases

Depth by area: **healthcare operations (8)** — deepest and most recent; cross-industry lifecycle labs (3); industrial (1); financial (1); Palantir Foundry below.

| Project | What it is | Area |
| --- | --- | --- |
| [Supplemental Benefits Scorecard](https://github.com/fmlin0429712024/supplemental-benefits-scorecard) | Governed executive scorecard for a Medicare Advantage benefits card — 5 sources to one report; CI/CD, GitOps, Terraform on GCP · [live demo](https://scorecard-web-dev-51058313466.us-central1.run.app) | Healthcare |
| [MA Bid Pricing Agent](https://github.com/fmlin0429712024/ma-bid-pricing-agent) | Agentic Medicare Advantage + Part D bid pricing — goal in, converged bid out, written into the official CMS Bid Pricing Tools | Healthcare |
| [Agentic CareLoop for ICHD](https://github.com/fmlin0429712024/ichd-agentic-system) | Agentic care coordination loop for in-center hemodialysis | Healthcare |
| [ICHD Clinical Documentation Audit](https://github.com/fmlin0429712024/clinical-documentation-audit-poc) | Governed clinical-documentation audit pipeline — the engine behind CDI Audit | Healthcare |
| [ESRD Risk Adjudication](https://github.com/fmlin0429712024/esrd-risk-adjudication-evolution) | As-is → to-be risk adjudication workflow evolution | Healthcare |
| [Benefit Coverage Navigator](https://github.com/fmlin0429712024/healthplan-process-poc) | Benefit-coverage lookup pipeline (medical/dental/vision/pharmacy) with member-support chatbot and multi-agent research | Healthcare |
| [Formulary Exception Adjudication](https://github.com/fmlin0429712024/formulary-exception-adjudication-poc) | Formulary exception decision workflow | Healthcare |
| [Drug Discovery Research Loop](https://github.com/fmlin0429712024/synthetic-in-silico-research-loop) | Synthetic in-silico research loop | Healthcare |
| [Asset Performance AI](https://github.com/fmlin0429712024/industrial-operations-ai-poc) | ESP predictive maintenance (upstream oil & gas) | Industrial |
| [Clearing Operations](https://github.com/fmlin0429712024/ai-clearing-operations-poc) | Financial clearing workflow automation | Financial |
| [Customer Care Agents](https://github.com/fmlin0429712024/customer-care-agents) | AgenticOps: OTel tracing, PII guardrails, durable memory, A2A, evaluation gates, human-in-the-loop | Cross-industry |
| [LLM Platform Engineering Lab](https://github.com/fmlin0429712024/LLM-Playground) | LLMOps: secure multi-model platform, token/latency telemetry, access control, observability (GCP) | Cross-industry |
| [ESKD Fine-Tuning & MLOps Lab](https://github.com/fmlin0429712024/domain-adaptation-lab) | MLOps: QLoRA fine-tuning, held-out evaluation, promotion gate, Ollama serving | Cross-industry |

The three cross-industry labs share one lifecycle shape — register, deploy, monitor, rollback — each demonstrating a different layer of the same question: which asset changes, and how it's evaluated.

### Palantir Foundry / Ontology, and Other initiatives

- [Foundry Ontology Lab — Order Operations After a Merger](https://github.com/fmlin0429712024/foundry-poc)
  Hands-on with Palantir Foundry's core architecture: CLI/SDK-first ingestion and PySpark transforms into a unified dataset, an Ontology object type backed by it, and a live, governed `Assign` action (writeback-enabled edit layer, verified end-to-end via SDK). First in a set of Foundry Foundations labs — more to follow.
- [Physical AI Lab — Imitation Learning](https://github.com/fmlin0429712024/mujoco-robot-pipeline)
  MuJoCo robot-arm pick-and-place via ACT (imitation learning). Data collection and training are done; evaluation/deployment is in progress. A different modality of the same MLOps question, not folded into the lifecycle set above until it closes the loop.

## Focus

Workflow-first AI design · skills orchestration · human-in-the-loop controls · evaluation and observability · deployment-oriented engineering

> Public-safe, synthetic showcases for communicating workflow and solution design — no client data, proprietary code, or confidential materials.

[← Back to profile](../)
