# enterprise-ai-governance-audit
End-to-End AI Governance, Risk Assessment (OSFI E-23 / NIST AI RMF / ISO 42001), and Automated Guardrail Audit Framework

# Enterprise AI Governance, Risk & Security Audit Framework
**End-to-End Risk Assessment, Regulatory Mapping (OSFI E-23 / NIST AI RMF / ISO 42001), and Automated Guardrail Verification for an Enterprise RAG & Agentic Assistant**

---

## Executive Overview
As financial institutions and regulated enterprises deploy Retrieval-Augmented Generation (RAG) and agentic AI systems, traditional IT governance is no longer sufficient. 

This repository demonstrates a practical, audit-ready **AI Governance & Security Operating Model** applied to a realistic enterprise use case: an **Internal Wealth & Financial Advisory RAG Assistant** operating within a Canadian regulated environment. It bridges **Agile/PMP project delivery**, **regulatory compliance**, and **technical AI verification**.

---

## Regulatory & Industry Standards Mapped
* **OSFI Guideline E-23 (Model Risk Management):** Sound model governance, lifecycle validation, and risk tiering for Canadian financial institutions.
* **NIST AI Risk Management Framework (AI RMF 1.0):** Structured controls across *Govern, Map, Measure,* and *Manage* functions.
* **ISO/IEC 42001:2023 (AIMS):** Operational AI Management System controls, human-in-the-loop (HITL) oversight, and vendor due diligence.
* **OWASP Top 10 for Large Language Models (LLMs):** Technical threat modeling covering Prompt Injection, Sensitive Information Disclosure (PII), Training/Vector Data Poisoning, and Excessive Agency.
* **PIPEDA / Canadian Privacy Principles:** Data minimization, consent boundaries, and PII redaction across ingestion and retrieval pipelines.

---

## Repository Structure

```text
enterprise-ai-governance-audit/
├── README.md                        # Executive summary, architecture & governance workflow
├── 01-system-card/                  # System Card, data classification & Governance RACI
├── 02-risk-register/                # Inherent vs. residual risk matrix (OSFI E-23 & NIST RMF)
├── 03-iso42001-controls/            # ISO 42001 control checklist & LLM vendor assessment
└── 04-automated-eval-demo/          # Python red-team & PII-leakage audit script + sample report
```

---

## Governance Lifecycle & Agile Gateways
Rather than treating compliance as a bottleneck at the end of development, this framework embeds four lightweight governance gates into the Scrum/Agile delivery lifecycle:

1. **Gate 1 — Use-Case Intake & Risk Tiering (`01-system-card/`):** Classify data sensitivity (Public, Confidential, PII) and assign an OSFI E-23 risk tier before sprint kickoff.
2. **Gate 2 — Threat Modeling & Risk Register (`02-risk-register/`):** Map OWASP LLM threats to NIST AI RMF controls and assign clear control owners.
3. **Gate 3 — Pre-Deployment Red-Teaming & Eval (`04-automated-eval-demo/`):** Execute automated Python adversarial test suites (PII extraction, jailbreaks, citation groundedness) as part of the Agile *Definition of Done (DoD)*.
4. **Gate 4 — Executive Sign-Off & Continuous Monitoring (`03-iso42001-controls/`):** Verify human-in-the-loop escalation paths, drift thresholds, and audit logging prior to production release.

---

## Key Takeaways for Risk & Engineering Teams
* **Measurable Controls:** Every policy requirement is paired with either an auditable operational owner or an automated technical test case.
* **Audit-Ready Traceability:** Outputs structured JSON/Markdown compliance reports ready for second-line risk review and internal audit challenge.
