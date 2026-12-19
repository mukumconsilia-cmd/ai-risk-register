# AI Risk Assessment: T and A Technology LLC

> **Note:** T and A Technology LLC is a hypothetical company. All risks, owners, systems, scores and dates are fictitious and were created for demonstration. The frameworks and regulations cited are real.

| | |
| --- | --- |
| **Document** | AI Risk Assessment, version 1.0 |
| **Assessment date** | 19 December 2026 |
| **Prepared for** | AI Governance Committee, T and A Technology LLC |
| **Source data** | [`risk-register.csv`](../risk-register.csv) and [`T-and-A-AI-Risk-Register.xlsx`](../T-and-A-AI-Risk-Register.xlsx) (17 risks, last reviews from 25 Sep to 5 Nov 2026) |
| **Frameworks** | NIST AI Risk Management Framework (AI RMF 1.0), ISO/IEC 42001:2023, EU AI Act (Regulation (EU) 2024/1689, as amended by the AI Omnibus, Regulation (EU) 2026/1744), GDPR |
| **Next full assessment** | June 2027, or sooner after a material change (see [Section 12](#12-review-and-sign-off)) |

## Contents

1. [Executive summary](#1-executive-summary)
2. [Scope](#2-scope)
3. [Methodology](#3-methodology)
4. [AI system context and regulatory classification](#4-ai-system-context-and-regulatory-classification)
5. [Risk profile](#5-risk-profile)
6. [Top risks](#6-top-risks)
7. [Controls](#7-controls)
8. [Risk ownership](#8-risk-ownership)
9. [Residual risk and appetite](#9-residual-risk-and-appetite)
10. [Framework alignment](#10-framework-alignment)
11. [Findings and recommendations](#11-findings-and-recommendations)
12. [Review and sign-off](#12-review-and-sign-off)
13. [Appendix A: Full risk register summary](#appendix-a-full-risk-register-summary)
14. [Appendix B: Scoring scales](#appendix-b-scoring-scales)

---

## 1. Executive summary

T and A Technology LLC ("T and A") builds and uses AI across six systems: a client chatbot, a client risk-scoring model, an internal resume screener, a client demand forecaster, a third-party contract summarizer and an internal coding assistant. This assessment evaluates the 17 AI risks in the firm's register, the controls applied to them and the risk that remains.

**Overall position: moderate and improving, with two risks outside appetite.**

- **Controls cut total exposure roughly in half.** The sum of all inherent scores is 203; after controls it is 106, a 48% reduction. Before controls, 10 of 17 risks were High or Critical. After controls, 2 are High and none is Critical.
- **Two risks remain outside the risk appetite (residual score above 8) and need escalation:**
  - **AI-004, shadow AI data leakage** (residual 12, High). DLP and the approved-tools rollout are not finished.
  - **AI-009, EU AI Act non-compliance** (residual 12, High). The AI Omnibus moved the deadline for stand-alone high-risk systems to 2 December 2027, which buys time but does not reduce the gap. Chatbot transparency duties under Article 50 already apply.
- **Three risks sit exactly at the appetite line (residual 8):** AI-001 chatbot hallucinations, AI-002 prompt injection and AI-003 hiring bias. Any slip in their controls takes them outside appetite. Two of them are still in treatment.
- **Governance hygiene needs attention.** Two High risks (AI-004, AI-009) are past their 30-day review dates, and AI-002 passed its 15 December 2026 treatment target while still "In Treatment".
- **Controls mostly lower likelihood, not impact.** For 8 of 17 risks the impact score does not change after controls. Severe events remain severe if prevention fails, so detection, response and recovery controls deserve more weight.

**Priority actions (detail in [Section 11](#11-findings-and-recommendations)):**

1. Finish DLP enforcement and the approved enterprise AI tool rollout by 31 January 2027 (AI-004).
2. Complete the EU AI Act classification and gap assessment for all client-facing systems, starting with TalentMatch and RiskLens, by 31 March 2027 (AI-009).
3. Confirm AI-002 prompt-injection controls are in place with a red-team retest, and set a new target date.
4. Bring overdue reviews current and add an automated overdue-review flag to the register.
5. Stand up an AI incident response playbook so impact, not only likelihood, is reduced.

---

## 2. Scope

### 2.1 In scope

| AI system | Type | Role of T and A | Users / affected parties |
| --- | --- | --- | --- |
| **TA-Assist** | Generative AI chatbot (third-party LLM, retrieval-augmented) | Provider of the chatbot to clients; deployer of the underlying model | Clients and their staff |
| **RiskLens** | Machine-learning risk-scoring model (ensemble) | Developer and provider | Clients; entities that are scored |
| **TalentMatch** | Resume screening model | Developer and deployer (internal) | Job candidates, recruiters |
| **ForecastIQ** | Demand forecasting model | Developer and provider | Clients |
| **DocuSense** | LLM contract summarization (third-party model) | Deployer | Consultants, clients |
| **AI coding assistant** | Third-party code generation tool | Deployer (internal) | Developers; indirectly clients using the code |
| **Shadow AI** | Unapproved public generative AI tools | Not sanctioned | Staff, clients whose data is exposed |

The assessment covers the full AI life cycle where T and A has control: data sourcing, model development, validation, deployment, operation, monitoring, third-party dependencies and retirement. It also covers enterprise-wide governance risks (inventory, literacy, human oversight).

### 2.2 Out of scope

- General IT and cybersecurity risks with no AI-specific element. These sit in the enterprise risk register and the ISMS.
- The internal design of third-party foundation models. T and A assesses these through vendor due diligence (AI-006, AI-010), not direct testing.
- Clients' own downstream use of T and A outputs, beyond what T and A's contracts and documentation control.

### 2.3 Assumptions

- Control descriptions in the register reflect what has been designed. Where a risk's status is "Open" or "In Treatment", the residual score is a **target** that depends on those controls being completed and working.
- T and A has EU clients, so the EU AI Act applies to systems placed on the EU market or whose outputs are used in the EU.
- The firm hires in jurisdictions where automated employment decision tool rules (such as NYC Local Law 144) can apply.

---

## 3. Methodology

### 3.1 Process

The assessment follows the risk process in ISO/IEC 42001 clauses 6.1.2 (AI risk assessment), 6.1.3 (AI risk treatment) and 8.2–8.3 (operation), and the NIST AI RMF functions:

| Step | What was done | NIST AI RMF | ISO/IEC 42001 |
| --- | --- | --- | --- |
| 1. Establish context | Set scope, systems, stakeholders, risk appetite and criteria | GOVERN 1, MAP 1 | Clauses 4, 6.1.1 |
| 2. Identify risks | Workshops with system owners; review of the AI inventory; threat lists (OWASP LLM Top 10) | MAP 1–5 | 6.1.2, 8.2 |
| 3. Analyze risks | Rate likelihood and impact on 1–5 scales; record cause, event and consequence | MEASURE 1–2 | 6.1.2 |
| 4. Evaluate risks | Compare score against levels and appetite; rank | MEASURE 2, MANAGE 1 | 6.1.2 |
| 5. Treat risks | Choose Mitigate / Transfer / Avoid / Accept; design controls; rescore residual risk | MANAGE 1–4 | 6.1.3, 8.3, Annex A |
| 6. Monitor and review | Assign owners, KRIs, target and review dates; report to the AI Governance Committee | MANAGE 4, GOVERN 1.5 | 9.1, 9.3, 10 |

### 3.2 Scoring: likelihood × impact

**Risk score = Likelihood (1–5) × Impact (1–5)**, giving a score from 1 to 25. Full scale definitions are in [Appendix B](#appendix-b-scoring-scales).

- **Likelihood** is the chance the event happens in the next 12 months, from Rare (under 5%) to Almost certain (over 80%).
- **Impact** is the worst credible consequence across financial, client, regulatory, individual-harm and reputational dimensions, from Negligible (under $10K, internal only) to Severe (over $1M, fines, lawsuits or discrimination at scale).
- **Inherent risk** is scored assuming no AI-specific controls. **Residual risk** is scored assuming the listed controls are in place and working.

### 3.3 Risk levels and required response

| Score | Level | Required response | Review cycle |
| --- | --- | --- | --- |
| 20–25 | **Critical** | Escalate to the CEO within 24 hours; treat immediately | 30 days |
| 12–19 | **High** | Treatment plan within 30 days; reported monthly to the AI Governance Committee | 30 days |
| 6–11 | **Medium** | Treat, or accept with risk owner sign-off | 90 days |
| 1–5 | **Low** | Accept and monitor | 180 days |

### 3.4 Risk appetite

The AI Governance Committee has set the **maximum acceptable residual score at 8**. Any risk with a residual score above 8 is outside appetite and must be escalated, regardless of its level. A score of 8 is within appetite but has no margin.

### 3.5 Treatment options

| Option | Meaning |
| --- | --- |
| **Mitigate** | Add or strengthen controls to reduce likelihood or impact |
| **Transfer** | Shift part of the risk through contracts, SLAs or insurance |
| **Avoid** | Stop or redesign the activity |
| **Accept** | Keep the risk with documented sign-off from the owner or committee |

### 3.6 Limitations

- Scores are expert judgments, not statistical estimates. They are calibrated by the scale definitions and reviewed by the committee, but two assessors may differ by one point.
- A single impact score combines several harm types. Harm to individuals (for example, discriminatory hiring) is weighted at the top of the scale even when the direct financial cost is low.
- Residual scores for risks still in treatment describe the planned state, not the current state.

---

## 4. AI system context and regulatory classification

The table below gives a **preliminary** EU AI Act classification. Confirming it is the first deliverable of the AI-009 treatment plan.

| AI system | Likely EU AI Act category | Basis | Key obligations | Related risks |
| --- | --- | --- | --- | --- |
| **TalentMatch** | **High-risk** | Annex III, point 4 (employment: recruitment and selection) | Risk management, data governance, technical documentation, logging, human oversight, accuracy and robustness (Arts. 9–15); deployer duties (Art. 26) | AI-003, AI-009, AI-012 |
| **RiskLens** | **To be determined; possibly high-risk** | High-risk if used to evaluate the creditworthiness of natural persons (Annex III, point 5(b)); otherwise minimal risk | If high-risk: as above, plus explanation rights for affected persons (Art. 86) | AI-005, AI-008, AI-009, AI-014 |
| **TA-Assist** | **Limited risk (transparency)** | Interacts directly with people | Tell users they are interacting with AI (Art. 50), applying since 2 August 2026 | AI-001, AI-002, AI-016, AI-017 |
| **DocuSense** | Limited or minimal risk | Generates text summaries for professionals | Art. 50 duties where outputs are published as AI-generated text; vendor GPAI documentation | AI-006, AI-010 |
| **ForecastIQ** | Minimal risk | Business demand forecasting | Voluntary codes; AI literacy (Art. 4) | AI-007 |
| **AI coding assistant** | Minimal risk | Internal developer tool | AI literacy (Art. 4) | AI-011 |

**Key dates.** Under the AI Omnibus (Regulation (EU) 2026/1744, in force 27 July 2026), obligations for stand-alone high-risk systems in Annex III now apply from **2 December 2027**, and for high-risk systems in Annex I products from 2 August 2028. Prohibited practices (since February 2025), general-purpose AI model duties (since August 2025) and Article 50 transparency duties (since 2 August 2026) are already in effect. The Omnibus also softened the AI literacy duty in Article 4 to taking measures that support sufficient literacy.

---

## 5. Risk profile

### 5.1 Risks by level

| Level | Inherent | Residual |
| --- | :-: | :-: |
| Critical | 2 | 0 |
| High | 8 | 2 |
| Medium | 6 | 8 |
| Low | 1 | 7 |
| **Total** | **17** | **17** |

### 5.2 Heat maps

**Inherent risk** (number of risks before controls)

| Likelihood ↓ / Impact → | 1 Negligible | 2 Minor | 3 Moderate | 4 Major | 5 Severe |
| --- | :-: | :-: | :-: | :-: | :-: |
| **5 Almost certain** | | | | | |
| **4 Likely** | | | 2 | 1 | 2 |
| **3 Possible** | | | 3 | 3 | 2 |
| **2 Unlikely** | | 1 | | 2 | 1 |
| **1 Rare** | | | | | |

**Residual risk** (number of risks after controls)

| Likelihood ↓ / Impact → | 1 Negligible | 2 Minor | 3 Moderate | 4 Major | 5 Severe |
| --- | :-: | :-: | :-: | :-: | :-: |
| **5 Almost certain** | | | | | |
| **4 Likely** | | | | | |
| **3 Possible** | | | | 2 | |
| **2 Unlikely** | | 3 | 5 | 3 | |
| **1 Rare** | | | 1 | 2 | 1 |

The residual map shifts down (lower likelihood) far more than it shifts left (lower impact). Eight residual risks still carry Major or Severe impact.

### 5.3 Risks by AI system

| AI system | Risks | Highest inherent | Highest residual |
| --- | :-: | --- | --- |
| TA-Assist (incl. shared with DocuSense) | 5 | 20 Critical (AI-002) | 8 Medium (AI-001, AI-002) |
| RiskLens | 3 | 12 High (AI-005, AI-008) | 6 Medium (AI-005, AI-008) |
| TalentMatch | 1 | 15 High (AI-003) | 8 Medium (AI-003) |
| ForecastIQ | 1 | 8 Medium (AI-007) | 4 Low |
| DocuSense (incl. marketing) | 1 (+1 shared) | 8 Medium (AI-010) | 4 Low |
| AI coding assistant | 1 | 12 High (AI-011) | 6 Medium |
| Shadow AI (public tools) | 1 | 20 Critical (AI-004) | **12 High (outside appetite)** |
| Cross-system / enterprise-wide | 4 | 15 High (AI-009) | **12 High (outside appetite)** |

TA-Assist carries the most risks and the highest client exposure. The two risks outside appetite are both cross-cutting rather than tied to a single model, which points to governance and compliance gaps rather than technical ones.

### 5.4 Risks by category

| Category | Risks | Residual levels |
| --- | --- | --- |
| Security | AI-002, AI-007, AI-011, AI-014 | Medium, Low, Medium, Low |
| Accuracy & Reliability | AI-001, AI-005 | Medium, Medium |
| Privacy | AI-004, AI-016 | **High**, Medium |
| Governance | AI-013, AI-015 | Low, Low |
| Fairness & Bias | AI-003 | Medium |
| Transparency & Explainability | AI-008 | Medium |
| Regulatory Compliance | AI-009 | **High** |
| Legal / IP | AI-010 | Low |
| Human Oversight | AI-012 | Low |
| Third-Party / Supply Chain | AI-006 | Medium |
| Operational Resilience | AI-017 | Low (accepted) |

---

## 6. Top risks

The top risks are the five with an inherent score of 15 or more. Together they account for 86 of the 203 inherent points (42%), and they include both risks outside appetite and all three risks at the appetite line.

| Rank | ID | Risk | Owner | Inherent | Residual | Appetite |
| :-: | --- | --- | --- | :-: | :-: | --- |
| 1 | AI-004 | Staff paste confidential client data into public AI tools | Privacy Officer | 20 Critical | **12 High** | **Outside** |
| 2 | AI-009 | Non-compliance with EU AI Act obligations | Compliance Lead | 15 High | **12 High** | **Outside** |
| 3 | AI-002 | Prompt injection exposes internal data through the chatbot | CISO | 20 Critical | 8 Medium | At limit |
| 4 | AI-001 | Chatbot hallucinations give clients wrong guidance | Head of Data Science | 16 High | 8 Medium | At limit |
| 5 | AI-003 | Bias in automated resume screening | HR Director | 15 High | 8 Medium | At limit |

### 6.1 AI-004: Shadow AI data leakage (outside appetite)

| | |
| --- | --- |
| **Description** | *Cause:* no approved AI tool and no clear policy. *Event:* consultants paste client contracts or personal data into free public chatbots. *Consequence:* confidentiality breach, contract violations and privacy fines. |
| **Owner** | Kwame Mensah, Privacy Officer |
| **Inherent** | L4 × I5 = **20 Critical** |
| **Controls** | Acceptable AI use policy; approved enterprise AI tools only; DLP rules blocking uploads to unapproved AI sites; mandatory staff training |
| **Residual** | L3 × I4 = **12 High**, outside appetite |
| **Status** | In Treatment; target 31 Dec 2026; **review overdue since 5 Dec 2026** |
| **KRI** | DLP alerts for AI sites per month; share of staff who completed AI use training |
| **Frameworks** | NIST AI RMF GOVERN 1.1; ISO/IEC 42001 Annex A.2, A.7; GDPR Arts. 5, 32 |

**Assessment.** This is the highest-exposure risk in the register. Likelihood stays at 3 because the policy exists but the two controls that change behavior (an approved tool people prefer, and DLP blocking) are not fully deployed. Policy and training alone rarely stop shadow AI when the approved alternative is slower or missing. The 31 December target is unlikely to be met given the overdue review.

**To bring it within appetite (residual ≤ 8):** reach L2 by (a) giving every consultant access to an approved enterprise AI tool with data-retention and no-training terms, (b) enforcing DLP in block mode (not alert-only) on managed devices and browsers, and (c) showing two consecutive months of falling DLP AI-site alerts with over 95% training completion. Expected residual: L2 × I4 = 8.

### 6.2 AI-009: EU AI Act non-compliance (outside appetite)

| | |
| --- | --- |
| **Description** | *Cause:* EU obligations are new and still being phased in. *Event:* a system used by EU clients is found to lack required documentation or oversight. *Consequence:* fines, forced withdrawal from the EU market and client churn. |
| **Owner** | Elena Ruiz, Compliance Lead |
| **Inherent** | L3 × I5 = **15 High** |
| **Controls** | Classify each AI system against EU AI Act risk tiers; gap assessment; technical documentation for high-risk systems; legal review of EU client contracts |
| **Residual** | L3 × I4 = **12 High**, outside appetite |
| **Status** | In Treatment; target 30 Jun 2027; **review overdue since 3 Dec 2026** |
| **KRI** | High-risk systems without a completed gap assessment |
| **Frameworks** | EU AI Act Arts. 9, 11, 17; ISO/IEC 42001 clause 6.1; NIST AI RMF GOVERN 1.1 |

**Assessment.** Controls so far lower impact (through contract review) but not likelihood, because no system has been formally classified. The AI Omnibus pushed the Annex III high-risk deadline to 2 December 2027, so the 30 June 2027 target leaves about five months of buffer. Transparency duties for TA-Assist (Art. 50) and AI literacy (Art. 4) are already in force, so part of this risk is live today. TalentMatch is very likely high-risk, and RiskLens may be.

**To bring it within appetite:** complete classification of all six systems by 31 January 2027; finish gap assessments for TalentMatch and RiskLens by 31 March 2027; confirm Art. 50 disclosures on TA-Assist now. Expected residual: L2 × I4 = 8 once classification and the two gap assessments are done.

### 6.3 AI-002: Prompt injection through the chatbot (at the appetite limit)

| | |
| --- | --- |
| **Description** | *Cause:* malicious instructions hidden in user input or retrieved documents. *Event:* the chatbot ignores its guardrails and reveals internal or other clients' data. *Consequence:* data breach, breach-notification duties, loss of client trust. |
| **Owner** | Marcus Lee, CISO |
| **Inherent** | L4 × I5 = **20 Critical** |
| **Controls** | Input and output filtering; system prompt isolation; least-privilege access for connected tools; quarterly AI red-team exercise; prompt and response logging to the SIEM |
| **Residual** | L2 × I4 = **8 Medium**, at the appetite limit |
| **Status** | In Treatment; **target date 15 Dec 2026 has passed** |
| **KRI** | Any successful red-team bypass; blocked injection attempts per week trending up |
| **Frameworks** | NIST AI RMF MEASURE 2.7; OWASP Top 10 for LLM Apps (LLM01); EU AI Act Art. 15 |

**Assessment.** Prompt injection has no complete technical fix, so the residual rests on layered controls and on limiting what the chatbot can reach. The most important control here is least privilege: if TA-Assist cannot retrieve another client's data, a successful injection cannot leak it. Because the target date has passed with the risk still in treatment, the residual of 8 is not yet proven.

**Actions:** confirm which controls are live; run a red-team retest focused on indirect injection through retrieved documents; enforce per-client data segregation in the retrieval layer (which would lower impact to 3); set a new target date.

### 6.4 AI-001: Chatbot hallucinations (at the appetite limit)

| | |
| --- | --- |
| **Description** | *Cause:* the LLM produces plausible but unsupported answers. *Event:* TA-Assist gives a client incorrect technical or compliance guidance. *Consequence:* the client acts on bad advice, leading to a contract dispute and reputational harm. |
| **Owner** | Priya Nair, Head of Data Science |
| **Inherent** | L4 × I4 = **16 High** |
| **Controls** | Retrieval-augmented generation limited to an approved knowledge base; confidence threshold with handoff to a human consultant; weekly sampled output review; on-screen AI disclaimer |
| **Residual** | L2 × I4 = **8 Medium**, at the appetite limit |
| **Status** | In Treatment; target 31 Jan 2027 |
| **KRI** | Hallucination rate above 2% in the weekly 200-response sample |
| **Frameworks** | NIST AI RMF MEASURE 2.5; ISO/IEC 42001 Annex A.6; EU AI Act Art. 50 |

**Assessment.** Controls reduce frequency but not impact: one wrong compliance answer acted on by a client is still a Major event. The on-screen disclaimer also meets part of the Art. 50 transparency duty.

**Actions:** add citations to source documents in every answer so users can check them; restrict TA-Assist from giving definitive legal or compliance conclusions (route these to a consultant); review client terms for limitation of liability on AI outputs. These could lower impact to 3.

### 6.5 AI-003: Bias in resume screening (at the appetite limit)

| | |
| --- | --- |
| **Description** | *Cause:* historical hiring data reflects past bias. *Event:* TalentMatch ranks qualified candidates from protected groups lower. *Consequence:* discriminatory hiring outcomes, legal claims and regulatory penalties. |
| **Owner** | Sofia Chen, HR Director |
| **Inherent** | L3 × I5 = **15 High** |
| **Controls** | Annual independent bias audit; adverse impact ratio monitoring by demographic group; human review of every automated rejection; candidate notice and alternative process |
| **Residual** | L2 × I4 = **8 Medium**, at the appetite limit |
| **Status** | Monitoring; next review 13 Jan 2027 |
| **KRI** | Adverse impact ratio below 0.80 (four-fifths rule) for any group |
| **Frameworks** | NIST AI RMF MEASURE 2.11; EU AI Act Annex III (employment, high-risk); NYC Local Law 144 |

**Assessment.** The control set is strong and matches NYC Local Law 144 practice. The remaining concerns are that human review of every rejection can become a rubber stamp (see AI-012, automation bias), and that the four-fifths rule can miss bias in small groups or at intersections. As a likely high-risk system, TalentMatch will need full EU AI Act documentation by 2 December 2027.

**Actions:** track reviewer override rates (a near-zero override rate suggests rubber-stamping); add intersectional analysis to the bias audit; make TalentMatch the first system in the AI-009 gap assessment.

---

## 7. Controls

### 7.1 Control themes

The register applies 62 individual controls across 17 risks. They group into nine themes:

| Control theme | Examples in the register | Risks | NIST AI RMF | ISO/IEC 42001 Annex A |
| --- | --- | --- | --- | --- |
| **Policy and acceptable use** | Acceptable AI use policy; approved-tools list; IP reproduction rule | AI-004, AI-010 | GOVERN 1 | A.2 Policies |
| **Inventory and intake** | Central AI inventory; use-case intake form; quarterly attestation; SaaS discovery | AI-013 | GOVERN 1.6 | A.4, A.6 |
| **Training and literacy** | Role-based AI literacy; secure coding; AI use training | AI-004, AI-011, AI-015 | GOVERN 2.2 | Clause 7.2, A.4 |
| **Human oversight** | Human-in-the-loop sign-off; handoff to consultants; human review of rejections | AI-001, AI-003, AI-010, AI-012 | GOVERN 3.2, MAP 3.5 | A.9 |
| **Model validation and monitoring** | Drift monitoring (PSI); champion-challenger; sampled output review; bias audit | AI-001, AI-003, AI-005 | MEASURE 2, MANAGE 4.1 | A.6 |
| **Explainability and documentation** | SHAP reason codes; model cards; client-facing documentation | AI-005, AI-008, AI-009 | MEASURE 2.8–2.9 | A.6, A.8 |
| **Security engineering** | Input/output filtering; least privilege; red-teaming; SAST; encryption; rate limiting | AI-002, AI-007, AI-011, AI-014 | MEASURE 2.7 | A.6, A.7 |
| **Data governance and privacy** | DLP; PII redaction; 30-day retention; DPIA; data provenance | AI-004, AI-007, AI-016 | MEASURE 2.10 | A.7, A.5 |
| **Third-party management** | SLAs and credits; vendor AI assessment; fallback model; exit plan; IP indemnity | AI-006, AI-010, AI-017 | GOVERN 6, MANAGE 3 | A.10 |

### 7.2 Control effectiveness observations

1. **Preventive controls dominate.** Most controls aim to stop an event from happening. Few reduce harm once it happens. This is why impact is unchanged for 8 of 17 risks. There is no AI-specific incident response control in the register.
2. **Several key controls are not yet operating.** Seven risks are "In Treatment" and two are "Open". Their residual scores assume controls that are still being built. The most material are DLP (AI-004), system classification (AI-009) and prompt-injection controls (AI-002).
3. **Human review controls need their own monitoring.** AI-001, AI-003 and AI-012 rely on people checking AI output. Without measures such as override rates or audit sampling, these controls can decay quietly.
4. **KRIs are well defined.** Every risk has a measurable KRI with a threshold. The next step is to report KRI values alongside scores so the committee sees trends, not only ratings.
5. **Control testing is not recorded.** The register lists controls but not when each was last tested or by whom. ISO/IEC 42001 clause 9.1 expects evidence that controls are effective.

---

## 8. Risk ownership

Every risk has a named owner at leadership level. No single person carries the program.

| Owner | Risks owned | Outside appetite | Open or in treatment | Risks |
| --- | :-: | :-: | :-: | --- |
| Dana Brooks, CTO | 4 | 0 | 3 | AI-006, AI-011, AI-013, AI-017 |
| Marcus Lee, CISO | 3 | 0 | 1 | AI-002, AI-007, AI-014 |
| Priya Nair, Head of Data Science | 2 | 0 | 1 | AI-001, AI-005 |
| Elena Ruiz, Compliance Lead | 2 | **1** | 1 | AI-009, AI-010 |
| Kwame Mensah, Privacy Officer | 2 | **1** | 2 | AI-004, AI-016 |
| James Okafor, VP Client Delivery | 2 | 0 | 1 | AI-008, AI-012 |
| Sofia Chen, HR Director | 2 | 0 | 0 | AI-003, AI-015 |

### 8.1 Governance roles

| Role | Accountability |
| --- | --- |
| **CEO** | Receives Critical escalations within 24 hours; approves risk appetite |
| **AI Governance Committee** | Sets appetite; approves treatment plans and risk acceptances; receives monthly reporting on High risks and any risk outside appetite |
| **Risk owners** | Own treatment plans, KRIs and review dates; report status to the committee |
| **Control owners** | Operate and evidence individual controls (may differ from risk owners) |
| **Internal audit / second line** | Tests control effectiveness independently; reviews this assessment annually |

**Observation.** The CISO's risks (AI-002) and the Privacy Officer's risks (AI-004, AI-016) share technical controls (DLP, logging, redaction). Joint ownership of those controls should be written down so that delivery does not fall between teams.

---

## 9. Residual risk and appetite

### 9.1 Residual position

| Residual band | Count | Risks |
| --- | :-: | --- |
| **Outside appetite (> 8)** | 2 | AI-004 (12), AI-009 (12) |
| **At appetite limit (= 8)** | 3 | AI-001, AI-002, AI-003 |
| **Within appetite (6–7)** | 5 | AI-005, AI-006, AI-008, AI-011, AI-016 |
| **Low (≤ 5)** | 7 | AI-007, AI-010, AI-012, AI-013, AI-014, AI-015, AI-017 |

### 9.2 Inherent to residual movement

| ID | Inherent | Residual | Change | What moved |
| --- | :-: | :-: | :-: | --- |
| AI-002 | 20 | 8 | −12 | Likelihood −2, impact −1 |
| AI-001 | 16 | 8 | −8 | Likelihood −2 |
| AI-013 | 12 | 4 | −8 | Likelihood −2, impact −1 |
| AI-004 | 20 | 12 | −8 | Likelihood −1, impact −1 |
| AI-003 | 15 | 8 | −7 | Likelihood −1, impact −1 |
| AI-011 | 12 | 6 | −6 | Likelihood −2 |
| AI-015 | 9 | 3 | −6 | Likelihood −2 |
| AI-005 | 12 | 6 | −6 | Likelihood −1, impact −1 |
| AI-008 | 12 | 6 | −6 | Likelihood −1, impact −1 |
| AI-016 | 12 | 6 | −6 | Likelihood −1, impact −1 |
| AI-014 | 10 | 5 | −5 | Likelihood −1 |
| AI-012 | 9 | 4 | −5 | Likelihood −1, impact −1 |
| AI-007 | 8 | 4 | −4 | Likelihood −1 |
| AI-010 | 8 | 4 | −4 | Likelihood −1 |
| AI-009 | 15 | 12 | −3 | Impact −1 only |
| AI-006 | 9 | 6 | −3 | Likelihood −1 |
| AI-017 | 4 | 4 | 0 | Accepted, no change |

AI-009 shows the smallest reduction of any treated risk, which matches its status: the core controls (classification and gap assessment) have not been delivered.

### 9.3 Accepted risk

**AI-017** (lower-quality fallback model during outages, residual 4 Low) is formally accepted by the AI Governance Committee. A premium backup would cost more than the benefit, and a status banner tells users when the fallback is active. The acceptance should be revisited if AI-006 (single-provider dependency) gets worse, for example if provider uptime falls below 99.5% in any month, because more time on the fallback raises AI-017's likelihood.

### 9.4 Residual risk statement

With the planned controls in place, T and A's AI risk is **moderate**. It is **outside appetite in two areas, shadow AI and EU AI Act readiness**, both owned and in treatment. The committee should formally note these exceptions, confirm the treatment plans and dates in [Section 11](#11-findings-and-recommendations), and continue monthly reporting until both are at or below 8.

---

## 10. Framework alignment

### 10.1 NIST AI RMF 1.0

| Function | How this assessment and the register address it | Gaps |
| --- | --- | --- |
| **GOVERN** | Risk appetite and levels set by the committee (1.3); named owners (2.1); AI literacy (2.2, AI-015); inventory (1.6, AI-013); third-party policies (6.1, AI-006) | No documented AI incident response process (4.3); no recorded process to decommission AI systems safely (1.7) |
| **MAP** | Context and intended use per system ([Section 4](#4-ai-system-context-and-regulatory-classification)); cause-event-consequence analysis; IP risks of third-party components (4.1, AI-010) | Affected-party impacts (MAP 5.1) are not assessed separately for job candidates and scored entities |
| **MEASURE** | Defined KRIs for every risk; validity (2.5), security (2.7), explainability (2.9), privacy (2.10) and fairness (2.11) all covered | Control effectiveness testing not recorded (2.13 / 4.2); no feedback channel from end users or affected people (3.3) |
| **MANAGE** | Treatment choices, residual scoring and review cycles (1.1–1.4); third-party risk monitoring (3.1); post-deployment monitoring (4.1) | Incident communication and recovery (4.3) not covered |

### 10.2 ISO/IEC 42001:2023

| Clause / control | Coverage | Status |
| --- | --- | --- |
| **4 Context**: scope of the AI management system | [Section 2](#2-scope) defines scope and systems | Partially met: scope not yet formally approved as the AIMS scope |
| **5 Leadership**: AI policy, roles | Acceptable AI use policy; AI Governance Committee; named owners | Met |
| **6.1.2 AI risk assessment** | Documented method, criteria and results (this document and the register) | Met |
| **6.1.3 AI risk treatment** | Treatment options, controls and residual risk per risk | Partially met: **no Statement of Applicability** comparing chosen controls with Annex A |
| **6.1.4 AI system impact assessment** | DPIA for TA-Assist (AI-016); bias audit for TalentMatch | Partially met: no AI system impact assessment for RiskLens or TalentMatch covering individuals and society |
| **7.2 Competence** | Role-based AI literacy training (AI-015) | Met |
| **8.2–8.3 Operation** | Assessments and treatment run on defined review cycles | Partially met: two High-risk reviews overdue |
| **9.1 Monitoring and measurement** | KRIs defined for all risks | Partially met: KRI values and control tests not recorded |
| **9.2–9.3 Internal audit and management review** | Monthly committee reporting for High risks | Not evidenced: no internal audit of the AIMS yet |
| **10 Improvement** | Status tracking and review dates | Partially met: no corrective-action log |
| **Annex A** | A.2 policies, A.4 resources, A.6 life cycle, A.7 data, A.9 use, A.10 third parties are mapped in the register | A.3 internal organization (reporting of concerns), A.5 impact assessment and A.8 information for interested parties are thinly covered |

### 10.3 Other frameworks

| Framework | Relevance | Related risks |
| --- | --- | --- |
| **EU AI Act** | High-risk obligations (TalentMatch, possibly RiskLens) from 2 Dec 2027; Art. 50 transparency and Art. 4 literacy apply now | AI-001, AI-002, AI-003, AI-008, AI-009, AI-012, AI-015 |
| **GDPR** | Lawful basis, minimization and retention for prompts and logs; Art. 22 automated decisions; Art. 35 DPIA | AI-004, AI-008, AI-016 |
| **NYC Local Law 144** | Annual independent bias audit and candidate notice for automated employment decision tools | AI-003 |
| **OWASP Top 10 for LLM Applications** | Prompt injection, sensitive information disclosure, insecure output handling | AI-002, AI-011 |
| **NIST SP 800-218 (SSDF)** | Secure development for AI-assisted code | AI-011 |

---

## 11. Findings and recommendations

### 11.1 Findings

| # | Finding | Evidence | Severity |
| :-: | --- | --- | --- |
| F1 | Two risks are outside appetite | AI-004 and AI-009 residual 12 | High |
| F2 | Reviews for both out-of-appetite risks are overdue | AI-004 due 5 Dec 2026; AI-009 due 3 Dec 2026 | High |
| F3 | A Critical-inherent risk has passed its treatment target | AI-002 target 15 Dec 2026, still In Treatment | High |
| F4 | Three risks have no margin to appetite | AI-001, AI-002, AI-003 at residual 8 | Medium |
| F5 | Controls lower likelihood more than impact; no AI incident response | Impact unchanged in 8 of 17 risks | Medium |
| F6 | EU AI Act system classification not complete | AI-009 KRI; no system formally classified | Medium |
| F7 | Control effectiveness is not evidenced | No last-tested date or tester in the register | Medium |
| F8 | ISO/IEC 42001 artefacts missing | No Statement of Applicability, AI system impact assessments or internal audit | Medium |
| F9 | Register does not flag overdue items | Review and target dates are tracked but not compared with today | Low |

### 11.2 Recommendations

Dates assume the assessment is accepted by the committee in January 2027.

**Immediate (by 31 January 2027)**

| # | Recommendation | Addresses | Owner | Target |
| :-: | --- | --- | --- | --- |
| R1 | Complete DLP enforcement in block mode for unapproved AI sites and give all consultants an approved enterprise AI tool with no-training and retention terms | AI-004, F1 | Privacy Officer with CISO | 31 Jan 2027 |
| R2 | Hold the overdue reviews for AI-004 and AI-009, record updated scores, and reset review dates | F2 | Privacy Officer; Compliance Lead | 15 Jan 2027 |
| R3 | Confirm which AI-002 controls are live, run a red-team retest on indirect prompt injection, and set a new target date | AI-002, F3 | CISO | 31 Jan 2027 |
| R4 | Classify all six AI systems under the EU AI Act and confirm Art. 50 disclosure on TA-Assist | AI-009, F6 | Compliance Lead | 31 Jan 2027 |
| R5 | Add an "Overdue?" column to the register that flags passed target and review dates | F9 | CTO | 31 Jan 2027 |

**Short term (by 31 March 2027)**

| # | Recommendation | Addresses | Owner | Target |
| :-: | --- | --- | --- | --- |
| R6 | Complete EU AI Act gap assessments for TalentMatch and RiskLens, then start technical documentation (Arts. 9–15) | AI-009, AI-003, AI-008 | Compliance Lead with Head of Data Science | 31 Mar 2027 |
| R7 | Write an AI incident response playbook covering hallucination, data leakage, bias and model compromise, with client notification steps, and run one tabletop exercise | F5, NIST MANAGE 4.3 | CISO with VP Client Delivery | 31 Mar 2027 |
| R8 | Enforce per-client data segregation in TA-Assist retrieval and add source citations to every answer | AI-001, AI-002, F4 | CTO with Head of Data Science | 31 Mar 2027 |
| R9 | Track reviewer override rates for TalentMatch rejections and for TA-Assist handoffs; add intersectional analysis to the bias audit | AI-003, AI-012, F4 | HR Director; VP Client Delivery | 31 Mar 2027 |
| R10 | Add "Control last tested", "Tested by" and "Result" fields to the register and test each Critical- or High-inherent risk's controls once | F7 | Risk owners; internal audit | 31 Mar 2027 |

**Medium term (by 30 June 2027)**

| # | Recommendation | Addresses | Owner | Target |
| :-: | --- | --- | --- | --- |
| R11 | Produce an ISO/IEC 42001 Statement of Applicability and AI system impact assessments for TalentMatch and RiskLens | F8 | Compliance Lead | 30 Jun 2027 |
| R12 | Run a first internal audit of the AI management system and a management review | F8 | Internal audit; AI Governance Committee | 30 Jun 2027 |
| R13 | Add register entries for gaps found in this assessment: AI incident response readiness, affected-person feedback and redress, and safe decommissioning of AI systems | Sections 10.1, 10.2 | CTO | 30 Jun 2027 |
| R14 | Repeat this assessment and compare residual scores with the targets set here | All | AI Governance Committee | 30 Jun 2027 |

### 11.3 Expected outcome

If R1–R4 and R6 are delivered on time, AI-004 and AI-009 should each fall to a residual of 8, bringing **all 17 risks within appetite by mid-2027**. R7 and R8 would lower impact for AI-001 and AI-002 and create margin below the appetite line.

---

## 12. Review and sign-off

This assessment is reviewed:

- **Every six months** in full, alongside the register.
- **Monthly** for any High risk or any risk outside appetite, through committee reporting.
- **On a trigger**, such as a new AI system or major model change, a significant AI incident, a breach of any KRI threshold, a new client sector or jurisdiction, or a material regulatory change (for example, further EU AI Act guidance or standards).

| Role | Name | Decision | Date |
| --- | --- | --- | --- |
| Chair, AI Governance Committee | | | |
| Chief Executive Officer | | | |
| Compliance Lead | Elena Ruiz | | |

---

## Appendix A: Full risk register summary

| ID | Risk | AI system | Category | Owner | Inh. L×I | Inh. score | Treatment | Res. L×I | Res. score | Appetite | Status |
| --- | --- | --- | --- | --- | :-: | :-: | --- | :-: | :-: | --- | --- |
| AI-001 | Chatbot hallucinations give clients wrong guidance | TA-Assist | Accuracy & Reliability | Head of Data Science | 4×4 | 16 High | Mitigate | 2×4 | 8 Medium | At limit | In Treatment |
| AI-002 | Prompt injection exposes internal data through the chatbot | TA-Assist | Security | CISO | 4×5 | 20 Critical | Mitigate | 2×4 | 8 Medium | At limit | In Treatment |
| AI-003 | Bias in automated resume screening | TalentMatch | Fairness & Bias | HR Director | 3×5 | 15 High | Mitigate | 2×4 | 8 Medium | At limit | Monitoring |
| AI-004 | Staff paste confidential client data into public AI tools | Shadow AI | Privacy | Privacy Officer | 4×5 | 20 Critical | Mitigate | 3×4 | **12 High** | **Outside** | In Treatment |
| AI-005 | Model drift degrades client risk scores | RiskLens | Accuracy & Reliability | Head of Data Science | 3×4 | 12 High | Mitigate | 2×3 | 6 Medium | Within | Monitoring |
| AI-006 | Dependence on a single third-party LLM provider | TA-Assist, DocuSense | Third-Party | CTO | 3×3 | 9 Medium | Transfer | 2×3 | 6 Medium | Within | Open |
| AI-007 | Training data poisoning in the forecasting pipeline | ForecastIQ | Security | CISO | 2×4 | 8 Medium | Mitigate | 1×4 | 4 Low | Within | Monitoring |
| AI-008 | Clients cannot get clear explanations of risk scores | RiskLens | Transparency | VP Client Delivery | 3×4 | 12 High | Mitigate | 2×3 | 6 Medium | Within | In Treatment |
| AI-009 | Non-compliance with EU AI Act obligations | All client-facing | Regulatory | Compliance Lead | 3×5 | 15 High | Mitigate | 3×4 | **12 High** | **Outside** | In Treatment |
| AI-010 | Generated content infringes third-party IP | DocuSense, marketing | Legal / IP | Compliance Lead | 2×4 | 8 Medium | Mitigate | 1×4 | 4 Low | Within | Monitoring |
| AI-011 | Insecure AI-generated code reaches production | Coding assistant | Security | CTO | 4×3 | 12 High | Mitigate | 2×3 | 6 Medium | Within | In Treatment |
| AI-012 | Consultants over-rely on AI outputs | All AI systems | Human Oversight | VP Client Delivery | 3×3 | 9 Medium | Mitigate | 2×2 | 4 Low | Within | Monitoring |
| AI-013 | Incomplete inventory of AI systems in use | Enterprise-wide | Governance | CTO | 4×3 | 12 High | Mitigate | 2×2 | 4 Low | Within | In Treatment |
| AI-014 | Theft of proprietary model weights | RiskLens | Security | CISO | 2×5 | 10 Medium | Mitigate | 1×5 | 5 Low | Within | Monitoring |
| AI-015 | Staff lack AI literacy for safe use | Enterprise-wide | Governance | HR Director | 3×3 | 9 Medium | Mitigate | 1×3 | 3 Low | Within | Closed |
| AI-016 | Chat logs keep personal data longer than policy allows | TA-Assist | Privacy | Privacy Officer | 3×4 | 12 High | Mitigate | 2×3 | 6 Medium | Within | Open |
| AI-017 | Fallback model gives lower-quality answers during outages | TA-Assist | Operational Resilience | CTO | 2×2 | 4 Low | Accept | 2×2 | 4 Low | Within | Accepted |

Full controls, KRIs, dates and framework mappings for each risk are in [`risk-register.csv`](../risk-register.csv).

## Appendix B: Scoring scales

**Likelihood**

| Rating | Likelihood | Definition |
| :-: | --- | --- |
| 1 | Rare | Less than 5% chance in the next 12 months |
| 2 | Unlikely | 5–25% chance in the next 12 months |
| 3 | Possible | 25–50% chance in the next 12 months |
| 4 | Likely | 50–80% chance in the next 12 months |
| 5 | Almost certain | Over 80% chance, or already happening |

**Impact**

| Rating | Impact | Definition |
| :-: | --- | --- |
| 1 | Negligible | Internal inconvenience only; no client or regulatory effect; under $10K |
| 2 | Minor | Limited client effect fixed internally; $10K–$50K |
| 3 | Moderate | Client-visible incident or complaint; contract review; $50K–$250K |
| 4 | Major | Regulatory inquiry, harm to individuals or loss of a key client; $250K–$1M |
| 5 | Severe | Regulatory fines, lawsuits, discrimination at scale or a reputational crisis; over $1M |
