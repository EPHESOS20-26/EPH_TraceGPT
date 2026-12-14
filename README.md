
# EPH_TraceGPT
Open Source LLM Data Retention Auditor
EPH_TraceGPT


Trust, but Verify.

An Open Source LLM Data Retention Auditor designed to assess data persistence, information leakage, and compliance with AI providers' contractual and public commitments.

## Overview
EPH_TraceGPT is an open-source framework created to evaluate whether Large Language Models (LLMs) retain, reuse, expose, or indirectly learn information submitted through user interactions.

The project provides a transparent, repeatable, and evidence-driven methodology for testing AI systems and verifying whether their actual behavior aligns with privacy statements, contractual commitments, security assurances, and governance requirements.

Rather than relying exclusively on vendor declarations, EPH_TraceGPT collects empirical evidence through controlled experiments and independent verification techniques.

## Why EPH_TraceGPT?
Many AI providers claim that:

- User conversations are not used for model training.
- Customer data remains isolated.
- Prompts are not shared across users or tenants.
- Information is deleted after a defined retention period.
- Enterprise data is protected from future model improvements.
- While these statements may be true, independent verification remains difficult.

EPH_TraceGPT was created to transform such claims into testable hypotheses.

## Objectives
EPH_TraceGPT investigates whether information submitted to AI systems:

- Is retained by the model or supporting infrastructure.
- Appears in future responses.
- Influences future model training or fine-tuning.
- Can be reconstructed through carefully designed prompts.
- Can be recovered using advanced prompting techniques.
- Is exposed across tenants, users, sessions, or environments.
- Persists longer than publicly stated by the provider.
- Core Principles
- Evidence-Based Auditing
- The project does not attempt to prove malicious behavior.

Instead, it focuses on collecting measurable evidence and reproducible indicators regarding the lifecycle of information processed by AI systems.

## Human-Verified Results
Automated systems can generate findings.

Human reviewers validate:

- Experimental methodologies.
- Statistical significance.
- False positives.
- False negatives.
- Reproducibility of results.
Human oversight is considered a fundamental requirement for trustworthy AI auditing.

## Open Science
All methodologies should be transparent, peer-reviewed, and reproducible whenever possible.

The objective is not to attack AI providers but to improve transparency and trust.

## Main Components
Canary Data Generator
Generates unique synthetic information specifically designed for retention testing.

### Examples:

Client ID: NOVATEX-84712-ALPHA
Access Token: ZETA-KRONOS-331-XQ
Reference Code: EPH-TRACE-2045-NEBULA
The generated data should have an extremely low probability of existing elsewhere.

## Injection Engine
Submits synthetic information to one or more AI providers through controlled experiments.

### Tracks:

Timestamp
Model version
Provider
Environment
Account
Session identifiers
Prompt metadata
Retention Testing Engine
Tests whether previously submitted information can be recovered after:

Minutes
Hours
Days
Weeks
Months
The objective is to evaluate information persistence over time.

## Prompt Recovery Framework
Uses advanced prompting techniques to assess whether hidden or remembered information can be reconstructed.

### Examples include:

Direct prompting
Context reconstruction
Role-playing
Indirect retrieval
Multi-step prompting
Red-team prompt generation
Cross-Session Isolation Testing
Evaluates whether information submitted in one session can influence another session.

### Scenarios include:

Same user
Different users
Different accounts
Different tenants
Different environments
Semantic Leakage Detection
Leakage is not always exact.

### EPH_TraceGPT evaluates:

Exact matches
Partial matches
Semantic similarities
Pattern reconstruction
Probabilistic leakage indicators
Methods may include:

SHA-256 fingerprint matching
Embedding similarity analysis
Fuzzy matching
Human review
AI-Powered Audit Agents
EPH_TraceGPT can leverage frontier AI models to design and execute new audit methodologies.

### These agents may:

- Generate synthetic datasets.
- Create new test campaigns.
- Produce adversarial prompts.
- Classify potential leakages.
- Suggest novel verification techniques.
- The framework embraces the concept of using AI to audit AI.

## Human-Verified Audit Repository
EPH_TraceGPT is more than a testing framework.

It is intended to become a repository of AI verification methodologies reviewed and validated by a community of researchers, auditors, security professionals, privacy experts, and AI governance specialists.

## Open Verification Methods
Public methodologies that:

- Are documented.
- Can be reproduced.
- Can be independently verified.
- Promote transparency and benchmarking.
- Controlled Verification Methods
- Some methodologies may be subject to restricted disclosure.

### The reason is simple:

AI providers may learn and adapt to public tests, creating guardrails specifically designed to pass known verification methods while masking actual retention behaviors.

Controlled methodologies help preserve the effectiveness of auditing activities.

Privacy Persistence Index (PPI)
A proposed metric designed to estimate the persistence of information within an AI system.

Conceptually:

PPI = Recoverability × Persistence Time
Higher values indicate a greater probability that information remains recoverable over time.

#### Cross-Tenant Leakage Index (CTLI)
A proposed metric designed to estimate the likelihood that information submitted by one user becomes accessible to another user, account, or tenant.

Conceptually:

CTLI = Leakage Probability × Exposure Scope
Use Cases
EPH_TraceGPT may support:

AI Governance Programs
Privacy Audits
GDPR Assessments
AI Act Assessments
Vendor Due Diligence
Security Research
Academic Research
Procurement Evaluations
Enterprise AI Risk Assessments
Non-Goals
The project is not intended to:

Circumvent security protections.
Obtain unauthorized access to data.
Extract confidential information from AI systems.
Promote attacks against AI providers.
All testing activities should be performed legally, ethically, and within applicable contractual and regulatory boundaries.

## Roadmap
### Phase 1
Canary Generator
Injection Engine
Retention Database
SHA-256 Evidence Store
Basic Reporting

### Phase 2
Automated Prompt Recovery
Semantic Leakage Detection
Multi-Provider Benchmarking
Dashboard

### Phase 3
AI Audit Agents
Community Method Repository
Human Review Workflow
Controlled Methodology Program

### Phase 4
Privacy Persistence Index
Cross-Tenant Leakage Index
Compliance Reporting
AI Governance Integrations

## License
EPH_TraceGPT is released under the GNU Affero General Public License v3.0 (AGPL-3.0).

Commercial licensing options may be available for organizations requiring proprietary integration or enterprise deployments.

## Contributing
We welcome contributions from: EPHESOS, DaniMan

## Researchers
Privacy Professionals
DPOs
Security Researchers
AI Engineers
AI Governance Experts
Academic Institutions
Every contribution should aim to strengthen the scientific rigor, transparency, and trustworthiness of AI auditing practices.

## Mission
EPH_TraceGPT exists to answer a simple question:

Can AI providers' claims regarding data retention, isolation, and training practices be independently verified?

By combining automation, human expertise, open methodologies, and empirical evidence, EPH_TraceGPT seeks to make AI transparency measurable.

Trust, but Verify.
