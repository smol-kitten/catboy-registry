# Plan: PEN module for the operator's website

Task: t-5cc5c7. Status: **planning only**. This document builds nothing, publishes nothing and
deploys nothing. Related: t-094f11 (physical network map for the same site, same publish flow).

**Scope boundary.** This task delivers this document and the mockups only. The later work has two
phases. Each phase is a separate task with its own approval by the operator:

- Phase 1 changes this repository only (the exporter).
- Phase 2 changes the site repository (the page). This task makes no change there.

## Goal

A public page on the operator's website shows the IANA Private Enterprise Number 66963 with an
OID tree browser and an OID lookup. A build step generates the page data only from public files
in this repository, and the operator approves each update before it goes live.

## Given state

Measured on 2026-12-08 against `origin/main` at `21552c0`.

- This repository is **public**: `smol-kitten/catboy-registry` (not `polo-nyan`). CI is on
  GitHub-hosted runners (`.github/workflows/lint.yml`).
- `registry.yaml` holds `pen: 66963`, `assignee` and **35 arcs** (8 active, 27 reserved, 0
  deprecated). Each arc has `oid` (relative), `name`, `status`, `owner`, `since`, `purpose` and
  optional `spec`, `purl`, `repo`, `sysobjectid`, `superseded_by`.
