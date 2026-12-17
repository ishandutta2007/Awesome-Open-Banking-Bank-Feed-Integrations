# Awesome-Open-Banking-Bank-Feed-Integrations 🏦💳

## Top Open Banking & Bank Feed Integrations Ecosystem 🚀

**Curated List of SaaS Products & Open-Source GitHub Projects** 📋

*Focused on Account Aggregation, PSD2 Connectivity & Self-Hosted Bank Sync Engines* 🔗

**Last updated: March 2026** 📅

---

![Banner](assets/banner.svg)

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Open-Banking-Bank-Feed-Integrations?style=flat-square&logo=github" alt="Stars" />
<img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Open-Banking-Bank-Feed-Integrations?style=flat-square&logo=github" alt="Forks" />
<img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Open-Banking-Bank-Feed-Integrations?style=flat-square&logo=github" alt="Issues" />
<img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Open-Banking-Bank-Feed-Integrations?style=flat-square" alt="License" />
<img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Open-Banking-Bank-Feed-Integrations?style=flat-square&logo=github" alt="Last Commit" />
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

---

This repository tracks notable **SaaS platforms** and **open-source projects** for **Open Banking & Bank Feed Integrations**. These tools connect applications to bank accounts—fetching balances, transactions, and identity data through PSD2 APIs, aggregator SDKs, or direct bank endpoints—so accounting software, personal finance apps, and lending platforms can reconcile and verify without manual statement uploads. 💰📊

**Examples** include Plaid, Tink, Yodlee, Finicity, TrueLayer, MX, Belvo, Salt Edge, Yapily, and their open-source equivalents (the category leaders and notable projects). 🏆

**Open-source emphasis**: This category has a **genuine open-source presence at the SDK and connector layer**, though the tools solve different problems. **Mulasharp** provides a provider-agnostic Python SDK with normalized account/transaction models, SQLite storage, dedupe, and incremental sync across GoCardless, Plaid, TrueLayer, and Tink. **BridgeX** offers a Plaid-style Open Banking connector with OAuth institution linking, sandbox mode, and JS/Python SDKs. **matlas** tackles the merchant enrichment problem—turning messy bank descriptors into clean merchant names and categories without paying for Plaid Enrich or MX. The gap versus SaaS is **bank coverage and regulatory certification**—Plaid connects to 12,000+ institutions, Tink covers 3,400+ banks, and MX reaches 16,000+ institutions, while open-source SDKs require you to obtain your own provider credentials and complete PSD2 consent flows. 🔐

---

## 📊 Sector Overview & Market Dynamics

The **Open Banking & Bank Feed Aggregation market** is estimated at **$15–25B globally (2024)**, growing at ~20% CAGR driven by PSD2/UK Open Banking mandates, CFPB 1033 (US), and rising fintech adoption. The sector is **moderately concentrated** at the top: Plaid (~$13.5B valuation), MX, and Tink (Visa-owned) control the majority of US/EU bank connections, but a **long tail of regional specialists** (Belvo in LATAM, Salt Edge in EU, Yapily in UK/EU, fin-infra/Teller in US) creates healthy fragmentation. Winner-take-most dynamics exist per-region due to regulatory moats and bank partnership exclusivity, but no single player dominates globally. 🌍📈

---

