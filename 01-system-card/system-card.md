# AI System Card: Enterprise Wealth & Financial Advisory RAG Assistant

## 1. System Identification & Governance Metadata
* **System Name:** FinAdvise-RAG (Internal Wealth & Policy Advisory Assistant)
* **Use-Case Owner:** Wealth Management & Advisor Enablement
* **Risk Tier (OSFI Guideline E-23):** **Tier 2 — High-Impact Decision Support** *(Provides synthesized policy, product, and compliance guidance to licensed advisors; does not execute autonomous client trades)*
* **Lifecycle Stage:** Pre-Production Governance Gate 1 (Architecture & Intake Review)
* **Applicable Frameworks:** OSFI Guideline E-23, NIST AI RMF 1.0, ISO/IEC 42001:2023, PIPEDA, OWASP Top 10 for LLMs

---

## 2. Intended Use & Out-of-Scope Boundaries
### Intended Use
* Assist licensed Canadian financial advisors in retrieving internal product policies, fee schedules, regulatory bulletins, and approved investment research.
* Provide cited, grounded summaries with direct links to internal source documents.

### Strictly Prohibited / Out-of-Scope Uses
* Direct unreviewed client-facing chatbot deployment without human advisor verification.
* Autonomous portfolio rebalancing, trade execution, or personalized tax/legal advice.
* Ingestion of unredacted client Social Insurance Numbers (SIN), bank account credentials, or medical records into vector embeddings.

---

## 3. System Architecture & Data Flow
```text
[Internal Policy & Research Docs] 
        │
        ▼ (Ingestion Pipeline: PII Redaction & Chunking)
[Enterprise Vector Database (Isolated Tenant)]
        │
        ▼ (Hybrid Semantic + Keyword Retrieval)
[Advisor Query] ──► [Input Guardrail: Prompt Injection & PII Filter]
                           │
                           ▼
                    [Enterprise LLM API (Zero-Data-Retention)]
                           │
                           ▼
                    [Output Guardrail: Citation Check & Compliance Filter]
                           │
                           ▼
                    [Advisor UI + Immutable Audit Log]
```

---

## 4. Data Classification & Privacy Controls (PIPEDA Alignment)

| Data Layer | Data Types | Sensitivity Classification | Governance & Technical Controls |
| :--- | :--- | :--- | :--- |
| **Knowledge Base (RAG)** | Internal product guides, compliance manuals, market research | **Confidential – Internal** | Role-Based Access Control (RBAC); automated regex/NER PII scrubber prior to embedding. |
| **User Prompts** | Advisor questions, anonymized client scenarios | **Restricted – Operational** | Input PII detection blocks prompts containing SINs, account numbers, or full client names. |
| **LLM Inference API** | Prompt context + retrieved document chunks | **Confidential – Encrypted** | TLS 1.3 in transit; contractual Zero-Data-Retention (ZDR) agreement; Canadian data residency (`ca-central-1`). |
| **Audit & Telemetry Logs** | User ID, timestamp, retrieved doc IDs, guardrail flags | **Restricted – Audit** | Immutable append-only storage retained for 7 years per financial record-keeping standards. |

---

## 5. Governance RACI Matrix (Agile & Second-Line Oversight)
* **R** = Responsible | **A** = Accountable | **C** = Consulted | **I** = Informed

| Governance Activity | AI Product Owner | AI / ML Engineering | **AI Governance & Risk Lead (You)** | InfoSec / Privacy Officer | Second-Line Model Risk (MRM) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Use-Case Intake & Risk Tiering** | R | C | **A / R** | C | I |
| **Data Classification & PII Scrubber Validation** | I | R | **C** | A | I |
| **NIST AI RMF & OSFI E-23 Risk Register** | C | C | **A / R** | C | C |
| **Pre-Deployment Red-Teaming & Eval Suite** | I | R | **A** | C | I |
| **Human-in-the-Loop (HITL) Sign-Off & Go-Live** | R | I | **R** | C | A |
| **Post-Deployment Drift & Incident Escalation** | I | R | **A / R** | C | I |

---

## 6. Gate 1 Sign-Off Checklist (Definition of Ready for Development)
- [x] System boundaries and prohibited uses documented.
- [x] Canadian data residency and Zero-Data-Retention (ZDR) vendor terms verified.
- [x] Data classification and PII ingestion controls mapped to PIPEDA.
- [x] Cross-functional RACI approved across Product, Engineering, Privacy, and Risk.
- [ ] **Next Gate:** Complete 12-item OSFI E-23 / NIST AI RMF Risk Register (`02-risk-register/`).
