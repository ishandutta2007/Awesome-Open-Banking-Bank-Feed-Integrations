# Awesome-Open-Banking-Bank-Feed-Integrations

# Top Open Banking & Bank Feed Integrations Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Account Aggregation, PSD2 Connectivity & Self-Hosted Bank Sync Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Open Banking & Bank Feed Integrations**. These tools connect applications to bank accounts—fetching balances, transactions, and identity data through PSD2 APIs, aggregator SDKs, or direct bank endpoints—so accounting software, personal finance apps, and lending platforms can reconcile and verify without manual statement uploads.

**Examples** include Plaid, Tink, Yodlee, Finicity, TrueLayer, MX, Belvo, Salt Edge, Yapily, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the SDK and connector layer**, though the tools solve different problems. **Mulasharp** provides a provider-agnostic Python SDK with normalized account/transaction models, SQLite storage, dedupe, and incremental sync across GoCardless, Plaid, TrueLayer, and Tink . **BridgeX** offers a Plaid-style Open Banking connector with OAuth institution linking, sandbox mode, and JS/Python SDKs . **matlas** tackles the merchant enrichment problem—turning messy bank descriptors into clean merchant names and categories without paying for Plaid Enrich or MX . The gap versus SaaS is **bank coverage and regulatory certification**—Plaid connects to 12,000+ institutions , Tink covers 3,400+ banks , and MX reaches 16,000+ institutions , while open-source SDKs require you to obtain your own provider credentials and complete PSD2 consent flows.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Plaid](https://plaid.com/)**  
  The industry-standard bank data aggregation platform with **OAuth-based authentication**, sandbox free tier, and coverage of **12,000+ institutions** across US, CA, UK, and EU . **Pricing**: $0.10–$0.30 per connection/month with minimums of $100–$500/month . **Best for**: production applications needing broad international coverage and mature developer tooling.

- **[Tink (Visa)](https://tink.com/)**  
  European open-banking platform offering **account aggregation, payment initiation, identity, and KYC** across **3,400+ banks** (and **6,000+ bank connections** across Europe per another profile) . Products include Account Check, Account Aggregation, Income Check, Risk Insights, Money Manager, and Payment Initiation. **Best for**: European applications needing PSD2-compliant aggregation and payment initiation.

- **[Yodlee](https://www.yodlee.com/)**  
  Enterprise bank data aggregation platform. Supported by Invoice Ninja for self-hosted bank feeds, but **pricing makes it impractical for self-hosters** . **Best for**: enterprise financial applications needing broad US and international coverage.

- **[Finicity (Mastercard)](https://www.finicity.com/)**  
  Mastercard-backed aggregation provider positioned for enterprise and lending use cases. Listed as "coming soon" in fin-infra's provider roadmap . **Best for**: enterprises already in the Mastercard ecosystem.

- **[TrueLayer](https://truelayer.com/)**  
  European open-banking platform with Python SDK examples for pulling bank data . Supported as a provider adapter in Mulasharp . **Best for**: UK/EU applications needing PSD2 aggregation and payments.

- **[MX](https://www.mx.com/)**  
  US open-finance aggregator with **16,000+ institutions**, FDX-conformant Data Access API, and **OAuth-based tokenized sharing** . **Pricing**: enterprise-only, contact sales . **Best for**: US banks and fintechs needing FDX-compliant data sharing and cleansing.

- **[Belvo](https://belvo.com/)**  
  Latin American open-finance platform with Python SDK (`belvo-python`) . **Best for**: applications operating in Mexico, Brazil, and Latin America.

- **[Salt Edge](https://www.saltedge.com/)**  
  Open-banking platform with a Python client library (`besil/saltedge`) . **Best for**: European and international applications needing PSD2 aggregation.

- **[Yapily](https://www.yapily.com/)**  
  UK-headquartered Open Banking platform exposing a **single REST API across 2,000+ banks in the UK and 18+ European countries**, with AISP and PISP capabilities plus Variable Recurring Payments (VRP) . **OpenAPI specification** and JavaScript SDK available . Supported as a provider adapter in Mulasharp  and swissknife-banking-sdk . **Best for**: UK/EU applications needing broad bank coverage with payment initiation.

## Open-Source GitHub Projects

- **[Mulasharp](https://pypi.org/project/mulasharp/)**  
  Open-source **Python SDK for syncing bank data without the usual mess** (MIT) . **Provider-agnostic**: plug in an adapter (GoCardless, Plaid, TrueLayer, Tink, or your own) and get clean account/transaction objects. **Handles the middle layer**: consent flows, expired connections, provider payload normalization, duplicate transactions, and incremental sync with stored cursors. **Built-in SQLite store** for scripts and small apps. **Connection tracking**: know what's connected, what's pending, and when a user needs to reconnect. **Dedupe**: transactions stored with a stable ID or fingerprint. **Extensible**: implement the `Provider` interface to add Yapily, Salt Edge, Finicity, MX, Belvo, or others. **Best for**: developers wanting a provider-agnostic sync layer with dedupe and local storage without writing consent/expiry/dedupe logic from scratch.

- **[BridgeX](https://github.com/QuantSingularity/BridgeX)**  
  Open-source **Plaid-style Open Banking API connector** (Node.js/TypeScript/Express) with **OAuth 2.0 institution linking**, normalized accounts/balances/transactions, AES-256 token storage, HMAC-signed webhooks, **sandbox mode**, and a React admin portal . **Sandbox mode**: auto-completes OAuth flows without real bank connections, generates deterministic mock data seeded by institutionId + appId, and keeps account IDs consistent across requests. **Five mock institutions**: Chase, Wells Fargo, Bank of America, Barclays, Revolut. **SDKs**: Python and JavaScript. **Best for**: developers wanting a self-hosted Plaid-style API surface for testing and development before connecting to real providers.

- **[matlas](https://pypi.org/project/matlas/)**  
  Open-source **bank-statement descriptor enrichment** library (MIT) positioned as the **open-source alternative to Plaid Enrich, Ntropy, and MX** . **Core problem**: messy bank descriptors ("SQ *STARBUCKS #4521 SEATTLE WA") need merchant names and categories. **Architecture**: LLM proposes merchant/category; a **deterministic resolver** checks against a curated merchant gazetteer (exact match, then fuzzy match) with real ISO 18245-verified MCC codes—the LLM never holds the pen on final categorization. **Validator** catches contradictions and sends back for one bounded retry. **Evidence trail** on every record shows why matlas believes what it believes. **Two regions**: US (330-row gazetteer, MCC ground truth) and India (186-row gazetteer, UPI narrations, personal transfers carved out—**no accuracy claim** because no public labeled corpus exists) . **Cost-tiered batch**: exact gazetteer hits skip the LLM entirely (free); only ambiguous descriptors escalate. **Privacy**: descriptors sent to Anthropic API only; no telemetry, no logging, no server-side anything—it's a library. **Best for**: teams wanting open-source transaction enrichment without per-call enrichment API fees.

- **[BankMCP](https://github.com/)**  
  Open-source, **self-hosted, read-only MCP server** for bank accounts via open banking (Enable Banking) . **Standard MCP**; tested with Claude and Ollama. **Best for**: developers wanting AI agents to read bank data without granting write access or sending credentials to a SaaS.

- **[SlipScan / Bank Adapters](https://github.com/)**  
  Open-source **bank scraper framework** that inverts the aggregator model—**the scraper runs on your machine, in your session, with credentials that never leave your OS keychain** . **Rust-based** `BankScraper` trait with one small trait per concern. **Credential handling**: adapters receive secrets inside a `vault.use_with` closure—no adapter code path can persist, log, or return credentials. **Egress rule**: an adapter's only permitted egress is the bank's own endpoints. **Audit story**: adapters must stay small and readable; CI never talks to a real bank—tests run against sanitized fixtures. **Mechanism preference**: official API/open banking > JSON endpoints behind the bank's web app > HTML scraping as last resort > OFX/CSV export automation. **Best for**: privacy-focused developers wanting auditable, self-hosted bank scrapers with credential isolation.

- **[fin-infra](https://github.com/nfraxlab/fin-infra)**  
  Open-source **unified banking integration library** with **Teller (default)** and **Plaid (alternate)** providers . **Teller**: certificate-based mTLS authentication, **free tier (100 connections/month)**, $0.25 after—US-only 4,000+ banks. **Plaid**: OAuth API keys, sandbox free, 12,000+ institutions. **MX and Finicity** listed as coming soon. **Auto-detection**: `easy_banking()` checks environment variables in order and selects the provider. **Best for**: Python developers wanting a unified interface across multiple banking providers with Teller's free tier for MVP development.

### Additional Strong Open-Source Options

- **beancount-openbanking-io** — Open-source Beancount/beangulp importer for open-banking.io—**zero-knowledge PSD2 bank sync for EEA & UK banks** . Transactions arrive as zero-knowledge encrypted envelopes decrypted locally by the official SDK with a key only you hold. **No eIDAS certificate to obtain, no per-account daily rate-limit wall**. Maps open-banking.io transactions to Beancount with stable `obio-id` dedup keys and optional balance assertions. **Best for**: Beancount users wanting PSD2 bank sync without GoCardless/Nordigen's rate limits or eIDAS certificate costs.
- **swissknife-banking-sdk** — Open-source **Rust SDK for Open Banking** supporting Plaid, TrueLayer, Teller, GoCardless, Yapily, and MX . **Best for**: Rust developers wanting a unified banking provider interface.
- **openbanking (PyPI)** — Python 3 client SDK for UK Open Banking . **Best for**: UK-specific PSD2 integrations; verify maintenance status (last release almost 7 years ago).

**Frameworks for building custom systems**: For a **provider-agnostic Python sync layer with dedupe and local storage**, **Mulasharp** handles consent flows, expiry, payload normalization, and incremental sync across GoCardless, Plaid, TrueLayer, and Tink . For a **self-hosted Plaid-style API surface for development**, **BridgeX** provides OAuth linking, sandbox mode, and SDKs . For **transaction enrichment without per-call API fees**, **matlas** uses LLM proposal + deterministic gazetteer resolution with MCC evidence . For **auditable self-hosted bank scraping**, **SlipScan** isolates credentials in a vault closure and restricts egress to bank endpoints . For **free-tier US bank aggregation**, **fin-infra** defaults to Teller's 100 free connections/month with mTLS certificates . **No open-source project provides bank coverage equivalent to Plaid's 12,000+ institutions or MX's 16,000+**—you still need provider credentials and PSD2 consent flows.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **SDKs vs. aggregators are distinct**: Mulasharp, BridgeX, and swissknife-banking-sdk are **SDKs/connectors**—they require you to obtain provider credentials and complete consent flows with Plaid, Tink, or other aggregators . **Plaid, Tink, Yodlee, MX, and Yapily are the aggregators** that hold bank connections and regulatory certifications . You cannot self-host bank connectivity without a licensed provider or PSD2 eIDAS certificate.
- **PSD2 requires eIDAS QWAC certificates for direct bank access**: As one forum discussion notes, PSD2 is the most future-proof path, but the eIDAS QWAC certificate often costs **€3k+/yr**—which is exactly what makes commercial aggregators pricey . Open-source SDKs still require you to obtain these credentials or route through an aggregator.
- **GoCardless/Nordigen is no longer available to new customers**: Invoice Ninja users report GoCardless stopped offering Nordigen API to new customers, and it imposes a **4-requests-per-account-per-day rate limit** that breaks routine imports . Open-banking.io is positioned as an alternative built for self-hosters.
- **matlas makes no accuracy claim for India**: The US pack has MCC ground truth to measure against; the India pack ships without an accuracy claim because no public labeled corpus of Indian bank narrations exists . Do not assume parity.
- **BridgeX and fin-infra sandbox modes use mock data**: BridgeX's sandbox generates deterministic mock data seeded by institutionId + appId—it does not connect to real banks . fin-infra's Teller/Plaid integrations require real credentials for production .

---

**Made for fintech developers, accounting platform engineers, and product teams evaluating open banking connectivity and bank feed integration infrastructure.**  
Let's be honest about the gap between open-source SDKs and licensed aggregator connectivity.
