# Session Handoff — Bicolink Flow (for a vision-capable model)

> **Purpose:** pick up the bicolink work where the previous session left off.
> The previous session had **no vision/OCR**, so all page-structure assumptions
> are **generic pattern-based** (class/id/text matching), not verified against
> the live page. **Your job is to verify the live page and tighten the selectors.**

- Session date: 2026-11-29
- Branch: `arena/cbf8f94e-skip-wait-bypass-timers-countd`
- Extension version: **2.5.0** (manifest bumped)
- Target site: `https://bicolink.com/1uHP` (and `bico.link`, `bicolink.xyz`)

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
| `swBicolinkSlug` / `swBicolinkSlugRe` | Matches `/{slug}` and `/al/free/{slug}`; slug regex `/^[A-Za-z0-9_-]{3,}$/` |
| `swBicolinkUnlockScroll` | Free-scroll stylesheet (`overflow:auto`, `position:static`, `touch-action:auto` with `!important`) + strips inline `overflow`/`position`/`touch-action`/`height` locks on `<html>`/`<body>`. Neutralizes the anti-adblock scroll lock. |
| `swBicolinkClearInterstitials` | Removes subscribe/ad modal/popup/overlay/advert/sponsor elements + ad iframes (incl. YouTube embeds); clicks Close/Skip/Dismiss buttons. |
| `swBicolinkSkipTimers` | Zeroes `#timer`, `#countdown`, `.timer`, countdown/timer-classed elements → the 12s/30s waits are skipped. |
| `swBicolinkClickThrough` | Finds primary action buttons (Continue/Get Link/Proceed/Download/Next/Skip/Start/Open/Claim/Verify/Submit), force-enables disabled ones, clicks once per new button (last-clicked guard). |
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
- `tools/smoke-content.mjs`: bicolink phases 1–5 (nonce verify, go-link unlock,
  scroll unlock, interstitial removal, timer skip, click-through, Turnstile
  token-present + widget-click-fallback).
- `tools/smoke-background.mjs`: bicolink flow-tracking message check.
- `node tools/verify-release.mjs` → **30/30**.

## 3. What is NOT verified (your job)

The previous session had **no vision**, so everything below is pattern-based and
**must be confirmed against the live page**:

1. **Exact selectors.** Confirm the real class/id/text of:
   - the subscribe-to-YouTuber interstitial (is it a modal/overlay? what class?),
   - the Continue / Get Link buttons (exact text),
   - the 12s/30s countdown elements (`#timer`? `.countdown`? text format?),
   - the Turnstile widget mount (`.cf-turnstile`? iframe src?),
   - the `#go-link` form and its fields (`ad_form_data`? `_Token`? `cf-turnstile-response`?).
   If the patterns miss, **tighten the selectors** in `swBicolink*` functions.
2. **Live test in Chrome** (load unpacked → `chrome://extensions` → Developer
   mode → Load unpacked → `Skip_Wait_-_Bypass_Timers_&_Countdowns`):
   - Open `https://bicolink.com/1uHP`.
   - Expected: overlay shows progress; Turnstile auto-solves (or one manual
     click if the widget is interactive — synthetic clicks cannot always toggle
     a cross-origin checkbox; if so, document it); countdowns skipped; ad
     interstitials removed; tabs auto-closed; destination opened.
   - If any step needs a manual action, note exactly what and where.
3. **Destination-site captcha.** The final site's own captcha + click ads is a
   *different site's* flow. If the destination domain is in `hosts.json`, its
   flow should handle it; if not, note the domain — a new flow may be needed.
4. **Verify the `/al/verify` + `#go-link` recipe still matches the live site**
   (the `umpc` recipe is from `Faizz772/bypass-url`, 2026-11; bicolink may have
   changed). If the nonce/verify step fails live, re-derive the flow from the
   live page (network tab) and update `swBicolinkVerify` / `swBicolinkPostGo`.
5. **Domain rotation:** if bicolink has already rotated, add the new domain via
   the popup (Bicolink engine) and confirm the flow works on it.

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

- [ ] Live-verified bicolink journey end-to-end in Chrome
- [ ] Selectors tightened to the real page markup
- [ ] Destination-site flow identified/added if needed
- [ ] `node tools/verify-release.mjs` green after any changes
- [ ] HANDOFF.md / CHANGELOG updated with the live-test results
