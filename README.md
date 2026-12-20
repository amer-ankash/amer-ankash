<h1 align="center">DocData Tools</h1>

<p align="center">
  <b>Fast, pay-per-use data tools for documents, websites and CRM lead lists.</b><br>
  Built and maintained by DocData Tools.
</p>

<p align="center">
  <a href="https://apify.com/docdata-tools"><img alt="Published on Apify Store" src="https://img.shields.io/badge/Published%20on-Apify%20Store-97D700?style=for-the-badge"></a>
  <a href="https://github.com/amer-ankash/docdata-tools-showcase"><img alt="Sample inputs and outputs" src="https://img.shields.io/badge/Samples-Input%20%26%20Output-24292f?style=for-the-badge&logo=github"></a>
</p>

---

### What we build

DocData Tools builds focused, high-performance tools that turn messy input into clean, structured data:

- **CRM data hygiene**: audit and deduplicate lead lists before they reach your CRM.
- **Document extraction**: PDFs and scanned images to structured JSON, including tables.
- **Web capture**: clean, full-page website screenshots and PDFs at scale.

Every tool runs on the [Apify](https://apify.com/docdata-tools) platform: no installation, an API for every run, integrations with Make, Zapier, n8n and AI agents (MCP), and transparent pricing shown on each tool's Store page.

### Published Apify Actors

| Tool | Problem it solves | Key features | Price |
|---|---|---|---|
| [**CRM Lead List Auditor & Deduplicator**](https://apify.com/docdata-tools/lead-list-auditor) | Lead lists arrive full of duplicates, invalid addresses, `info@` mailboxes and the wrong job titles, and pollute the CRM. | Duplicate and syntax checks · role-mailbox and free-mail filters · whole-word job title matching with abbreviations (VP, CEO, CMO …) · max contacts per company · every rejected row has a reason · CSV upload or Apify dataset · 100k rows in seconds | [Pricing tab](https://apify.com/docdata-tools/lead-list-auditor/pricing) |
| [**PDF & Image to Structured JSON (OCR + Tables)**](https://apify.com/docdata-tools/pdf-to-json) | Text and tables locked inside PDFs and scans cannot feed spreadsheets, databases or RAG pipelines. | Text layer first, automatic OCR fallback for scanned pages (EN, DE, FR, ES) · tables as rows and key/value records · per-page output for citations · partial results saved before timeouts | [Pricing tab](https://apify.com/docdata-tools/pdf-to-json/pricing) |
| [**Website Screenshot & PDF**](https://apify.com/docdata-tools/website-screenshot) | Screenshots at scale are hard: cookie banners, lazy images, very tall pages and bot blocks. | Full page with lazy-load scrolling · cookie banners from 30+ consent platforms hidden without clicking accept · desktop, laptop, tablet, mobile or custom size · PNG, JPEG or PDF · error pages are not charged | [Pricing tab](https://apify.com/docdata-tools/website-screenshot/pricing) |

Prices can change. The Pricing tab of each tool on Apify Store always shows the current price.

### Performance and privacy

- **Lightweight by design.** The lead list auditor runs without a browser or proxy and audits 100,000 rows in seconds on 512 MB.
- **No hidden data sharing.** Lead lists and documents are processed inside your own Apify run. The tools make no calls to third-party APIs, enrichment services or AI models with your data, and results stay in your own Apify storage, which you can delete at any time.
- **GDPR-conscious.** Tools only process what you send them, keep no copies outside your run, and the lead auditor does no outside lookups of the people in your list.
- **No creator fees.** All three Actors have no separate creator fees: you only pay standard Apify platform usage costs, and each run respects the maximum cost per run you set.

### Samples

See [docdata-tools-showcase](https://github.com/amer-ankash/docdata-tools-showcase) for example inputs and outputs of each tool.

### Contact and feature requests

Questions, bug reports and custom feature requests are welcome through the **Issues** tab on each tool's Apify Store page:

[Lead List Auditor](https://apify.com/docdata-tools/lead-list-auditor/issues) · [PDF to JSON](https://apify.com/docdata-tools/pdf-to-json/issues) · [Website Screenshot](https://apify.com/docdata-tools/website-screenshot/issues)

<p align="center"><sub>The source code of the tools is private. This profile and the showcase repository contain documentation and sample data only.</sub></p>
