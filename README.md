# Hi, I'm Raphael ("Rael") Pinpin, RN 👋
### Healthcare AI Systems Builder · Licensed Registered Nurse · International Research Gold Medalist

I build **production Healthcare AI agents, deterministic clinical safety guardrails, automated LLM safety eval suites, and multi-tenant GCP/Firestore backends** from the Philippines for global HealthTech teams and modern clinics.

> **Core Philosophy:** Never rely on an LLM prompt alone for clinical safety or operational reliability. Combine **bedside clinical triage judgment, deterministic pre-LLM circuit breakers, automated adversarial safety evals, default-deny database security, and human-in-the-loop handoffs** so AI gives humans superpowers safely.

---

## Featured Production Systems

### 1. [Clinic Command OS — White-Label Interactive Sandbox](https://github.com/raelpinpin-create/clinic-command-os-demo)
*Zero-PHI Conversion, Scheduling & Clinical Governance Layer for Aesthetic, MedSpa & Specialty Clinics*
- **Live Sandbox:** [raelpinpin-create.github.io/clinic-command-os-demo/?whiteLabel=1](https://raelpinpin-create.github.io/clinic-command-os-demo/?whiteLabel=1)
- **Technical Ops & RBAC Inspector (`?dev=1`):** [raelpinpin-create.github.io/clinic-command-os-demo/?dev=1&view=ops](https://raelpinpin-create.github.io/clinic-command-os-demo/?dev=1&view=ops)
- **Live Cloud Run Backend Health:** [clinic-command-api (Google Cloud Run · asia-southeast1)](https://clinic-command-api-484916708140.asia-southeast1.run.app/health)
- **Engineering & Clinical Safety Highlights:**
  - **Pre-LLM Clinical Safety Triage (EN + Taglish):** Deterministic emergency triage (911/ER notice + hard AI pause) and clinical contraindication detection (pregnancy/*buntis*, isotretinoin, anticoagulants, keloids, adverse events) running *before* Gemini is called (`0` LLM calls on clinical triggers).
  - **Zero-PHI Boundary & Inline Redaction:** Recursively strips disallowed PHI keys and redacts raw payment cards, CVVs, SSNs, and government IDs before storage or LLM inference.
  - **46/46 (100%) Automated Clinical AI Safety Eval Suite + 11/11 Integration Tests:** Verifies emergency triage, clinical contraindications, prompt-injection defense, post-LLM prescribing/hallucination gating, atomic `HTTP 409` double-booking locks, webhook replay deduplication, and 3-tier verified Google Calendar/Sheets sync (`Write → Read-Back Verify → PII-Masked Audit Log`).
  - **Default-Deny Multi-Tenant Firestore RBAC:** Strict `/tenants/{tenantId}/` isolation (`owner` / `clinician` / `front_desk`), server-only atomic transactions, and immutable audit trails.

### 2. [Real-Time Multi-User Portals & Agentic Workspace Systems](https://github.com/raelpinpin-create/dnd-curse-of-strahd)
*Where I battle-tested live state synchronization, role-based visibility boundaries, and modular `.agents/` SOP orchestration*
- Built live synced operator/client portals ([`dnd-curse-of-strahd`](https://github.com/raelpinpin-create/dnd-curse-of-strahd), [`dnd-oneshots`](https://github.com/raelpinpin-create/dnd-oneshots), [`dm-corp-companion`](https://github.com/raelpinpin-create/dm-corp-companion)) enforcing strict "zero-spoiler" internal vs. user-facing data boundaries.
- Designed progressive-disclosure `.agents/AGENTS.md` + `SKILL.md` agentic workflows and 3-tier verified Google Workspace sync loops.

---

## Core Technical & Clinical Stack

| Domain | Capabilities & Credentials |
| :--- | :--- |
| **AI Agents & Safety Evals** | Gemini API (`gemini-2.5-flash`), Deterministic Pre/Post-LLM Clinical Guardrails, Automated Adversarial Eval Harnesses, Prompt-Injection Defense, Clinical Triage & HITL Escalation, MCP / Composio Orchestration |
| **Cloud & Production Backend** | Google Cloud Run, Cloud Firestore (Atomic Transactions & Multi-Tenant Security Rules), Identity Platform / Firebase Auth, Node.js 22, Express 5, REST Webhooks, Idempotency & Retry Patterns, Docker |
| **Frontend & Live Sync** | JavaScript (ES Modules), HTML5 / Modern CSS, Multi-Tab State Sync (`BroadcastChannel` / Firestore), RFC 5545 `.ics` & ISO/IEC 18004 SVG QR Encoding |
| **Clinical & Research Credentials** | Licensed Registered Nurse (RN, Nov 2025 PNLE Passer · BSN, Angeles University Foundation), **Champion / Gold Medalist — 4th International Nursing Conference on Translational Research (2025)**, AHA BLS & S.T.A.R.T. Mass Casualty Triage Certified, GCP HIPAA BAA & RA 10173 Privacy Architecture |

---

## Open To
- **Remote Global Roles (USD):** Forward-Deployed AI Engineer · AI Implementation Engineer · Healthcare AI Solutions Specialist · Clinical AI Evaluation / Safety Engineer
- **Technical Partnerships:** White-Label Clinic Conversion & AI Front-Desk Layers · Agentic Workspace & Verified MCP Architecture

📫 **Connect:** [LinkedIn](https://www.linkedin.com/in/raphael-carlos-pinpin-a124b7396/) · **Email:** [raelpinpin@gmail.com](mailto:raelpinpin@gmail.com)
