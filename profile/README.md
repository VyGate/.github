<p align="center">
  <a href="https://vygate.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/VyGate/.github/main/profile/assets/banner-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/VyGate/.github/main/profile/assets/banner-light.svg" />
      <img alt="VyGate: Payment orchestration and immutable double-entry ledger for PSPs" src="https://raw.githubusercontent.com/VyGate/.github/main/profile/assets/banner-light.svg" width="100%" />
    </picture>
  </a>
</p>

**VyGate** is a multi-tenant white-label PSP platform built on an immutable double-entry ledger. Route and cascade payments across acquirers with real-time hierarchical limits, PCI-isolated checkout, line-by-line settlement reconciliation, and IFRS period close.

[Website](https://vygate.com) · [Security Policy](https://github.com/VyGate/.github/blob/main/SECURITY.md) · [Contact](mailto:hello@vygate.com)

---

## Architecture Pillars

- **Multi-acquirer orchestration and routing:** Versioned rules, BIN/geo/cost cascades, 3-D Secure, local bank methods (UPI, RTP, bank transfers, open banking), and crypto under hierarchical partner, merchant, and storefront limits.
- **Immutable double-entry ledger:** Every capture, fee, gateway cost, payout, refund, reserve, and dispute posts to a hash-chained double-entry journal (`Σ Debit = Σ Credit`) with gateway reconciliation, checklist period close, IFRS principal accounting, and two-person approval on manual money actions.
- **PCI-isolated checkout and vault:** Card inputs stay inside VyGate-hosted origins and are encrypted before leaving the browser (SAQ A-friendly merchant posture), alongside Host-to-Host APIs when full card control is required.
- **Extensible connector architecture:** Zero-plaintext gateway connectors assemble typed request specs using symbolic card and secret references so raw PANs, CVVs, and acquirer credentials never enter connector code.

---

## Public Repositories

| Repository | Purpose |
| --- | --- |
| [`vygate-js`](https://github.com/VyGate/vygate-js) | Official JS/TS loader (`@vygate/js`) for SAQ A Embedded Checkout iframes and Checkout Kit Card Fields. |

---

## Integration Modes

| Mode | Surface | UI Ownership | PCI Isolation Posture |
| --- | --- | --- | --- |
| **Hosted Payment Page** | White-labeled redirect (`pay.yourbrand.com`) | Managed by VyGate | Cardholder data never touches merchant servers or DOM (SAQ A-friendly). |
| **Embedded Checkout** | Full-form checkout iframe via JS SDK | VyGate form inside merchant page | Card inputs isolated in VyGate iframe origin (SAQ A-friendly). |
| **Checkout Kit** | Composable hosted Card Fields (`number`, `expiry`, `cvc`) | Merchant layout with styled VyGate fields | Individual field iframes keep PAN and CVC out of merchant DOM (SAQ A-friendly). |
| **Host-to-Host API** | Direct server-to-server REST API (`Idempotency-Key`, `order_key`) | Full merchant control | Merchant backend transmits card payloads directly; PCI DSS scope sits on caller. |

---

## Security and Compliance Posture

- **Card Data:** Built to **PCI DSS 4.0.1** (Level 1 Service Provider architecture, SAQ A-friendly merchant isolation, browser-side encryption, CVV never stored, strict tenant isolation).
- **Application and API:** Verified against **OWASP ASVS 5.0 L3** (API Security Top 10, OWASP Top 10, PCI Secure Software / Secure SLC).
- **Cryptography:** Built to **FIPS 140-3** (NIST SP 800-57 / 800-56A, JOSE RFC 7516, AES-256-GCM, P-256).
- **Supply Chain and Controls:** Built to **SLSA Build L3** (signed images, CycloneDX SBOM, CIS Benchmarks), two-person approval on manual money operations, and a hash-chained tamper-evident journal.

---

**Website:** [vygate.com](https://vygate.com) · **Sales and Sandbox Access:** [hello@vygate.com](mailto:hello@vygate.com) · **Security:** [SECURITY.md](https://github.com/VyGate/.github/blob/main/SECURITY.md)
