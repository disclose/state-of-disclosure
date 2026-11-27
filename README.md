<div align="center">

<a href="https://disclose.io"><img src="docs/marquee.png" alt="state-of-disclosure · disclose.io" width="820"></a>

# state-of-disclosure

### The **safe-harbor scoreboard** — how the world's biggest companies actually handle disclosure, measured with rigorous evidence and published. Powered by [directory.disclose.io](https://directory.disclose.io).

<p>
<a href="LICENSE"><img src="https://img.shields.io/github/license/disclose/state-of-disclosure?color=5B3AB6&label=license" alt="license"></a>
<a href="https://state.disclose.io"><img src="https://img.shields.io/badge/live-state.disclose.io-5B3AB6" alt="live state.disclose.io"></a>
<img src="https://img.shields.io/badge/rubric-L0%E2%80%93L5-5B3AB6" alt="rubric L0%E2%80%93L5">
<a href="https://github.com/disclose/state-of-disclosure/issues"><img src="https://img.shields.io/badge/PRs-welcome-5B3AB6" alt="PRs welcome"></a>
</p>

*Part of **[the disclose.io Project](https://disclose.io)** — the open, vendor-neutral infrastructure for vulnerability disclosure. [Browse the ecosystem →](https://github.com/disclose)*

</div>

---


# state-of-disclosure

A living one-page snapshot of the disclose.io ecosystem — every organisation in `directory.disclose.io` mapped against the disclose.io security maturity model, plus the canonical archive of legal threats against researchers, the registry of bug-bounty/VDP platforms, and the rest of the disclose.io stack.

The build sweeps `directory.disclose.io` for all ~27.5k programs, fetches detail-page criteria for the higher-tier ones (L3–L5), parses the `disclose/research-threats` and `disclose/bug-bounty-platforms` READMEs, and emits a single self-contained HTML page (~2.4 MB) that can be hosted anywhere static.

**Live:** **https://state.disclose.io/** (this pyramid) · **https://state.disclose.io/top-100/** (the
[disclosure-audits](https://github.com/disclose/disclosure-audits) safe-harbor scoreboard, featured as a "New"
hero callout on the pyramid). Older unlisted staging: `state-disclosure-20260429-f12de2b9.pages.dev`.

---

## What's on the page

| Section | What it is |
|---|---|
| Pyramid | Every directory org (28,112 as of 2026-11-04) as bubbles, stacked into the 5 maturity levels — click for criteria, contacts, links |
| Demo | A 36-second no-narration walkthrough of `policymaker.disclose.io` with a "build your policy" CTA |
| Three roles | Audience-targeted CTAs for researchers, vendors, and operators |
| Threats | Bubble-vs-timeline visualization of the ~91 confirmed legal threats against researchers, with grey rings for the ~19 pending submissions; the table below expands inline |
| SRLDF | Bridge band pointing affected researchers to the Security Research Legal Defense Fund |
| Platforms | All ~85 bug bounty / VDP platforms as cards, sorted alphabetically |
| Ecosystem | The full disclose.io stack — policymaker, directory, lookup, vault, community, blog |
| Footer | Open-source attribution, source-data links, snapshot timestamp, "About this snapshot" methodology |

---

## Run it

Requires [Bun](https://bun.sh).

```bash
# 1. Sweep the directory listing for all programs (~5 min, resumable within the same UTC day)
#    Source: directory.disclose.io/?page=N, server-rendered HTML, 25 rows per page.
#    Each row carries the /o/{slug} link, an "L{n} ..." maturity badge, and a raw "/ 120" score.
#    (The disclosebot JSON API used through 2026-07 now returns 404.) Any sub-tier L0 is folded
#    into L1 to keep the directory's 5-tier pyramid. A completed sweep deletes data/progress.json,
#    so a later run can never "resume" an old sweep under a new date.
bun run src/scrape.ts

# 2. Fetch detail pages for L5 → L4 → L3 (~30 min, resumable per level)
bun run src/scrape-details.ts

# 3. Parse READMEs + emit aggregate counts JSON
bun run src/aggregate.ts

# 4. Generate the self-contained HTML page
bun run src/build-page.ts
```

The build also reads:
- `~/Projects/disclose-io-hugo/external/research-threats/README.md` — confirmed-threats table
- `~/Projects/disclose-io-hugo/external/bug-bounty-platforms/README.md` — platforms table
- `data/threats-pending.json` — open issues from `disclose/research-threats`, refreshed via:
  ```bash
  gh issue list -R disclose/research-threats --state open \
    --json number,title,labels,createdAt,url,body --limit 100 > data/threats-pending.json
  ```

Output lands at `output/state-of-disclosure.html`. Drop it on any static host.

---

## Deploy

The live custom domain **`state.disclose.io`** is bound to the Cloudflare Pages project
**`state-disclosure`** (production branch `main`) — NOT the older
`state-disclosure-20260429-f12de2b9` staging project.

> ⚠️ **Production hosts TWO things and Pages deploys are FULL-SNAPSHOT.** `state.disclose.io` now serves this
> pyramid at `/` **and** the disclosure-audits scoreboard at **`/top-100/`** (plus a `_redirects` file). A
> root-only deploy from *this* repo would **delete `/top-100/` and the redirects** from the live site.
>
> **The canonical production deploy lives in [`disclose/disclosure-audits`](https://github.com/disclose/disclosure-audits)
> → `bun src/deploy-prod.ts --go`.** It rebuilds the whole tree (this pyramid + assets + `/top-100/` + `_redirects`)
> from source and aborts if anything is missing. After editing this page, regenerate it (`bun run src/build-page.ts`,
> reads cached JSON — no re-scrape) and then run `deploy-prod.ts`, which sources the pyramid from `$SNAPSHOT_OUT`
> (default this repo's `output/`).

<details><summary>Pyramid-only deploy (standalone preview / reference — NOT for <code>state-disclosure</code>)</summary>

The raw deploy below ships ONLY this pyramid. It's fine for a *standalone* preview project, but against the
production `state-disclosure` project it would drop `/top-100/`. Use `deploy-prod.ts` (above) for production.

```bash
mkdir -p /tmp/sod-deploy
cp output/state-of-disclosure.html /tmp/sod-deploy/index.html
cp output/policymaker-demo.mp4    /tmp/sod-deploy/
cp output/policymaker-demo.jpg    /tmp/sod-deploy/
cp output/srldf-logo.svg          /tmp/sod-deploy/

# Pages-scoped token (Pages → Edit) + account id in the environment.
CLOUDFLARE_API_TOKEN="$CF_PAGES_EDIT_TOKEN" CLOUDFLARE_ACCOUNT_ID="$CF_ACCOUNT_ID" \
  bunx wrangler pages deploy /tmp/sod-deploy \
    --project-name=state-disclosure --branch=main --commit-dirty=true
```
</details>

---

## Project layout

```
diostatus-snapshot/
├── README.md
├── PRD.md                      # product requirements + design rationale
├── package.json                # bun workspace
├── tsconfig.json
├── src/
│   ├── scrape.ts               # paginated sweep of directory.disclose.io
│   ├── scrape-details.ts       # per-org detail-page fetcher (L5 → L4 → L3)
│   ├── aggregate.ts            # bucket by level, emit counts JSON
│   ├── render.ts               # legacy bar-chart renderer (early prototype)
│   └── build-page.ts           # the single source of truth for the page
├── data/
│   ├── snapshot-YYYY-MM-DD.json     # full directory snapshot
│   ├── details-l{3,4,5}-YYYY-MM-DD.json  # per-org detail enrichment
│   ├── counts-YYYY-MM-DD.json       # aggregate counts by level
│   └── threats-pending.json         # open GH issues on research-threats
├── output/
│   ├── policymaker-demo.mp4         # 36s walkthrough (committed; re-recorded with src/record-demo.ts if changed)
│   ├── policymaker-demo.jpg         # poster frame
│   ├── srldf-logo.svg               # vendored from srldf.org
│   └── state-of-disclosure.html     # gitignored — regenerated by build-page.ts
└── .gitignore
```

---

## Re-recording the policymaker demo

The demo MP4 is committed because re-recording requires Playwright and the live policymaker site, but it's straightforward:

```bash
bun run src/record-demo.ts
ffmpeg -y -i /tmp/pm-video/*.webm -c:v libx264 -preset slow -crf 26 \
  -movflags +faststart -pix_fmt yuv420p -an output/policymaker-demo.mp4
ffmpeg -y -i output/policymaker-demo.mp4 -ss 12 -frames:v 1 output/policymaker-demo.jpg
```

---

## Analytics

GA4 measurement ID `G-NJQTCTSYCM` (the same property as the rest of disclose.io), with cross-domain linker covering `disclose.io`, `directory.disclose.io`, `policymaker.disclose.io`, `lookup.disclose.io`, `community.disclose.io`, `blog.disclose.io`, and `vault.disclose.io`. Skipped on `file://`, `localhost`, `*.local`, `*.pages.dev` and `*.netlify.app` hosts.

The scoreboard at `/top-100/` carries the same measurement ID and linker list (since 2026-11-27); its tag is built in the scoreboard's own repo and sends page views only, none of the custom events below. In reports, filter `hostName = state.disclose.io` and split by `pagePath`.

Custom events:
- `audience_cta_click`, `ecosystem_card_click`, `contributor_cta_click`, `contrib_strip_click`
- `demo_video_play`, `demo_video_complete`, `demo_cta_click`
- `srldf_cta_click`
- `threat_row_expand`, `pending_threat_click`, `timeline_bubble_click`
- `back_to_top_click`
- `outbound` (with `link_class` taxonomy: `disclose-io | github-framework | github | platform | social | ally | other`)

---

## Contributing

Two upstream datasets feed this page; both are open-source and welcome contributions:

- [`disclose/research-threats`](https://github.com/disclose/research-threats) — submit, research, or correct entries in the threat archive
- [`disclose/bug-bounty-platforms`](https://github.com/disclose/bug-bounty-platforms) — add a platform we missed or fix a broken link

For changes to this page itself (sections, copy, layout), open an issue or PR here. See [`PRD.md`](PRD.md) for design rationale and goals.

---

## License

MIT. The vendored `srldf-logo.svg` is the property of the Security Research Legal Defense Fund and used here for attribution.
