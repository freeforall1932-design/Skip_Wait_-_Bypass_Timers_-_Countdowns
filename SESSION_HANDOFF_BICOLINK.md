# Session Handoff — Bicolink Flow (for a vision-capable model)

> **Purpose:** pick up the bicolink work where the previous session left off.
> The previous session had **no vision/OCR**, so all page-structure assumptions
> were **generic pattern-based** (class/id/text matching), not verified against
> the live page.

- Session date: 2026-11-29
- Branch: `arena/73870f1d-skip-wait-bypass-timers-countd` (prior: `arena/cbf8f94e-…`)
- Extension version: **2.5.0** (manifest bumped)
- Target site: `https://bicolink.com/al/1uHP` (and `bico.link`, `bicolink.xyz`)

---

## 0. Vision pass results (2026-11-29, screenshots of the live journey)

Three live screenshots were reviewed against the engine. Findings and fixes:

| # | Vision finding | Fix applied |
| --- | --- | --- |
| V1 | The real wait page is **`/al/{slug}`** (2 segments: `bicolink.com/al/1uHP`), not only `/{slug}` or `/al/free/{slug}`. The old slug matcher and the flow-activation guard both missed the 2-segment form, so **the flow never started on the live page**. | `swBicolinkSlug()` now accepts `/al/{slug}` (excluding a literal `free` segment); the activation guard now calls `swBicolinkSlug()` directly so the two can't drift again. |
| V2 | Live CTAs are **Indonesian**: `"Lanjut Gratis Klik 2x - Dengan Iklan"` (external ad hop → `honomia.com/4/…`) and `"Klik sekali lagi untuk melanjutkan"` (same-origin → `/al/free/{slug}`). The old English-only click regex matched neither. | Added `swBicolinkCtaRe` with the Indonesian verbs (`lanjut`, `melanjutkan`, `klik sekali`, …) alongside the English set. |
| V3 | Both CTAs can be on the page at once. Clicking the ad hop first wastes a hop and (if not `_blank`) navigates the flow tab away. | `swBicolinkClickThrough` now **prefers the `/al/free/` free path**, then same-origin/no-href targets, and only falls back to the ad hop. Lone external hops: suppress the anchor default, fire the click (site handlers still run), then `window.open(url, "_blank")` **without** noopener — `rel=noreferrer noopener` / implied-noopener severs `openerTabId`, which is exactly what the background tab-closer keys off. Last-click guard is element **+ label/href signature**. Also: interstitial cleanup never strips a wrapper that contains `a[href*="/al/free/"]`. |
| V4 | Destination `mbantul.my.id` shows a **“Satu langkah lagi”** YouTube task wall (`Subscribe channel` / `Tulis komentar`, lock text `Kamu harus menyelesaikan tugas di atas untuk melanjutkan`). That domain is wired to the `wpsafelink-button` engine, which does **not** recognize this modal. | **Not fixed** — needs a dedicated recipe (how the page marks tasks complete is unknown from a screenshot alone). See §3.3. |

Regression coverage added in `tools/smoke-content.mjs` (phases 3b–3d): free-path
preference over the ad hop, lone ad hop forced `_blank`, and `/al/{slug}`
activation + `/al/verify` POST.

---

## 1. What the user asked for (in their words)

1. Support `bicolink.com` (was unsupported).
2. Bicolink forces ads "down the throat": a **subscribe-to-YouTuber interstitial
   that locks scrolling**, then a **30s ad**, then **12s countdowns ×2** (first
   aggressively scroll-locked, second normal) with a **Continue** button that
   needs **1–2 clicks for ads first**, and **new tabs that must be closed**.
3. Before the countdowns there is **always a Cloudflare Turnstile captcha**.
4. After the two stages, the **destination site** has another captcha + click ads,
   then the real URL.
