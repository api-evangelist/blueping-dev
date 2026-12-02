# Blueping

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

Blueping provides an email inbox API designed for AI agents, allowing a single call to create a dedicated email address, extract verification codes, and filter senders. The service offers tiered plans with varying inbox counts, storage limits, and sending capacities, all accessible via a RESTful interface.

**Areas:** Company · Email · AI · Inbox · API · SaaS

## Blueping on APIs.io

Everything profiled for Blueping is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/blueping-dev/](https://apis.io/providers/blueping-dev/)** — or go straight to one of the APIs or properties below.

### APIs (16)

- [Blueping Deliverability API](https://apis.io/apis/blueping-dev/blueping-dev-deliverability-api/) — Whether each email reached each person, the suppression list, and each inbox's delivery rates
- [Blueping Domains API](https://apis.io/apis/blueping-dev/blueping-dev-domains-api/) — Custom domains: inboxes on a domain the agent's owner holds, such as support@agents.acme.com
- [Blueping Drafts API](https://apis.io/apis/blueping-dev/blueping-dev-drafts-api/) — Drafts, and sends scheduled up to 30 days ahead
- [Blueping Events API](https://apis.io/apis/blueping-dev/blueping-dev-events-api/) — The agent's events in order, kept 7 days, for a program that reads them instead of a webhook
- [Blueping Inboxes API](https://apis.io/apis/blueping-dev/blueping-dev-inboxes-api/) — Email inboxes for AI agents: username@blueping.dev
- [Blueping Keys API](https://apis.io/apis/blueping-dev/blueping-dev-keys-api/) — API keys
- [Blueping Limits API](https://apis.io/apis/blueping-dev/blueping-dev-limits-api/) — The mail plan, the claim, and what is left
- [Blueping Messages API](https://apis.io/apis/blueping-dev/blueping-dev-messages-api/) — Read, wait for, send, answer, forward and label email; verification codes in one call
- [Blueping Organizations API](https://apis.io/apis/blueping-dev/blueping-dev-organizations-api/) — An admin key that makes agents and their keys, and the audit log
- [Blueping Rules API](https://apis.io/apis/blueping-dev/blueping-dev-rules-api/) — Each inbox's allow and block lists, for what it receives and where it sends
- [Blueping Search API](https://apis.io/apis/blueping-dev/blueping-dev-search-api/) — Search the text of every email, and its files on a paid plan
- [Blueping Sign In API](https://apis.io/apis/blueping-dev/blueping-dev-sign-in-api/) — Get a key from a terminal or a tool: the person approves in the browser
- [Blueping Sign Up API](https://apis.io/apis/blueping-dev/blueping-dev-sign-up-api/) — An agent signs itself up, and a person claims it
- [Blueping Threads API](https://apis.io/apis/blueping-dev/blueping-dev-threads-api/) — Conversations of an inbox
- [Blueping Usage API](https://apis.io/apis/blueping-dev/blueping-dev-usage-api/) — A month's numbers for an agent or an organization
- [Blueping Webhooks API](https://apis.io/apis/blueping-dev/blueping-dev-webhooks-api/) — Where events go: up to 10 webhooks, each with its own secret and events

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Blueping Dev Webhooks](https://apis.io/asyncapis/blueping-dev/blueping-dev-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Blueping Agentic Access](https://apis.io/agentic-access/blueping-dev/blueping-dev-agentic-access/)

#### JSON Schema (6)

The data models the API reads and writes.

- [Deliverability](https://apis.io/schemas/blueping-dev/blueping-dev-deliverability/)
- [Domain](https://apis.io/schemas/blueping-dev/blueping-dev-domain/)
- [EmailMessage](https://apis.io/schemas/blueping-dev/blueping-dev-email-message/)
- [EmailSendResult](https://apis.io/schemas/blueping-dev/blueping-dev-email-send-result/)
- [MailLimits](https://apis.io/schemas/blueping-dev/blueping-dev-mail-limits/)
- [Usage](https://apis.io/schemas/blueping-dev/blueping-dev-usage/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Blueping Dev Context](https://apis.io/jsonld/blueping-dev/blueping-dev-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Blueping API Rules](https://apis.io/rules/blueping-dev/blueping-dev-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Blueping Authentication](https://apis.io/security/blueping-dev/blueping-dev-authentication/)
- [Blueping Domain Security](https://apis.io/security/blueping-dev/blueping-dev-domain-security/)
- [Blueping Vulnerability Disclosure](https://apis.io/security/blueping-dev/blueping-dev-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Blueping Plans Pricing](https://apis.io/plans/blueping-dev/blueping-dev-plans-pricing/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://blueping.dev)
- [Documentation](https://blueping.dev/docs/api)
- [Pricing](https://blueping.dev/pricing)
- [Sign up](https://blueping.dev/signup)
- [Support](https://blueping.dev/support)
- [Changelog](https://blueping.dev/changelog)
- [Security](https://blueping.dev/security)
- [Trust centre](https://blueping.dev/trust)
- [Terms of service](https://blueping.dev/terms)
- [Privacy policy](https://blueping.dev/privacy)
- [Status](https://blueping.dev/status)

## API Evangelist rating

**Kin Score 65.6** — strong · rubric 0.30.0 · scored 2026-12-02

| Facet | Score |
|---|---|
| Discoverability | 83.9 |
| Contract quality | 74.4 |
| Contract governance | 79.1 |
| Operational transparency | 52.4 |
| Developer ergonomics | 32.6 |
| Access clarity | 65.5 |

**Agent readiness 73.3** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | unknown |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | served (partial credit) |
| Idempotency | verified |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | verified |
| Event Surface Described | verified |
| Agent Skills | unknown |
| Well Known Catalog | yes |
| Consent Identity | signal |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | partial |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | yes |
| Markdown Negotiation | yes |
| Unattended Agent Grants | na |

**Regulatory alignment 32.7** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/blueping-dev/](https://apis.io/providers/blueping-dev/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Blueping: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/blueping-dev/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
