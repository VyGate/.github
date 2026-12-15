# Security Policy

Security is foundational to VyGate's payment orchestration, card-data isolation, and ledger integrity. We welcome responsible, good-faith vulnerability reports from security researchers, customers, and the wider engineering community.

## Reporting a Vulnerability

**Do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.**

Report suspected vulnerabilities privately through either of the following channels:

- **GitHub Private Vulnerability Reporting:** Use the **Report a vulnerability** button under the **Security** tab of the affected `VyGate` repository, where enabled.
- **Email:** [hello@vygate.com](mailto:hello@vygate.com) (prefix the subject with `[SECURITY]`).

To help us reproduce and triage the issue quickly, please include:

- A clear description of the vulnerability and the affected component, repository, commit/version, or endpoint.
- Step-by-step reproduction instructions or a minimal proof of concept (PoC).
- An assessment of potential impact (such as cross-tenant access, iframe isolation bypass, authentication bypass, cryptographic weakness, or sensitive data exposure).
- Your preferred contact details for follow-up and coordinated disclosure credit (if desired).

## Scope

### In Scope

- Public repositories under the `VyGate` GitHub organization.
- Public API surface at `https://api.vygate.com` (authentication, authorization, idempotency, webhook signing, and tenant isolation).
- Checkout and hosted surfaces at `https://pay.vygate.com` (Hosted Payment Page, Embedded Checkout iframe, Checkout Kit hosted Card Fields, and cross-origin `postMessage` protocol).

### Out of Scope

- Denial-of-service (DoS/DDoS), rate-limit exhaustion, or volumetric load testing against production infrastructure.
- Social engineering, phishing, or physical attacks against VyGate personnel or customers.
- Findings from automated scanners without a demonstrated, exploitable impact.
- Vulnerabilities exclusively within third-party acquirers, banks, or upstream payment gateways outside VyGate's control.
- Issues in outdated, unsupported browser versions or end-of-life runtime environments.

## Response and Disclosure Timeline

We commit to the following target timelines for valid reports:

| Milestone | Target Timeline |
| --- | --- |
| Initial acknowledgment | Within **2 business days** |
| Severity triage and reproduction confirmation | Within **5 business days** |
| Progress updates during remediation | At least every **7 business days** |
| Coordinated public disclosure | Upon fix release, or a mutually agreed window (typically **90 days** max) |

We will notify you before publishing any advisory and will credit you if you wish to be acknowledged.

## Safe Harbor

VyGate supports good-faith security research conducted in accordance with this policy. If you make a good-faith effort to comply with the rules below, we will not pursue legal action or refer your research to law enforcement:

- **Use test environments and synthetic data only.** Never attempt to access, modify, or exfiltrate real cardholder data, production credentials, or other tenants' records.
- **Stop immediately upon confirming impact.** If you inadvertently encounter real customer or cardholder data, halt testing immediately, do not retain copies, and report the exposure to [hello@vygate.com](mailto:hello@vygate.com).
- **Avoid service disruption.** Do not degrade platform availability, corrupt ledger state, or affect other users.
- **Keep findings confidential** until VyGate has confirmed remediation and agreed on a disclosure date.
