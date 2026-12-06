---
type: framework
domain: meta
status: living-document
tags: [appsec, frameworks, principles]
---

# Core Frameworks

The frameworks that govern how every other page in this knowledge base should be read, written, and applied.

## Principal AppSec Decision-Making Framework

For every significant security problem, evaluate:

1. **Context:** What system, asset, or business process is involved?
2. **Threat:** Who could attack it, and through which attack paths?
3. **Risk:** What are the likelihood, exploitability, and business impact?
4. **Controls:** Which preventive, detective, and corrective controls are available?
5. **Trade-offs:** What are the engineering, operational, and financial implications?
6. **Scalability:** Can the solution be applied across the organization?
7. **Ownership:** Who is accountable for implementation and residual risk?
8. **Validation:** How will control effectiveness be demonstrated?
9. **Measurement:** How will risk reduction and adoption be measured?
10. **Continuous improvement:** How can the underlying problem be prevented from recurring?

## Knowledge Mastery Levels

| Level | Competency |
| ----- | ----------- |
| L0 | No knowledge |
| L1 | Understand the terminology and concepts |
| L2 | Explain the underlying technical mechanisms |
| L3 | Independently apply the knowledge |
| L4 | Design, evaluate, and challenge solutions |
| L5 | Establish organizational standards, teach others, and drive adoption |

**Target:** L4–L5 in core AppSec domains and sufficient depth in adjacent disciplines to make sound architectural and strategic decisions.

## Core Operating Principles

- Prioritize business risk over raw vulnerability counts.
- Eliminate vulnerability classes rather than repeatedly fixing individual instances.
- Prefer secure defaults over reliance on developer vigilance.
- Build reusable security capabilities instead of manual bottlenecks.
- Integrate security into existing engineering workflows.
- Validate security controls rather than assuming they work.
- Automate repeatable decisions where appropriate.
- Make security decisions evidence-based and defensible.
- Communicate risks in terms appropriate to the audience.
- Assign explicit ownership and accountability.
- Optimize for measurable risk reduction.
- Create organizational impact beyond individual contributions.

## Senior versus Principal thinking

The most important distinction throughout this knowledge base is the difference between solving an individual security problem and solving an organizational security problem.

| Area | Senior AppSec Engineer | Principal AppSec Engineer |
| ---- | --------------------- | ------------------------ |
| Vulnerabilities | Identifies and remediates SSRF | Establishes architectural controls to prevent SSRF across services |
| Threat modeling | Threat models an application | Establishes a scalable threat modeling methodology |
| Security testing | Configures SAST | Designs an organization-wide security testing strategy |
| Authorization | Identifies broken access controls | Establishes reusable authorization architectures |
| Risk management | Assesses individual findings | Defines contextual risk prioritization models |
| Secure development | Reviews source code | Builds secure development platforms and reusable controls |
| Metrics | Reports vulnerability counts | Measures control effectiveness and risk reduction |
| Leadership | Leads individual projects | Influences multiple teams and technical directions |
| Strategy | Executes a security roadmap | Defines and drives the security roadmap |
| Business impact | Reduces application-specific risk | Reduces systemic organizational risk |

The governing principle of the entire knowledge base:

**Understand the vulnerability. Understand the system. Understand the business risk. Design the control. Scale the solution. Measure the outcome.**

## Related

- [[Start Here]]
- [[Map of Content]]
- [[00 Meta/Knowledge Page Template|Knowledge Page Template]]