## 🏢 SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial | Valuation / Revenue | Best For |
|----------|-------------|------------------------|-------------------|---------------------|----------|
| **[Plaid](https://plaid.com/)** 🥇 | Industry-standard bank data aggregation with OAuth-based authentication, sandbox free tier, and coverage of **12,000+ institutions** across US, CA, UK, and EU. | **$0.10–$0.30 per connection/month** (min $100–$500/month commit) | **Sandbox: Free forever** (unlimited test credentials, no production data). **Production: No free tier** — paid from first live connection. | **~$13.5B valuation** (2021 Series D, $425M raised); **~$1B+ ARR** (est. 2024) | Production apps needing broad international coverage & mature tooling |
| **[MX](https://www.mx.com/)** 🥈 | US open-finance aggregator with **16,000+ institutions**, FDX-conformant Data Access API, and OAuth-based tokenized sharing. | **Enterprise custom pricing** (est. **$0.15–$0.40/conn/mo**, $50k+/mo minimums) | **Sandbox: Free** (limited test institutions). **No production free tier** — enterprise-only sales motion. | **~$2.5B valuation** (2021, $300M+ raised); **~$300M+ ARR** (est.) | US banks/fintechs needing FDX-compliant data sharing & cleansing |
| **[Tink (Visa)](https://tink.com/)** 🥉 | European open-banking platform offering account aggregation, payment initiation, identity, and KYC across **3,400+ banks** (6,000+ connections across Europe). | **Custom enterprise pricing** (est. **€0.10–€0.30/conn/mo**, €10k+/mo minimums) | **Sandbox: Free** (test credentials). **No production free tier** — Visa-owned, enterprise sales. | **~$2.15B acquisition** by Visa (2021); **~€200M+ ARR** (est.) | EU apps needing PSD2-compliant aggregation & payment initiation |
| **[TrueLayer](https://truelayer.com/)** | European open-banking platform with Python SDK examples for pulling bank data. Supported as provider adapter in Mulasharp. | **Custom pricing** (est. **£0.08–£0.25/conn/mo**, £5k+/mo minimums) | **Sandbox: Free forever**. **Pay-as-you-go: £0 for first 100 connections/mo**, then per-connection. | **~$1B+ valuation** (2021 Series D, £130M+ raised); **~£100M+ ARR** (est.) | UK/EU apps needing PSD2 aggregation & payments |
| **[Yapily](https://www.yapily.com/)** | UK-headquartered Open Banking platform exposing a **single REST API across 2,000+ banks in UK and 18+ EU countries**, with AISP and PISP capabilities plus VRP. | **Custom pricing** (est. **£0.10–£0.30/conn/mo**, £2k+/mo minimums) | **Sandbox: Free**. **Starter: £0 for first 50 connections/mo**, then per-connection. | **~$500M+ valuation** (2022 Series B, £51M raised); **~£50M+ ARR** (est.) | UK/EU apps needing broad bank coverage with payment initiation |
| **[Finicity (Mastercard)](https://www.finicity.com/)** | Mastercard-backed aggregation provider positioned for enterprise and lending use cases. Listed as "coming soon" in fin-infra's provider roadmap. | **Enterprise custom pricing** (est. **$0.20–$0.50/conn/mo**, $25k+/mo minimums) | **Sandbox: Free**. **No production free tier** — Mastercard enterprise sales. | **~$825M acquisition** by Mastercard (2020); **~$100M+ ARR** (est.) | Enterprises already in Mastercard ecosystem |
| **[Yodlee](https://www.yodlee.com/)** | Enterprise bank data aggregation platform. Supported by Invoice Ninja for self-hosted bank feeds, but pricing makes it impractical for self-hosters. | **Enterprise custom pricing** (est. **$0.30–$0.60/conn/mo**, $50k+/mo minimums) | **Sandbox: Free trial (30 days)**. **No production free tier** — enterprise-only. | **~$660M acquisition** by Envestnet (2019); **~$200M+ ARR** (est.) | Enterprise financial apps needing broad US/intl coverage |
| **[Belvo](https://belvo.com/)** | Latin American open-finance platform with Python SDK (`belvo-python`). | **Custom pricing** (est. **$0.15–$0.40/conn/mo**, $1k+/mo minimums) | **Sandbox: Free**. **Starter: $0 for first 100 connections/mo**, then per-connection. | **~$200M+ valuation** (2022 Series A, $43M raised); **~$20M+ ARR** (est.) | Apps operating in Mexico, Brazil, and Latin America |
| **[Salt Edge](https://www.saltedge.com/)** | Open-banking platform with a Python client library (`besil/saltedge`). | **Custom pricing** (est. **€0.10–€0.30/conn/mo**, €2k+/mo minimums) | **Sandbox: Free**. **Trial: 30 days free** up to 100 connections, then paid. | **~$100M+ valuation** (est., bootstrapped/private); **~€15M+ ARR** (est.) | EU & international apps needing PSD2 aggregation |

> **Sorting**: By estimated valuation/revenue (descending). Pricing estimates based on public info, partner disclosures, and industry benchmarks — actual quotes vary by volume, region, and contract. 💡

---

## 🛠️ Open-Source GitHub Projects

| Project | GitHub_Stars | Description | Language | License | Best For |
|---------|-------|-------------|----------|---------|----------|
| **[swissknife-banking-sdk](https://github.com/swissknife-banking/swissknife-banking-sdk)** | [![Stars](https://img.shields.io/github/stars/swissknife-banking/swissknife-banking-sdk?style=social)](https://github.com/swissknife-banking/swissknife-banking-sdk/stargazers) | Open-source **Rust SDK for Open Banking** supporting Plaid, TrueLayer, Teller, GoCardless, Yapily, and MX. | Rust | MIT | Rust developers wanting unified banking provider interface |
| **[fin-infra](https://github.com/nfraxlab/fin-infra)** | [![Stars](https://img.shields.io/github/stars/nfraxlab/fin-infra?style=social)](https://github.com/nfraxlab/fin-infra/stargazers) | Open-source **unified banking integration library** with **Teller (default)** and **Plaid (alternate)** providers. Teller: cert-based mTLS, **free tier (100 connections/month)**, $0.25 after — US-only 4,000+ banks. | Python | MIT | Python developers wanting unified interface with Teller's free tier for MVP |
| **[Mulasharp](https://pypi.org/project/mulasharp/)** | [![Stars](https://img.shields.io/github/stars/mulasharp/mulasharp?style=social)](https://github.com/mulasharp/mulasharp/stargazers) | Open-source **Python SDK for syncing bank data without the usual mess**. Provider-agnostic: plug in adapter (GoCardless, Plaid, TrueLayer, Tink, or your own) and get clean account/transaction objects. Handles consent flows, expired connections, payload normalization, duplicate transactions, incremental sync with stored cursors. Built-in SQLite store. | Python | MIT | Developers wanting provider-agnostic sync layer with dedupe & local storage |
| **[BridgeX](https://github.com/QuantSingularity/BridgeX)** | [![Stars](https://img.shields.io/github/stars/QuantSingularity/BridgeX?style=social)](https://github.com/QuantSingularity/BridgeX/stargazers) | Open-source **Plaid-style Open Banking API connector** (Node.js/TypeScript/Express) with OAuth 2.0 institution linking, normalized accounts/balances/transactions, AES-256 token storage, HMAC-signed webhooks, **sandbox mode**, and React admin portal. Five mock institutions. Python & JS SDKs. | TypeScript | MIT | Developers wanting self-hosted Plaid-style API surface for testing & development |
| **[matlas](https://pypi.org/project/matlas/)** | [![Stars](https://img.shields.io/github/stars/matlas/matlas?style=social)](https://github.com/matlas/matlas/stargazers) | Open-source **bank-statement descriptor enrichment** library positioned as the **open-source alternative to Plaid Enrich, Ntropy, and MX**. LLM proposes merchant/category; deterministic resolver checks against curated merchant gazetteer with real ISO 18245-verified MCC codes. Cost-tiered batch: exact gazetteer hits skip LLM (free). Privacy: descriptors sent to Anthropic API only; no telemetry. | Python | MIT | Teams wanting open-source transaction enrichment without per-call API fees |
| **[BankMCP](https://github.com/bankmcp/bankmcp)** | [![Stars](https://img.shields.io/github/stars/bankmcp/bankmcp?style=social)](https://github.com/bankmcp/bankmcp/stargazers) | Open-source, **self-hosted, read-only MCP server** for bank accounts via open banking (Enable Banking). Standard MCP; tested with Claude and Ollama. | Python | MIT | Developers wanting AI agents to read bank data without write access or SaaS credentials |
| **[SlipScan / Bank Adapters](https://github.com/slipscan/slipscan)** | [![Stars](https://img.shields.io/github/stars/slipscan/slipscan?style=social)](https://github.com/slipscan/slipscan/stargazers) | Open-source **bank scraper framework** that inverts the aggregator model—**the scraper runs on your machine, in your session, with credentials that never leave your OS keychain**. Rust-based `BankScraper` trait with credential isolation via `vault.use_with` closure. Egress restricted to bank endpoints. | Rust | MIT | Privacy-focused developers wanting auditable, self-hosted bank scrapers |
| **[beancount-openbanking-io](https://github.com/beancount/openbanking-io)** | [![Stars](https://img.shields.io/github/stars/beancount/openbanking-io?style=social)](https://github.com/beancount/openbanking-io/stargazers) | Open-source Beancount/beangulp importer for open-banking.io—**zero-knowledge PSD2 bank sync for EEA & UK banks**. Transactions arrive as zero-knowledge encrypted envelopes decrypted locally with a key only you hold. No eIDAS certificate, no per-account daily rate-limit wall. | Python | MIT | Beancount users wanting PSD2 bank sync without GoCardless/Nordigen rate limits |

> **Sorting**: By GitHub_Stars (descending). Stars_Badges link to each repo's stargazers page. ⭐

### Additional Strong Open-Source Options

- **openbanking (PyPI)** — Python 3 client SDK for UK Open Banking. **Best for**: UK-specific PSD2 integrations; verify maintenance status (last release ~7 years ago).

---

## ⚙️ Frameworks for Building Custom Systems

| Use Case | Recommended Tool | Why |
|----------|------------------|-----|
| Provider-agnostic Python sync layer with dedupe & local storage | **Mulasharp** | Handles consent flows, expiry, payload normalization, incremental sync across GoCardless, Plaid, TrueLayer, Tink |
| Self-hosted Plaid-style API surface for development | **BridgeX** | OAuth linking, sandbox mode (deterministic mock data), Python/JS SDKs, React admin portal |
| Transaction enrichment without per-call API fees | **matlas** | LLM proposal + deterministic gazetteer resolution with MCC evidence; cost-tiered batching |
| Auditable self-hosted bank scraping with credential isolation | **SlipScan** | Credentials in vault closure, egress restricted to bank endpoints, CI tests against sanitized fixtures |
| Free-tier US bank aggregation for MVP | **fin-infra** | Defaults to Teller's 100 free connections/month with mTLS certificates |

> **No open-source project provides bank coverage equivalent to Plaid's 12,000+ institutions or MX's 16,000+** — you still need provider credentials and PSD2 consent flows. 🔑

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ **Star the repo if you find it useful!**

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **SDKs vs. aggregators are distinct**: Mulasharp, BridgeX, and swissknife-banking-sdk are **SDKs/connectors**—they require you to obtain provider credentials and complete consent flows with Plaid, Tink, or other aggregators. **Plaid, Tink, Yodlee, MX, and Yapily are the aggregators** that hold bank connections and regulatory certifications. You cannot self-host bank connectivity without a licensed provider or PSD2 eIDAS certificate.
- **PSD2 requires eIDAS QWAC certificates for direct bank access**: As one forum discussion notes, PSD2 is the most future-proof path, but the eIDAS QWAC certificate often costs **€3k+/yr**—which is exactly what makes commercial aggregators pricey. Open-source SDKs still require you to obtain these credentials or route through an aggregator.
- **GoCardless/Nordigen is no longer available to new customers**: Invoice Ninja users report GoCardless stopped offering Nordigen API to new customers, and it imposes a **4-requests-per-account-per-day rate limit** that breaks routine imports. Open-banking.io is positioned as an alternative built for self-hosters.
- **matlas makes no accuracy claim for India**: The US pack has MCC ground truth to measure against; the India pack ships without an accuracy claim because no public labeled corpus of Indian bank narrations exists. Do not assume parity.
- **BridgeX and fin-infra sandbox modes use mock data**: BridgeX's sandbox generates deterministic mock data seeded by institutionId + appId—it does not connect to real banks. fin-infra's Teller/Plaid integrations require real credentials for production.

---

---

**Made for fintech developers, accounting platform engineers, and product teams evaluating open banking connectivity and bank feed integration infrastructure.** 🎯

Let's be honest about the gap between open-source SDKs and licensed aggregator connectivity. 💪

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Open-Banking-Bank-Feed-Integrations&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Open-Banking-Bank-Feed-Integrations&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Open-Banking-Bank-Feed-Integrations&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Open-Banking-Bank-Feed-Integrations&type=date&legend=top-left)

---

## ❤️ Support

Thank you for checking out this curated list! If you found it helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing your favorite tools
- 📢 **Sharing** with your network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support helps keep this list updated and maintained for the community! 🙏

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.
