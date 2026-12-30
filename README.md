# Privy

**Open-source, DPDP-aligned privacy infrastructure for AI applications.**

** Open-source, DPDP-aligned privacy infrastructure for AI applications. Detect, redact and tokenize Indian PII before it reaches external LLM providers. **



Detect. Redact. Protect.

Privy is an open-source privacy gateway designed to protect sensitive personal information before it reaches external Large Language Model (LLM) providers.

It sits between your application and AI APIs, detecting and protecting Indian Personally Identifiable Information (PII) in user prompts, including messy Hinglish text.

The goal is simple: **prevent sensitive personal data from unnecessarily reaching third-party AI providers.**

> 🚧 Privy is currently under active development. Features and APIs are subject to change.

---

## The Problem

AI applications routinely send user inputs to external LLM providers such as Gemini, OpenAI and Claude.

These inputs may contain sensitive personal information:

- Aadhaar numbers
- PAN numbers
- Indian phone numbers
- UPI IDs
- Bank account numbers
- IFSC codes
- Email addresses
- Names and addresses

Traditional applications often send this information directly to external AI APIs without an intermediate privacy protection layer.

This creates privacy and data-protection risks for organisations processing personal data.

India's Digital Personal Data Protection Act, 2023 (DPDP Act) establishes obligations for organisations processing digital personal data.

Privy aims to provide a technical layer that helps developers minimise unnecessary exposure of personal data when using AI systems.

## What is Privy?

Privy acts as a privacy layer between your application and external AI providers.

Instead of sending the original prompt directly to an LLM, your application sends it through Privy.

Privy detects sensitive information, applies configurable privacy policies, and forwards a protected version of the request to the AI provider.

### How it works

```text
             User Input
                  |
                  v
          Your Application
                  |
                  v
          +---------------+
          |     PRIVY     |
          |               |
          | PII Detection |
          |               |
          | Policy Engine |
          |               |
          | Redaction /   |
          | Tokenization  |
          |               |
          | Audit Logging |
          +---------------+
                  |
                  v
          Protected Prompt
                  |
                  v
          External LLM API
          (Gemini / OpenAI /
               Claude)
                  |
                  v
          Privy Response
          Processing
                  |
                  v
          Your Application
```

## Core Capabilities

### 1. Indian PII Detection

Detect sensitive personal information in structured, unstructured and conversational text.

Planned detection categories:

- Aadhaar
- PAN
- Phone numbers
- UPI IDs
- Bank account numbers
- IFSC codes
- Email addresses
- Names and addresses

Special focus on messy Hinglish text, informal language, inconsistent formatting and conversational inputs.

### 2. Privacy Protection

Protect detected information using configurable actions:

- **Redaction:** Remove sensitive values.
- **Masking:** Replace parts of sensitive values.
- **Tokenization:** Replace sensitive values with reversible placeholders.

Example:

**Original input:**

`Mera PAN ABCDE1234F hai aur mera number 9876543210 hai.`

**Protected input:**

`Mera PAN [PAN_001] hai aur mera number [PHONE_001] hai.`

### 3. Privacy Policy Engine

Allow developers to configure how different categories of PII should be handled.

Example policy:

| Entity | Action |
|---|---|
| Aadhaar | Block |
| PAN | Tokenize |
| Phone | Redact |
| Email | Allow |

### 4. AI Privacy Gateway

A self-hosted gateway that intercepts requests before they reach external LLM providers.

The goal is to let developers integrate privacy protection without implementing PII detection and sanitization separately in every application.

### 5. Data Flow Auditing

Record privacy-related metadata such as:

- Request ID
- Timestamp
- AI provider
- Detected entity categories
- Applied privacy actions
- Policy decisions

Avoid storing raw sensitive values in ordinary audit logs.

### 6. Deletion Orchestration

Provide a mechanism to coordinate deletion of personal data held within Privy-managed storage systems and registered integrations.

The intended design includes deletion requests, tracking, retries and verification.

Deletion from external AI providers is subject to their own APIs, policies and retention controls. Privy cannot guarantee deletion from systems it does not control.

---

## Architecture

Privy is intended to support two integration methods using a shared privacy engine.

**1. Python SDK**

Integrate privacy protection directly into Python applications.

```python
from privy import Privy

privy = Privy()

protected = await privy.protect(
    "My PAN is ABCDE1234F"
)

print(protected.sanitized_text)
```

**2. Self-hosted Gateway**

Route application requests through a privately deployed gateway instead of sending them directly to an external LLM provider.

The gateway is designed to support applications written in different programming languages.

---

## Technology Stack

| Component | Technology |
|---|---|
| Core engine | Python |
| API Gateway | FastAPI |
| PII detection | Microsoft Presidio, custom recognizers |
| NLP | spaCy |
| Database | PostgreSQL |
| Cache / token storage | Redis (planned) |
| Validation | Pydantic |
| Testing | Pytest |
| Deployment | Docker |
| AI provider integration | Gemini initially |

Additional performance-critical components may be implemented in Rust where benchmarking justifies it.

---

## Benchmarking & Evaluation

Privy will be evaluated against a synthetic dataset containing approximately 300 messy Hinglish messages.

The dataset will include:

- Structured Indian identifiers
- Informal Hinglish conversations
- Misspellings and formatting variations
- Multiple PII entities in one message
- False-positive test cases
- Synthetic, format-valid identifiers

Evaluation will measure:

- Precision
- Recall
- F1-score
- Entity-level detection performance
- False-positive rate
- Processing latency

All test data will be synthetic. No real personal information should be used.

---

## Regulatory Alignment

Privy is designed with India's **Digital Personal Data Protection Act, 2023 (DPDP Act)** in mind.

The Act's commencement is phased under the Government of India's notification G.S.R. 843(E), dated 13 November 2025. Many substantive provisions are scheduled to commence on **13 May 2027**.

Privy aims to support privacy engineering practices such as:

- Data minimisation
- Protection of personal data
- Controlled data processing
- Retention and deletion workflows
- Data flow traceability

**Important:** Privy is DPDP-aligned by design. It does not guarantee DPDP compliance or replace an organisation's legal, operational and governance responsibilities.

The underlying privacy engineering principles may also be useful for organisations considering GDPR and other data-protection frameworks.

---

## Project Roadmap

- [ ] Indian PII detection engine
- [ ] Custom Indian PII recognizers
- [ ] Hinglish text detection
- [ ] Redaction and masking
- [ ] Reversible tokenization
- [ ] Configurable privacy policies
- [ ] FastAPI privacy gateway
- [ ] Gemini integration
- [ ] Python SDK
- [ ] Privacy audit logging
- [ ] Deletion orchestration
- [ ] Synthetic Hinglish benchmark dataset
- [ ] Docker-based self-hosted deployment
- [ ] Performance benchmarking

---

## Contributing

Contributions, feedback and ideas are welcome.

As the project evolves, contribution guidelines and beginner-friendly issues will be added.

---

## Disclaimer

Privy is an open-source software project intended to help developers build privacy-aware AI applications.

It is not legal advice, a compliance certification or a guarantee of compliance with the DPDP Act, GDPR or any other data-protection regulation.

---

## License

Distributed under the Apache License 2.0. See [LICENSE](LICENSE) for details.
