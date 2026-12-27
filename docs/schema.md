# South Tees Public System Map

An interactive, self-hosted network map of the South Tees public system (Middlesbrough + Redcar & Cleveland). Fully owned, open stack, no SaaS. Graph Commons was trialled and dropped (AI-first relaunch, upsell-heavy, degraded); this build replaces it and ports directly into `rcvda-core` later (see `Self-Hosted Spec.md`).

## What to open

**`South Tees Public System Map.html`** — double-click to open in any browser. Self-contained (Cytoscape.js from CDN, data embedded). Current state: 91 nodes, 119 relationships.

## The data

**`system-data.json` is the single source of truth.** The HTML is generated from it. (The old `nodes.csv` / `edges.csv` / `.xlsx` were for the abandoned Graph Commons route and are no longer maintained.)

> **Note:** parts of this file describe the earlier South Tees / Middlesbrough-only build. The current
> model is **Tees Valley-wide and coded** (~399 nodes / 578 edges) with switchable geography lenses —
> see `geography.md` for the coded `area` / `ceremonial` / `constituency` scheme and the lenses.

## People, appointments & mandates

People are **first-class records** in a top-level `people` array, referenced by role nodes via
`person_ref` — so a person exists once even when they hold several roles, and their provenance is
layered into two distinct facts:

