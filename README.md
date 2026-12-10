# Loyverse

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Loyverse is a free point of sale (POS) platform for small and independent retail stores, cafes, bars, and restaurants, spanning the Loyverse POS app, Back Office dashboard, Kitchen Display, and Customer Display. The Loyverse API is a documented REST API at https://api.loyverse.com/v1.0 that exposes the same POS data - items and variants, categories, receipts (sales), customers and loyalty, inventory levels, stores, employees, payment types, taxes, discounts, modifiers, suppliers, POS devices, and shifts - so developers can build integrations for accounting, e-commerce order sync, inventory synchronization, loyalty and marketing, e-invoicing compliance, and custom reporting. Authentication is by personal access token (Bearer) or OAuth 2.0 authorization-code flow with scoped permissions, and webhooks push events such as receipts and inventory changes to consumer endpoints.

**Areas:** Point-of-Sale · Retail · Inventory · Cafe and Restaurant · Loyalty · Payments · Commerce

## Loyverse on APIs.io

Everything profiled for Loyverse is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/loyverse/](https://apis.io/providers/loyverse/)** — or go straight to one of the APIs or properties below.

### APIs (15)

- [Loyverse Categories API](https://apis.io/apis/loyverse/loyverse-categories-api/) — Merchandising categories for items.
- [Loyverse Customers API](https://apis.io/apis/loyverse/loyverse-customers-api/) — Customer directory and loyalty program.
- [Loyverse Discounts API](https://apis.io/apis/loyverse/loyverse-discounts-api/) — Discount definitions applied at the POS.
- [Loyverse Employees API](https://apis.io/apis/loyverse/loyverse-employees-api/) — Employees who operate the POS.
- [Loyverse Inventory API](https://apis.io/apis/loyverse/loyverse-inventory-api/) — Stock levels per variant and store.
- [Loyverse Items API](https://apis.io/apis/loyverse/loyverse-items-api/) — Product catalog items, variants, SKUs, and pricing.
- [Loyverse Merchants API](https://apis.io/apis/loyverse/loyverse-merchants-api/) — Merchant account information.
- [Loyverse Modifiers API](https://apis.io/apis/loyverse/loyverse-modifiers-api/) — Item modifiers and options.
- [Loyverse Payment Types API](https://apis.io/apis/loyverse/loyverse-payment-types-api/) — Configured payment types.
- [Loyverse POS Devices API](https://apis.io/apis/loyverse/loyverse-pos-devices-api/) — Registered POS devices per store.
- [Loyverse Receipts API](https://apis.io/apis/loyverse/loyverse-receipts-api/) — Sales receipts with line items, payments, taxes, and refunds.
- [Loyverse Shifts API](https://apis.io/apis/loyverse/loyverse-shifts-api/) — Cash register shifts.
- [Loyverse Stores API](https://apis.io/apis/loyverse/loyverse-stores-api/) — Merchant stores (locations).
- [Loyverse Suppliers API](https://apis.io/apis/loyverse/loyverse-suppliers-api/) — Suppliers for inventory and purchasing.
- [Loyverse Taxes API](https://apis.io/apis/loyverse/loyverse-taxes-api/) — Tax definitions applied to items.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Loyverse Agentic Access](https://apis.io/agentic-access/loyverse/loyverse-agentic-access/)

#### JSON Schema (12)

The data models the API reads and writes.

- [Category](https://apis.io/schemas/loyverse/loyverse-category/)
- [Customer](https://apis.io/schemas/loyverse/loyverse-customer/)
- [CustomersPage](https://apis.io/schemas/loyverse/loyverse-customers-page/)
- [Employee](https://apis.io/schemas/loyverse/loyverse-employee/)
- [InventoryLevel](https://apis.io/schemas/loyverse/loyverse-inventory-level/)
- [InventoryPage](https://apis.io/schemas/loyverse/loyverse-inventory-page/)
- [Item](https://apis.io/schemas/loyverse/loyverse-item/)
- [ItemsPage](https://apis.io/schemas/loyverse/loyverse-items-page/)
- [Receipt](https://apis.io/schemas/loyverse/loyverse-receipt/)
- [ReceiptsPage](https://apis.io/schemas/loyverse/loyverse-receipts-page/)
- [Store](https://apis.io/schemas/loyverse/loyverse-store/)
- [StoresPage](https://apis.io/schemas/loyverse/loyverse-stores-page/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Loyverse Context](https://apis.io/jsonld/loyverse/loyverse-context/)

#### Collections (16)

Postman and Open Collection request collections.

- [Loyverse API](https://apis.io/collections/loyverse/open-loyverse/)
- [Loyverse Categories API](https://apis.io/collections/loyverse/open-loyverse-categories-api/)
- [Loyverse Categories Customers API](https://apis.io/collections/loyverse/open-loyverse-customers-api/)
- [Loyverse Categories Discounts API](https://apis.io/collections/loyverse/open-loyverse-discounts-api/)
- [Loyverse Categories Employees API](https://apis.io/collections/loyverse/open-loyverse-employees-api/)
- [Loyverse Categories Inventory API](https://apis.io/collections/loyverse/open-loyverse-inventory-api/)
- [Loyverse Categories Items API](https://apis.io/collections/loyverse/open-loyverse-items-api/)
- [Loyverse Categories Merchants API](https://apis.io/collections/loyverse/open-loyverse-merchants-api/)
- [Loyverse Categories Modifiers API](https://apis.io/collections/loyverse/open-loyverse-modifiers-api/)
- [Loyverse Categories Payment Types API](https://apis.io/collections/loyverse/open-loyverse-payment-types-api/)
- [Loyverse Categories POS Devices API](https://apis.io/collections/loyverse/open-loyverse-pos-devices-api/)
- [Loyverse Categories Receipts API](https://apis.io/collections/loyverse/open-loyverse-receipts-api/)
- [Loyverse Categories Shifts API](https://apis.io/collections/loyverse/open-loyverse-shifts-api/)
- [Loyverse Categories Stores API](https://apis.io/collections/loyverse/open-loyverse-stores-api/)
- [Loyverse Categories Suppliers API](https://apis.io/collections/loyverse/open-loyverse-suppliers-api/)
- [Loyverse Categories Taxes API](https://apis.io/collections/loyverse/open-loyverse-taxes-api/)

#### Overlays (15)

OpenAPI overlays, including conversational phrasing for each operation.

- [Loyverse Categories Api Phrasing Overlay](https://apis.io/overlays/loyverse/loyverse-categories-api-phrasing-overlay/)
- [Loyverse Customers Api Phrasing Overlay](https://apis.io/overlays/loyverse/loyverse-customers-api-phrasing-overlay/)
- [Loyverse Discounts Api Phrasing Overlay](https://apis.io/overlays/loyverse/loyverse-discounts-api-phrasing-overlay/)
- [Loyverse Employees Api Phrasing Overlay](https://apis.io/overlays/loyverse/loyverse-employees-api-phrasing-overlay/)
- [Loyverse Inventory Api Phrasing Overlay](https://apis.io/overlays/loyverse/loyverse-inventory-api-phrasing-overlay/)
- [Loyverse Items Api Phrasing Overlay](https://apis.io/overlays/loyverse/loyverse-items-api-phrasing-overlay/)
- [Loyverse Merchants Api Phrasing Overlay](https://apis.io/overlays/loyverse/loyverse-merchants-api-phrasing-overlay/)
- [Loyverse Modifiers Api Phrasing Overlay](https://apis.io/overlays/loyverse/loyverse-modifiers-api-phrasing-overlay/)
- [Loyverse Payment Types Api Phrasing Overlay](https://apis.io/overlays/loyverse/loyverse-payment-types-api-phrasing-overlay/)
- [Loyverse Pos Devices Api Phrasing Overlay](https://apis.io/overlays/loyverse/loyverse-pos-devices-api-phrasing-overlay/)
- [Loyverse Receipts Api Phrasing Overlay](https://apis.io/overlays/loyverse/loyverse-receipts-api-phrasing-overlay/)
- [Loyverse Shifts Api Phrasing Overlay](https://apis.io/overlays/loyverse/loyverse-shifts-api-phrasing-overlay/)
- [Loyverse Stores Api Phrasing Overlay](https://apis.io/overlays/loyverse/loyverse-stores-api-phrasing-overlay/)
- [Loyverse Suppliers Api Phrasing Overlay](https://apis.io/overlays/loyverse/loyverse-suppliers-api-phrasing-overlay/)
- [Loyverse Taxes Api Phrasing Overlay](https://apis.io/overlays/loyverse/loyverse-taxes-api-phrasing-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Loyverse API Rules](https://apis.io/rules/loyverse/loyverse-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Loyverse Authentication](https://apis.io/security/loyverse/loyverse-authentication/)
- [Loyverse Domain Security](https://apis.io/security/loyverse/loyverse-domain-security/)

#### OAuth scopes (1)

The permissions the API asks for.

- [Loyverse Scopes](https://apis.io/scopes/loyverse/loyverse-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Loyverse Plans Pricing](https://apis.io/plans/loyverse/loyverse-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Loyverse Rate Limits](https://apis.io/rate-limits/loyverse/loyverse-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Loyverse Finops](https://apis.io/finops/loyverse/loyverse-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://loyverse.com)
- [Documentation](https://developer.loyverse.com/docs/)
- [Getting started](https://help.loyverse.com/help/start)
- [Pricing](https://loyverse.com/pricing)
- [Sign up](https://developer.loyverse.com)
- [Support](https://help.loyverse.com/help/api-marketplace)
- [Blog](https://loyverse.com/blog)
- [Terms of service](https://loyverse.com/terms-use)
- [Privacy policy](https://loyverse.com/privacy-policy)
- [Status](https://loyverse.statuspage.io)

## API Evangelist rating

**Kin Score 30.7** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 50.9 |
| Contract governance | 13.6 |
| Operational transparency | 7.1 |
| Developer ergonomics | 36.9 |
| Access clarity | 6.4 |

**Agent readiness 26.8** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | documented (partial credit) |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 5.4** — Payments

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/loyverse/](https://apis.io/providers/loyverse/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Loyverse: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/loyverse/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