5. Bicolink **rotates domains often** — support must survive that.
6. They want the extension to **open/close tabs itself** and **skip the waits**
   (the project's whole point).

## 2. What was implemented (already merged into the working tree)

### `hosts.json`
New `bicolink` flow: `bicolink.com`, `bico.link`, `bicolink.xyz`.

### `content.js` — bicolink engine (var-prefixed `swBicolink*`, after the droplink block)
Full page-journey automation, re-applied on every flow tick:

| Function | What it does |
| --- | --- |
| `swBicolinkSlug` / `swBicolinkSlugRe` | Matches `/{slug}`, `/al/{slug}` (live form), and `/al/free/{slug}`; slug regex `/^[A-Za-z0-9_-]{3,}$/` |
| `swBicolinkUnlockScroll` | Free-scroll stylesheet (`overflow:auto`, `position:static`, `touch-action:auto` with `!important`) + strips inline `overflow`/`position`/`touch-action`/`height` locks on `<html>`/`<body>`. Neutralizes the anti-adblock scroll lock. |
| `swBicolinkClearInterstitials` | Removes subscribe/ad modal/popup/overlay/advert/sponsor elements + ad iframes (incl. YouTube embeds); clicks Close/Skip/Dismiss buttons. |
| `swBicolinkSkipTimers` | Zeroes `#timer`, `#countdown`, `.timer`, countdown/timer-classed elements → the 12s/30s waits are skipped. |
| `swBicolinkClickThrough` | Finds primary action buttons (English + Indonesian: Continue/Lanjut/Get Link/Klik sekali/…), **prefers the `/al/free/` free path** over external ad hops, force-enables disabled ones, clicks once per label/href signature; lone external hops forced `target=_blank`. |
| `swBicolinkTurnstile*` | Detects the page Turnstile widget (`challenges.cloudflare.com` iframe / `.cf-turnstile` / turnstile classes / `cf-turnstile-response` input); waits for the token; one-time widget click fallback. |
| `swBicolinkNonce*` / `swBicolinkVerify` | Reads `var nonce`, computes the answer, POSTs `nt_fb` + `nt_dari=tantangan` to `/al/verify/{slug}` (recipe from `Faizz772/bypass-url` `umpc` engine). |
| `swBicolinkGoForm` / `swBicolinkPostGo` | POSTs the unlocked `#go-link` form (urlencoded, XHR headers) and opens the `data.url` destination. |
| `swBicolinkRun` | Orchestrates: scroll unlock → interstitial cleanup → timer skip → CF interstitial wait → **Turnstile gate** → nonce verify (session remembered in `sessionStorage`, then reload) → go-link POST → open destination. |
| `swBicolinkNotify` | Tells background the flow is active (`SKIP_WAIT_BICOLINK_FLOW`). |

Flow order in `swBicolinkRun`:
1. `swBicolinkUnlockScroll(), swBicolinkClearInterstitials(), swBicolinkSkipTimers()`
2. CF interstitial ("Just a moment…") → wait
3. **Turnstile gate** → wait for token (click fallback)
4. Nonce present & not verified → verify → `sessionStorage` flag → reload
5. `#go-link` form present → POST → open destination
6. Otherwise → click-through + schedule retry (≤40 retries, 1.5s)

### `background.js` — tab auto-close
`SKIP_WAIT_BICOLINK_FLOW` message listener tracks active flow tabs;
`webNavigation.onCreated` / `onCommitted` close any tab whose opener is an
active flow tab (the destination opens in the same tab, so new tabs are ads).

### `popup.html` — domain-rotation self-service
The "Site not covered? Add it here" engine list now includes **Bicolink** —
a rotated domain can be bound to the full bicolink flow from the popup, no update.

### Bug fix
`swDelay` was a self-referential `var swDelay = swDelay` → `undefined`; any flow
hitting its retry/schedule path threw. Now `t => new Promise(e => setTimeout(e, t))`.

### Tests
- `tools/smoke-content.mjs`: bicolink phases 1–5 plus vision-pass phases 3b–3d
  (nonce verify, go-link unlock, scroll unlock, interstitial removal, timer skip,
  click-through, Turnstile token-present + widget-click-fallback, free-path
  preference, ad-hop `_blank`, `/al/{slug}` activation).
- `tools/smoke-background.mjs`: bicolink flow-tracking message check.
- `node tools/verify-release.mjs` → **30/30**.

## 3. What is still NOT verified

Vision pass (§0) confirmed the wait-page URL shape, CTA texts, and free-vs-ad
link preference. Everything below still needs a **real Chrome run**:

1. **Remaining selectors** (still pattern-based):
   - the subscribe-to-YouTuber interstitial class/id on the bicolink page itself,
   - the 12s/30s countdown element ids (`#timer`? `.countdown`?),
   - the Turnstile widget mount (`.cf-turnstile`? iframe src?),
   - the `#go-link` form fields (`ad_form_data`? `_Token`? `cf-turnstile-response`?).
2. **Live test in Chrome** (load unpacked → `chrome://extensions` → Developer
   mode → Load unpacked → `Skip_Wait_-_Bypass_Timers_&_Countdowns`):
   - Open `https://bicolink.com/al/1uHP`.
   - Expected: overlay shows progress; Turnstile auto-solves (or one manual
     click if the widget is interactive — synthetic clicks cannot always toggle
     a cross-origin checkbox; if so, document it); countdowns skipped; ad
     interstitials removed; tabs auto-closed; destination opened.
   - If any step needs a manual action, note exactly what and where.
3. **Destination-site task wall (`mbantul.my.id`, vision finding V4).** The
   “Satu langkah lagi” YouTube gate (`Subscribe channel` / `Tulis komentar`)
   is not handled by any current engine. To build a flow: inspect in DevTools
   how completion is recorded (cookie? `localStorage` flag? XHR to which
   endpoint?), then either extend `wpsafelink-button` for this skin or add a
   small dedicated engine. Do **not** guess the completion signal.
4. **Verify the `/al/verify` + `#go-link` recipe still matches the live site**
   (the `umpc` recipe is from `Faizz772/bypass-url`, 2026-11; bicolink may have
   changed). If the nonce/verify step fails live, re-derive the flow from the
   live page (network tab) and update `swBicolinkVerify` / `swBicolinkPostGo`.
5. **Domain rotation:** if bicolink has already rotated, add the new domain via
   the popup (Bicolink engine) and confirm the flow works on it.
6. **Remote hosts sync is dead (upstream check 2026-11-29).** `background.js`
   still fetches `https://raw.githubusercontent.com/sharoon7171/skip-wait-bypass-timers-countdowns/main/extension/public/hosts.json`,
   but that repo returns **404** (deleted, private, or renamed). The extension
   falls back to the bundled `hosts.json`, so bypassing keeps working — but
   **no remote host updates will ever arrive**. Repoint only if the developer
   decides this repo should be self-contained (HANDOFF §3.2/A1).

## 4. How to work here

- **Always run** `node tools/verify-release.mjs` after any edit to
  `background.js` / `content.js` / `popup.js` / `hosts.json` / `popup.html`.
- `node --check` on any edited JS; `tools/smoke-content.mjs` and
  `tools/smoke-background.mjs` for the harnesses.
- Keep the freeware gate intact (`de = async () => !0`, `et = async () => !0`)
  — no licensing/paywall code.
- This repo is the developer's **freeware edition** (Apache-2.0); it syncs host
  data from the paid edition's remote `hosts.json` automatically.

## 5. Known pre-existing issues (do not fix casually)

- `swTnFrames` / `swTnToken` are self-referential (`var x = x` → undefined) and
  consumed by Turnstile flows (jobsheel, exeio, dlsurf…). Reconstruct their
  selector arrays from the developer's active source before touching those
  flows — **do not guess**.
- `bicolink.xyz` is included from the inspector userscript; remove from
  `hosts.json` if it diverges.

## 6. Done checklist for this handoff

- [x] Vision pass on live screenshots — `/al/{slug}` path, Indonesian CTA texts,
      free-path preference, ad-hop `target=_blank` (§0, V1–V3)
- [ ] Live-verified bicolink journey end-to-end in Chrome (still needs a browser)
- [x] Selectors tightened to the real page markup (CTA/slug; countdown/turnstle
      markup still pattern-based — §3.1)
- [ ] Destination-site flow for `mbantul.my.id` “Satu langkah lagi” task wall (§3.3)
- [x] `node tools/verify-release.mjs` green after any changes
- [x] HANDOFF.md / CHANGELOG updated with the vision-pass results
- [x] Upstream sync checked — branch in sync with `origin/main`; remote hosts
      URL 404 (§3.6)
