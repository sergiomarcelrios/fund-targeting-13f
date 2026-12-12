# fund-targeting-13f

**Every institutional investor in US microcaps, ranked for a specific deal, built entirely from public SEC filings.**

![Deal Fit](docs/deal-fit.png)

> This repo is a showcase: architecture, screenshots and design notes. The source is private.
> Every fund, company and number in the screenshots is synthetic.

## The problem

When a small company raises money, the hard part is not the pitch. It's the list. Which of the ~10,000 funds
that file with the SEC actually buy sub-$500M companies, in this sector, at this check size, and show up for
IPOs rather than only buying later? The usual answer is a stale spreadsheet and a few favorite phone numbers.
The data to do better is public. It's just spread across a dozen SEC datasets that don't share an identifier.

## What it does

- **Maps the whole microcap buyer universe.** Every 13F filer with sub-$500M common stock or ADR exposure over the
  trailing 12 quarters, with per-quarter and cross-quarter metrics: book size, % of book in microcaps, trend,
  typical check, positions, entry style.
- **Deal Fit.** Start from a mandate (IPO or private placement, sector, industry, disease area, raise size,
  expected check, comps) and get every fund ranked for *that* deal, with the score broken into its components.
  IPO weighting leans on new-issue behavior and entry lag; placements lean on conviction and check fit.
- **Reverse Lookup.** Type a ticker and see every holder, past and present, and how ownership moved over time.
  Add up to six comps and funds rank by overlap: the fastest way to find natural buyers for a deal that looks like them.
- **Sector View and QoQ Movers.** Funds ranked by how much of their book sits in a sector's small names, drillable
  sector → industry → modality; new entrants and the biggest quarter-over-quarter increases.
- **Fund profiles.** 12-quarter exposure history, sector mix, holdings flagged new / added / trimmed / exited, and
  evidence from every other source on one drawer.
- **Prospects beyond 13F.** Managers under the 13F threshold (exempt reporting advisers, Form D pooled funds) that
  no 13F screen can see, surfaced as a separate list.
- **Call sheets.** Star funds anywhere, export a call sheet, or print a target book to PDF.

A global market-cap ceiling slider ($1M to $500M) drives every view, and every view recomputes live.

## How it works

```mermaid
flowchart TD
    subgraph S[Public SEC data]
      direction LR
      A[13F-HR datasets] ~~~ B[Form ADV · ERA]
      C[Form D] ~~~ D[13D/13G · Form 144]
      E[PIPE resales · DEF 14A] ~~~ F[N-PORT · 990-PF]
    end

    S --> P[Python pipeline<br/>parse · amendments · value-scale checks]
    P --> M[Security master<br/>OpenFIGI mapping · point-in-time market caps]
    M --> T[Sector + modality tagging<br/>yfinance · SIC · Claude classifier]
    T --> R[Entity resolution<br/>one manager across CIKs, CRDs and names]
    R --> DB[(DuckDB store<br/>checkpointed, resumable)]

    DB --> API[FastAPI + DuckDB<br/>local terminal]
    DB --> BK[Deterministic bake<br/>Parquet bundle]
    BK --> W[Static site<br/>DuckDB-WASM in the browser]
```

**One question, many filings.** A 13F says what a fund held. It doesn't say who runs it, whether it bought the IPO,
or whether it does PIPEs. So each other source is joined in as evidence: Form ADV for the adviser behind the CIK,
13D/13G and Form 144 for large and insider-adjacent stakes, PIPE resale registrations for who participates in
placements, N-PORT for restricted holdings, Form D and the ERA file for managers that never file a 13F.

**Entity resolution is most of the work.** The same manager shows up under several CIKs, a CRD number, a brand
name and a legal name with a different suffix. A union-find graph merges them on hard identifiers first; name
and address matches are allowed only behind guards, because a wrong merge silently moves holdings between funds.
Contested merges go to a review queue instead of being guessed.

**Two engines, one answer.** The same queries run server-side in Python and client-side in DuckDB-WASM, so the
terminal can be shared as a static site with no backend. A lockstep test harness runs both engines on the same
fixtures and diffs the full output, row keys first and then values with tolerance. The bake is byte-deterministic:
three consecutive bakes of an unchanged store must produce identical files, which is what makes "did the data
actually move?" answerable from hashes.

**Coverage is stated, not implied.** Every tab says which sources it is ranked from, which appear only as profile
evidence, and which it doesn't read at all, all generated from one source catalog.

## Screenshots

| | |
|---|---|
| ![Fund Explorer](docs/fund-explorer.png) | ![Reverse Lookup](docs/reverse-lookup.png) |
| Fund Explorer: every microcap holder with lead score, book, sub-cap dollars and 12-quarter trend | Reverse Lookup: every holder of one ticker, ownership over time, and who exited |
| ![Fund profile](docs/fund-profile.png) | ![Sector View](docs/sector-view.png) |
| Fund profile: exposure history, typical check and sector mix | Sector View: funds ranked by share of book in a sector's small names |

## Stack

| Layer | Tools |
|---|---|
| Pipeline | Python, pandas, DuckDB |
| Data | SEC EDGAR structured datasets and filings, OpenFIGI, yfinance |
| Classification | Claude (sector modality and disease area from business summaries) |
| Matching | rapidfuzz, union-find entity graph, hand-reviewed override files |
| Terminal | FastAPI + DuckDB, vanilla JS single-page app |
| Shared site | Parquet bundle, DuckDB-WASM, Cloudflare Pages |
| Tests | pytest (~1,900 tests on synthetic fixtures), Node lockstep harness, Playwright end-to-end checks |

## What I learned

- **Every tiebreak is a bug waiting.** "Pick one row per group" without a key that can't tie gave different answers
  on different runs, and some of those answers were wrong. Determinism checks found real data bugs, not just ordering noise.
- **A small fixture can't catch a tie bug.** Below about a thousand rows the query optimizer hides ordering
  problems; some tests need thousands of synthetic rows on purpose.
- **Say what you didn't read.** A ranking that is silent about its blind spots invites people to assume it saw
  everything. Making each view declare its sources changed how the output got used.
