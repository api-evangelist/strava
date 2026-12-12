# Strava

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

Strava is a popular fitness tracking app and social network that allows athletes to track and analyze workouts including running, cycling, swimming, and 200+ other sport types. The Strava API enables developers to access athlete profiles, activities, segments, routes, clubs, gear, and time-series data streams. OAuth 2.0 is used for authentication with granular scope control. Rate limits apply: 100 requests per 15 minutes, 1000 per day.

**Areas:** Cycling · Fitness · Fitness Tracking · Running · Sports

## Strava on APIs.io

Everything profiled for Strava is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/strava/](https://apis.io/providers/strava/)** — or go straight to one of the APIs or properties below.

### APIs (8)

- [Strava Activities API](https://apis.io/apis/strava/strava-activities-api/) — Create, read, update, and delete workout activities. Activities represent recorded workouts including runs, rides, swims, and 200+ other sport types.
- [Strava Athletes API](https://apis.io/apis/strava/strava-athletes-api/) — Access athlete profiles and statistics. Retrieve the authenticated athlete's profile and update their preferences.
- [Strava Clubs API](https://apis.io/apis/strava/strava-clubs-api/) — Access Strava clubs — groups of athletes. View club details, members, and recent club activities.
- [Strava Gear API](https://apis.io/apis/strava/strava-gear-api/) — Access athlete gear (bikes and shoes) used during activities.
- [Strava Routes API](https://apis.io/apis/strava/strava-routes-api/) — Access and manage athlete-created routes. Routes are planned courses for rides or runs.
- [Strava Segment Efforts API](https://apis.io/apis/strava/strava-segment-efforts-api/) — Access segment efforts — an athlete's attempt at a specific segment. Includes time, pace, and power data for each effort.
- [Strava Segments API](https://apis.io/apis/strava/strava-segments-api/) — Access segments — specific sections of road or trail that athletes compete on. View segment details, starred segments, and leaderboards.
- [Strava Streams API](https://apis.io/apis/strava/strava-streams-api/) — Access time-series data streams for activities and segments, including GPS coordinates, heart rate, power, cadence, speed, and altitude.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (2)

Event-driven and webhook contracts.

- [Strava Webhooks](https://apis.io/asyncapis/strava/strava-webhooks/)
- [Strava Webhooks API](https://apis.io/asyncapis/strava/strava-webhooks-asyncapi/)

#### Event channels (1)

Individual events and webhooks the provider emits.

- [webhook/callback](https://apis.io/channels/strava/webhook-callback/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [strava](https://apis.io/servers/strava/strava/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Strava Agentic Access](https://apis.io/agentic-access/strava/strava-agentic-access/)

#### JSON Schema (19)

The data models the API reads and writes.

- [Strava Activity](https://apis.io/schemas/strava/strava-activity/)
- [ActivityStats](https://apis.io/schemas/strava/strava-activity-stats/)
- [Comment](https://apis.io/schemas/strava/strava-comment/)
- [DetailedActivity](https://apis.io/schemas/strava/strava-detailed-activity/)
- [DetailedAthlete](https://apis.io/schemas/strava/strava-detailed-athlete/)
- [DetailedClub](https://apis.io/schemas/strava/strava-detailed-club/)
- [DetailedGear](https://apis.io/schemas/strava/strava-detailed-gear/)
- [DetailedSegment](https://apis.io/schemas/strava/strava-detailed-segment/)
- [DetailedSegmentEffort](https://apis.io/schemas/strava/strava-detailed-segment-effort/)
- [Lap](https://apis.io/schemas/strava/strava-lap/)
- [Route](https://apis.io/schemas/strava/strava-route/)
- [SegmentLeaderboard](https://apis.io/schemas/strava/strava-segment-leaderboard/)
- [StreamSet](https://apis.io/schemas/strava/strava-stream-set/)
- [SummaryActivity](https://apis.io/schemas/strava/strava-summary-activity/)
- [SummaryAthlete](https://apis.io/schemas/strava/strava-summary-athlete/)
- [SummaryClub](https://apis.io/schemas/strava/strava-summary-club/)
- [SummarySegment](https://apis.io/schemas/strava/strava-summary-segment/)
- [UpdatableActivity](https://apis.io/schemas/strava/strava-updatable-activity/)
- [Zones](https://apis.io/schemas/strava/strava-zones/)

#### JSON Structure (1)

Data models expressed in JSON Structure.

- [Strava Activity Structure](https://apis.io/json-structure/strava/strava-activity-structure/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Strava Context](https://apis.io/jsonld/strava/strava-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [Strava Vocabulary](https://apis.io/vocabularies/strava/strava-vocabulary/)

#### Examples (3)

Example requests and responses.

- [Strava Get Athlete Example](https://apis.io/examples/strava/strava-get-athlete-example/)
- [Strava Get Segment Leaderboard Example](https://apis.io/examples/strava/strava-get-segment-leaderboard-example/)
- [Strava List Activities Example](https://apis.io/examples/strava/strava-list-activities-example/)

#### Collections (9)

Postman and Open Collection request collections.

- [Strava API](https://apis.io/collections/strava/open-strava/)
- [Strava Activities API](https://apis.io/collections/strava/open-strava-activities-api/)
- [Strava Activities Athletes API](https://apis.io/collections/strava/open-strava-athletes-api/)
- [Strava Activities Clubs API](https://apis.io/collections/strava/open-strava-clubs-api/)
- [Strava Activities Gear API](https://apis.io/collections/strava/open-strava-gear-api/)
- [Strava Activities Routes API](https://apis.io/collections/strava/open-strava-routes-api/)
- [Strava Activities Segment Efforts API](https://apis.io/collections/strava/open-strava-segment-efforts-api/)
- [Strava Activities Segments API](https://apis.io/collections/strava/open-strava-segments-api/)
- [Strava Activities Streams API](https://apis.io/collections/strava/open-strava-streams-api/)

#### Overlays (8)

OpenAPI overlays, including conversational phrasing for each operation.

- [Strava Activities Api Phrasing Overlay](https://apis.io/overlays/strava/strava-activities-api-phrasing-overlay/)
- [Strava Athletes Api Phrasing Overlay](https://apis.io/overlays/strava/strava-athletes-api-phrasing-overlay/)
- [Strava Clubs Api Phrasing Overlay](https://apis.io/overlays/strava/strava-clubs-api-phrasing-overlay/)
- [Strava Gear Api Phrasing Overlay](https://apis.io/overlays/strava/strava-gear-api-phrasing-overlay/)
- [Strava Routes Api Phrasing Overlay](https://apis.io/overlays/strava/strava-routes-api-phrasing-overlay/)
- [Strava Segment Efforts Api Phrasing Overlay](https://apis.io/overlays/strava/strava-segment-efforts-api-phrasing-overlay/)
- [Strava Segments Api Phrasing Overlay](https://apis.io/overlays/strava/strava-segments-api-phrasing-overlay/)
- [Strava Streams Api Phrasing Overlay](https://apis.io/overlays/strava/strava-streams-api-phrasing-overlay/)

#### Governance rules (3)

Spectral rulesets for the provider's contracts.

- [Strava — asyncapi rules](https://apis.io/rules/strava/strava-asyncapi-spectral-rules/)
- [Strava — jsonschema rules](https://apis.io/rules/strava/strava-jsonschema-spectral-rules/)
- [Strava API Rules](https://apis.io/rules/strava/strava-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Strava Authentication](https://apis.io/security/strava/strava-authentication/)
- [Strava Domain Security](https://apis.io/security/strava/strava-domain-security/)
- [Strava Vulnerability Disclosure](https://apis.io/security/strava/strava-vulnerability-disclosure/)

#### OAuth scopes (1)

The permissions the API asks for.

- [Strava Scopes](https://apis.io/scopes/strava/strava-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Strava Plans Pricing](https://apis.io/plans/strava/strava-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Strava Rate Limits](https://apis.io/rate-limits/strava/strava-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Strava Finops](https://apis.io/finops/strava/strava-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.strava.com)
- [Documentation](https://developers.strava.com/docs/)
- [Getting started](https://developers.strava.com/docs/getting-started)
- [Pricing](https://www.strava.com/pricing)
- [Support](https://support.strava.com)
- [Changelog](https://stories.strava.com/topics/whats-new)
- [Blog](https://blog.strava.com)
- [Terms of service](https://www.strava.com/legal/api)
- [Privacy policy](https://www.strava.com/legal/privacy)
- [GitHub](https://github.com/strava)
- [Status](https://status.strava.com)

## API Evangelist rating

**Kin Score 52.5** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 68.3 |
| Contract quality | 65.1 |
| Contract governance | 13.6 |
| Operational transparency | 42.9 |
| Developer ergonomics | 48.8 |
| Access clarity | 46.8 |

**Agent readiness 51.3** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | verified |
| Auth Clarity | served (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | — |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | verified |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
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
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 40.2** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/strava/](https://apis.io/providers/strava/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Strava: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/strava/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