- `tools/gen.py` already renders `docs/arcs.md` (the flat arc table) and the published specs.
  CI fails when `docs/arcs.md` or `specs/` is stale (step "generated docs and published specs
  are current").
- `tools/lint.py` refuses IPv4/RFC 1918/ULA addresses, internal host suffixes, internal host
  ids, keys and tokens in **every tracked file**. `tools/immutability.py` keeps numbers and
  meanings fixed.
- The published MIBs in `specs/snmp/` carry the real number. `smidump -f identifiers` (smitools,
  already installed in CI) resolves **247 nodes** under the enterprise arc: CATBOY-SMI 5,
  CATBOY-AGENT-MIB 33, CATBOY-PKI-MIB 26, CATBOY-FLEET-MIB 28, CATBOY-HOST-MIB 155. That covers
  159 `OBJECT-TYPE` definitions and 7 notifications, each with a `DESCRIPTION`.
- The four software products under `.1.11` point to repositories that are **private** today
  (catboy-agent, cat-waf, pawkit, PongNet). Their names and purls are public through this
  repository. Links to them answer 404 for a visitor.
- No release tag exists in this repository. No machine-readable tree export exists.
- The website is a PHP 8.4 + nginx container with no database (private repo
  `smol-kitten/web-m-schneider.cc`, read-only look). Conventions found there:
  - each page is `src/html/<page>/index.html` plus an `index.curl.php` terminal view, routed by
    `api/curl-router.php`.
  - `<page>.json` / `<page>.xml` go through `api/format-router.php`.
  - the GarageBook project page (`src/html/projects/garage/index.php`) reads a **static export
    from a git submodule** (`garagebook`). The site never talks to the source app. This is the
    pattern to reuse.
  - pages are German first (`lang="de"`), with CSS tokens in `assets/css/style.css`.

### Data source inventory

| Fact on the page | Public source file | Today |
|---|---|---|
| Enterprise number, assignee | `registry.yaml` (`pen`, `assignee`) | present |
| Assignment date (2026-09-25), IANA link | `README.md` (prose only) | **missing as a field** |
| Arc tree: oid, name, status, owner, since, purpose | `registry.yaml` `arcs[]` | present, 35 arcs |
| Spec link per arc | `registry.yaml` `spec` | present on 22 arcs (relative paths) |
| Correction history | `registry.yaml` `superseded_by` | field exists, 0 uses |
| MIB objects: name, OID, kind, syntax, access, description | `specs/snmp/CATBOY-*.txt` | present, 247 nodes; needs `smidump` to resolve |
| X.509 extension and CMS attribute OIDs | `specs/x509/CatboyExtensions.asn1`, `specs/cms/CatboySignedAttributes.asn1` | present; same OIDs as arcs `.1.2.1`–`.1.2.3` |
| Software products and the sub-arc grammar | `registry.yaml` `.1.11.*`, `specs/software/README.md`, `channels.yaml` | present; product repos private |
| Syslog SD-IDs (`catboy@66963`, …) | `specs/syslog/sd-ids.yaml` | present, 4 ids (not OIDs; a side table) |
| DHCP vendor sub-options | `specs/dhcp/vendor-options.yaml` | present, 6 codes (side table) |
| DNS-SD service | `specs/dns-sd/services.yaml` | present, 1 service (side table) |
| UUID namespace value | `specs/uuid/namespace.md` | present (prose, one value) |
| Human-readable intro text (DE/EN) | none | **missing** |
| "Last changed" per arc | git history of `registry.yaml` | derivable, not a field |

## Requirements

1. The page shows the number, the assignee, the full arc tree and the MIB nodes below each module arc.
2. A visitor can look up a full OID (`1.3.6.1.4.1.66963.…`) or a relative OID (`.1.4.2`). The page shows the deepest known node and its parents.
3. Each node shows name, status, purpose or MIB description, and a link to its spec in this repository.
4. Each node has a stable URL. The same data is available as `.json` and in the terminal view, like the other pages.
5. The build reads **only** tracked files of this public repository at a pinned commit.
6. No private content, no secret, no address, no internal hostname reaches the export or the page. The existing lint gate covers the export.
7. Nothing goes live without a human check. The operator approves each update.
8. Must NOT happen during this task: a build of the module, a publish, a deploy, a release tag, a change to the site repository, a change to repository settings.

## Options considered

| # | Option | Verdict |
|---|---|---|
| A | The site fetches `registry.yaml` and the MIBs from GitHub at request time and parses them in PHP. | Rejected. No human check, a runtime dependency on GitHub, and PHP has no SMI parser. |
| B | The registry generates a static `pen-tree.json`. The site pins this repository as a **git submodule** and reads the file. A submodule bump PR is the review point. | **Chosen.** Same pattern as GarageBook. The diff is reviewable. The lint already scans generated output. |
| C | The registry generates finished HTML pages and the site copies them. | Rejected. The site layout, the German text and the curl views belong to the site, not to the registry. |
| D | A small separate service (API) answers lookups. | Rejected. A new container for 282 nodes. The site is DB-free on purpose. |
| E | Release-asset export: CI attaches `pen-tree.json` to a release tag; the site downloads a pinned release. | Not now. It needs release tags, and those are out of scope. Keep as a later swap for the submodule. |

## Chosen approach

The registry owns the data and its correctness: `tools/gen.py` gets a new output,
`docs/pen-tree.json`, built from `registry.yaml` plus `smidump` output, committed and checked for
staleness in CI like `docs/arcs.md`. The site owns the presentation: one page `/pen/` reads the
export from a pinned submodule, with a client-side search and per-node URLs. The human check is
the submodule bump PR in the site repository. That PR carries a generated change summary and a
local preview. The operator merges it, and the existing deploy of `main` publishes.

The architecture does not depend on Q2–Q10. Those answers change the page details only. Q1
(site and path) changes Phase 2 only.

### Export format (draft)

```json
{
  "schema": 1,
  "pen": 66963,
  "base": "1.3.6.1.4.1.66963",
  "assignee": "Marc Schneider",
  "assigned": "2026-09-25",
  "source": {"repo": "https://github.com/smol-kitten/catboy-registry", "commit": "<sha>",
             "smidump": "<smitools version>"},
  "nodes": [
    {"oid": "1.4.2", "name": "snmp-agent-mib", "kind": "arc", "status": "active",
     "since": "2026-09-25", "owner": "catboy.systems", "text": "CATBOY-AGENT-MIB module …",
     "spec": "specs/snmp/CATBOY-AGENT-MIB.txt"},
    {"oid": "1.4.2.1.1", "name": "catboyAgentEnrolmentId", "kind": "scalar",
     "module": "CATBOY-AGENT-MIB", "syntax": "DisplayString", "access": "read-only",
     "text": "<DESCRIPTION>"}
  ],
  "side_tables": {"syslog_sd_ids": [], "dhcp_suboptions": [], "dns_sd": []}
}
```

Rules for the exporter:

- Field allowlist. The exporter copies only the fields named above. It never copies free keys.
- `oid` is relative to `base`, so a dotted string never stands alone with four parts. A bare
  four-part relative OID matches the lint's IPv4 rule. Store all relative OIDs in the
  exporter's output with a leading dot (`.1.4.2`) or as arrays.
- Output is sorted by OID arc (numeric) and has no timestamp. The same commit and the same
  smitools version give the same bytes.
- The export records the smitools version. CI pins the runner image (`ubuntu-24.04`, not
  `ubuntu-latest`). A smitools change then shows as a diff in the staleness check, not as silent drift.
- "Last changed" per arc is not in schema 1. If the operator wants it, it comes from
  `git log` of the pinned commit, which is still tracked public data.
- `repo` links of private products are dropped, or marked `"public": false`, until the operator decides (question Q4).
- MIB nodes merge into the arc tree. An arc and a MIB module root with the same OID become one
  node with both texts (`.1.4`, `.1.4.1`–`.1.4.6`, `.1.4.99`).

### Page design variants

Static mockups with real public data are in [`docs/mockups/`](mockups/). They use no server
and no external script.

| Variant | File | Idea | Fits |
|---|---|---|---|
| 1 Explorer | [`mockups/v1-explorer.html`](mockups/v1-explorer.html) | Collapsible tree on the left, detail card on the right, search on top. | Desktop; shows the whole structure. |
| 2 Lookup first | [`mockups/v2-lookup.html`](mockups/v2-lookup.html) | One big OID input, breadcrumb of parents, card of the node and its children. Top-level arcs as tiles below. | Mobile; "what is this OID?" visitors. |
| 3 Terminal | [`mockups/v3-curl.txt`](mockups/v3-curl.txt) | `curl m-schneider.cc/pen/.1.4.2` output in the site's box style. | The curl surface; every variant needs it anyway. |

Recommendation: variant 2 as the default view, with variant 1's tree as a second tab, plus
variant 3 as the curl sidecar. Q2 asks the operator.

### Build and update process (with the human check)

```
registry PR (arcs/MIBs change)  -> reviewed + lint + immutability -> merged to main
   |                                                     CI: docs/pen-tree.json is current
   v
site: "pen: bump registry to <sha>" PR   (manual command first; later a weekly job)
   |   - submodule moves to the new commit
   |   - CI posts a change summary: nodes added / status changed / removed (must be 0),
   |     and the FULL old/new text of every new or changed purpose and DESCRIPTION
   |   - CI runs a leak gate on the export (allowlist + the registry lint patterns)
   |   - preview: docker compose up locally, or screenshots attached to the PR
   v
operator reads the summary + preview, types OK / merges   <-- the human check
   v
existing deploy of site main publishes  (no extra deploy step)
```

The summary shows text, not only counts. The operator reads every newly exposed sentence, because
the lint catches addresses and secrets but not text that is merely unwanted on a personal page.
A removed node or a changed name of a merged arc fails the summary step. The immutability rule
forbids both, so either signals a bug in the exporter.

## Steps

These are the steps of the **later build**. None runs in this task.

**Phase 1: exporter in this repository.** Starts after the operator's OK on this plan.

1. In this repository, add `pen-tree.json` rendering to `tools/gen.py`. Use `smidump -f identifiers` and `smidump -f python` for MIB fields.
2. Add an `assigned` field (top level) to `registry.yaml` and `schema/registry.schema.json`, if the operator agrees (Q6).
3. Add `docs/pen-tree.json` to the CI staleness check in `.github/workflows/lint.yml`.
4. Pin the lint job to `runs-on: ubuntu-24.04` and write the smitools version into the export.
5. Add an exporter test. Check the node count (35 arcs + MIB nodes − shared OIDs). Check that no bare four-part dotted string exists. Check that the output is byte-stable.
6. Merge that registry PR after review.

**Phase 2: page in the site repository.** A separate task with its own plan and approval. It
starts only after Phase 1 is merged and the operator answers Q1.

7. In the site repository, add the submodule `catboy-registry`, pinned to the merge commit.
8. Add `src/html/pen/index.html`, `pen/index.curl.php`, a `/pen` entry in `curl-router.php` and `format-router.php`, and a link from `/projects/`.
9. Add `tools/pen-bump.sh` (or a CI job) that moves the submodule and writes the change summary.
10. Open the site PR. The operator previews it and decides.

## Verification

- For this planning PR: `python3 tools/lint.py --strict` reports 0 findings with the plan and the mockups tracked.
- Measured 2026-12-08: the lint scans a tracked `docs/pen-tree.json`. A sample export with a bare
  four-part relative OID (arcs 1, 4, 2 and 1 joined by dots, no leading dot) gave 1 finding
  ("IPv4 address"). The same sample with `.1.4.2` gave none. So the
  existing lint gate covers the export, and the leading-dot rule is necessary. The lint does not
  flag a private repository URL. The field allowlist and Q4 handle that.
- Note: the lint reads `git ls-files`. Run it after `git add`, or an untracked file is not scanned.
- The three mockups open in a browser from the file system without network access.
- For the later build: the exporter test passes. `docs/pen-tree.json` has 282 − 8 = 274 nodes at today's data. That is 35 arcs plus 247 MIB nodes (including the enterprise root), minus 8 shared OIDs: `.1`, `.1.4`, `.1.4.1`, `.1.4.2`, `.1.4.3`, `.1.4.5`, `.1.4.6`, `.1.4.99`. Measured with `smidump` and `registry.yaml`. Recount when the build starts.
- For the later build: lookup of `1.3.6.1.4.1.66963.1.4.2.1.1` shows `catboyAgentEnrolmentId` with the breadcrumb `catboy-systems › snmp › snmp-agent-mib › catboyAgentObjects`.
- For the later build: the leak gate fails a test export that holds a private address.

## Risks

| Risk | Response |
|---|---|
| A MIB `DESCRIPTION` or an arc purpose reveals more than the operator wants on a personal page (for example, the CATBOY-HOST-MIB security-posture objects). | All of it is public already here. Still ask (Q3). Offer a depth limit per module. |
| Links to private product repositories give 404. | Drop or mark them (Q4). |
| A relative OID in the export matches the lint's IPv4 rule and blocks CI. | Use the leading dot or arrays (exporter rule above). |
| `smidump` output changes between smitools versions. | Pin to the version CI installs; the staleness check shows any drift as a diff. |
| The submodule bump is forgotten, so the page lags. | Show "data as of <commit, date>" on the page. Add the weekly bump job later. |
| The site's edge rate limit (site roadmap item A1) blocks curl bursts on `/pen/…`. | Out of scope here. It is a known site issue. |
| The operator picks a different site or path. | The export does not depend on the site. Only steps 6–9 change. |

## Questions only the operator can answer

1. **Q1 Site and path.** Is the page on m-schneider.cc? Which path: `/pen/`, `/oid/` or `/projects/pen/`?
2. **Q2 Design.** Which variant, or the recommended mix (lookup default, tree tab, curl view)?
3. **Q3 Depth.** Show all 247 MIB nodes, or only the arcs plus the module roots? Show the CATBOY-HOST-MIB objects?
4. **Q4 Private products.** List catboy-agent, CatWAF, pawkit and PongNet with names only, or hide `.1.11` children until the repositories are public?
5. **Q5 Language.** German first like the other pages, English, or both?
6. **Q6 Assignment date.** May `registry.yaml` get a top-level `assigned: 2026-09-25` field (the immutability rule then guards it)?
7. **Q7 Update rhythm.** Manual bump only, or a weekly job that opens the bump PR for review?
8. **Q8 Side tables.** Show syslog SD-IDs, DHCP sub-options and the DNS-SD service on the page?
9. **Q9 Contact.** The MIBs name `hostmaster@catboy.systems` as contact. Show it on the page, or link the site's contact page only?
10. **Q10 Scratch arc.** Hide `.9` (scratch, never stable) and `.2` (personal, empty), or show them greyed?

## Review reconciliation (round 1)

A second model reviewed the first draft (verdict: reject). Actions:

| Point | Action |
|---|---|
| The boundary between this task and the site-repository work is not clear. | **Adopted.** Added "Scope boundary" and split the steps into Phase 1 and Phase 2, each with its own approval. |
| `smidump` output is not pinned to the commit. | **Adopted.** The export records the smitools version, and CI pins the runner image (step 4). |
| The claim "the lint covers the export" is not verified. | **Adopted.** Measured, see Verification. |
| The change summary counts nodes but does not show new free text. | **Adopted.** The summary shows the full old/new text. |
| The approach is not chosen while Q1–Q10 are open. | **Rebutted.** The architecture is independent of Q2–Q10. Q1 affects Phase 2 only. A planning deliverable must list the operator's questions. |
| Alternative: the site fetches a pinned raw URL at build time. | **Undecided.** It removes the submodule. The site has no build step today (PHP serves files directly), so a fetch needs a new deploy hook. Phase 2 can choose. |
| Alternative: copy a static bundle by hand. | **Rejected.** No reviewable diff, and the copy drifts. |

Further rounds stop here.