- **Registry** (`people[]`): each has `id` (`person:<slug>`), `name`, and `kind` (`elected` |
  `officer`). Elected members also carry `dc_id` (Democracy Club person ID) and a `mandate` block —
  `office`, `election_id` ([uk-election-ids](https://democracyclub.github.io/uk-election-ids/)),
  `source` (Democracy Club), `term` — the independent evidence they were *elected*. Officers have no
  mandate.
- **Appointment** (on the role node): `person_ref` links to the registry and `appointed` =
  `{ source, as_of }` records the evidence this person holds *this* post (council cabinet record, org
  chart, etc.) and the date confirmed.

So a councillor's *mandate* (elected to a ward) is sourced once on the person; each *appointment*
(Leader, a portfolio, a board seat) is sourced per role. Officers get an appointment source only.
When a post-holder changes you touch `person` / `person_ref` / `appointed` — never the body's
structural `source`. (On role nodes the old node-level `source` moved into `appointed.source`;
organisation/body nodes keep `source`.)

**Identifiers.** People use Democracy Club person IDs (`dc_id`); elections use uk-election-ids
(`election_id`) — the same coded-ID discipline the org side uses (FTC OrgIDs). Current state: 121
people (26 elected, 95 officer) migrated from the old flat `person` string; `dc_id` / `election_id` /
mandate `source` / `term` are stubbed (null) and populated by **`tools/enrich_mandates.py`**, which
pulls each elected member's winning candidacy from the Democracy Club candidates API (see
`tools/README.md`).

## The model — two cross-cutting structures

The core insight, per the English elected-mayor/cabinet model: political portfolios and officer directorates are **separate structures that deliberately cross-cut**. The map captures both as distinct relationship types:

- **Between organisations** (grey) — commissioning, funding, statutory partnerships, membership.
- **Officer line management** (blue) — the management chain: Head → Corporate Director → Chief Executive.
- **Political / portfolio oversight** (pink, dashed) — the Mayor chairs the Executive; each cabinet member holds a portfolio; the portfolio holder politically oversees a function, cutting across the officer directorates.

The worked example: Cllr Jan Ryles (Public Health portfolio) *politically oversees* Mark Adams (Joint Director of Public Health), who is *line-managed by* Louise Grabham (Corporate Director, Adult Social Care & Health). Two edges of different kinds landing on the same person.

### Node types

Top-level bodies are coloured by type (statutory, NHS, emergency, partnership/board, VCSE, education, funder, programme, representative body, role/post). Inside an organisation, nodes are coloured by role: **officer** (slate, rectangle), **cabinet member** (magenta, diamond), **committee** (purple, hexagon). Dashed orange outline = flagged to verify.

Every node also carries a **geography tier** (local / sub-regional / regional / national) so you can filter the map to a footprint.

### Branch sites

A **branch site** is a physical premises of a GP practice that patients know by its own name (e.g. Manor House, Lagan) but which is not a separately registered practice. It is modelled as its own node so it is searchable and visible under its own name, without ever duplicating the practice's relationships:

- `subtype: "branch"`, `type: "NHS body"`, `group: "Primary care"`.
- `org` is set to the parent practice's **PCN** (not the practice label), so the viewer clusters and reveals the branch alongside that PCN's practices when the PCN is expanded.
- A `branch of` edge (`kind: "membership"`) from the branch to its **parent practice** node carries the true relationship — this is what the detail panel and any traversal read.
- **Relationships stay on the parent practice.** PCN membership, commissioning and service coverage (e.g. social prescribing) are recorded once, on the practice; the branch inherits them through its `branch of` link and never carries duplicate edges.

Examples: Manor House Surgery (branch of Normanby Medical Centre) and Lagan Surgery (branch of South Grange Medical Centre), both in Eston PCN. Where a former standalone practice has merged into another but kept its name as a branch (Manor House, whose ODS registration A81043 closed 30/06/2024 and merged into Normanby), the branch node preserves the patient-facing name and records the merger in its description.

## Using the viewer

- **Click an organisation** (e.g. Middlesbrough Council) to expand its internal structure; click again or use the sidebar to collapse. Middlesbrough is the fully-built template; other bodies are top-level only so far.
- **Click any node** for a detail panel that groups its connections into political oversight, officer line management, and links to other bodies.
- Filter by **node type** (click the legend) or **geography tier**; switch **layout**; **search** to jump to any node.

## What's in, and what still needs you

Middlesbrough Council is built out from primary sources (the council org chart you provided + the moderngov democratic-services record):

- **Officer structure:** CEO Erik Scollay; six Corporate Directors (Field, Humble, Grabham, Benjamin, Horniman, and Children's Services — Julie Longworth, interim) and their heads of service. Verified against the November 2026 organisation chart; the Children's directorate is now fully built.
- **Political structure:** the nine-member Executive with portfolios — Cooke (Mayor/Chair), Storey (Deputy Mayor, Education & Culture), Rostron (Adult Social Care), Henman (Children's Services), Furness (Development), Gavigan (Environment & Sustainability), Walker (Finance), Blades (Neighbourhoods), Ryles (Public Health).
- **Mayoral appointments** into the wider system (TVCA Cabinet, Live Well South Tees, Cleveland Police & Crime Panel, Middlesbrough Development Corporation, and regional/national bodies), tiered.

**To confirm on your return:**

1. Only **Ryles → Adams** (Public Health) is drawn as a portfolio→officer oversight link — the one you confirmed. The other seven portfolios need their officer/function links added; suggested mappings are noted below for you to approve rather than me guessing.
2. Items flagged `verify` (dashed outline) — mostly named post-holders elsewhere and a few body names.

### Suggested portfolio → officer links (NOT yet drawn — for your approval)

- Finance (Walker) → Corporate Director, Finance (Humble)
- Environment & Sustainability (Gavigan) → Corporate Director, Environment, Communities & Culture (Field)
- Neighbourhoods (Blades) → Head of Neighbourhoods (Walker), under Field
- Adult Social Care (Rostron) → Corporate Director, Adult Social Care & Health (Grabham)
- Children's Services (Henman) → Children's Corporate Director (to be added)
- Development (Furness) → Corporate Director, Regeneration & Housing (Horniman)
- Education & Culture (Storey) → split across Children's (education) and Field's Head of Culture

## Sources

Each node records its source (shown as a link in the detail panel):

- **Middlesbrough Council officer / senior leadership structure** — [Council organisation chart (November 2026 PDF)](https://www.middlesbrough.gov.uk/media/eyqo2iiq/organisation-chart-nov26.pdf) — current; supersedes the June 2026 chart. This is the authoritative source for the full officer tree (CEO, Corporate Directors, Service Directors, Heads across all six directorates including Children's).
- **Middlesbrough Executive / cabinet and portfolios** — [moderngov democratic-services record](https://middlesbrough.moderngov.co.uk/mgCommitteeDetails.aspx?ID=1146) and individual member pages.
- **Primary Care Networks and GP practices** — RCVDA's "Tees Valley Primary Care Networks" dataset, sourced from [NHS NE&NC — Tees Valley PCNs](https://northeastnorthcumbria.nhs.uk/media/rl5ppbrf/tees-valley-pcns.pdf). 14 PCNs (each commissioned by the ICB, with Clinical Director noted) containing 80 GP practices; expand a PCN to see its practices.
- **Redcar & Cleveland Borough Council officer structure** — [R&C Senior Management Structure (PDF)](https://www.redcar-cleveland.gov.uk/sites/default/files/2026-02/Senior%20Management%20Structure.pdf). Full officer tree, CEO Brian Archer down to service-manager level. Notes: the Director of Public Health is the **joint South Tees post held by Mark Adams** (legal name Christopher Mark Adams) — modelled as one shared node linked to both councils; **Victoria Wilson** (AD Commissioning & Social Care Resources) is dual-hatted across Children's and Adults, modelled once; several **Public Health posts are 50% shared services with Middlesbrough**.
- **Redcar & Cleveland Cabinet** — [R&C Cabinet page](https://www.redcar-cleveland.gov.uk/councillors-and-committees/the-cabinet-and-cabinet-papers); nine members (Leader Cllr Alec Brown + eight portfolio holders), each also linked to their individual moderngov record.

**Source coverage:** 229 of 279 nodes carry a source link (shown in the detail panel). The ~50 without one are the original sector-knowledge seed — top-level bodies (councils, trusts, boards, VCSE, funders) and the five LA-area containers — i.e. the `verify`-flagged items still to be sourced/confirmed.

*Middlesbrough + Redcar & Cleveland councils (officer + cabinet) and Tees Valley PCNs/practices complete as of 2026-07-25. Remaining: source the seed bodies; the 7 Middlesbrough + R&C portfolio→officer oversight links; other bodies' internals.*
