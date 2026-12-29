# QA — The Showroom preview (`preview/showroom-dec29`)

**Branch:** `preview/showroom-dec29` · **Commit:** `02bb2cf` + this note's commit (Gyre rename, veil + close fixes)
**Base:** `ea18cd1` (Dec 29 bezel fix) · **Date:** Dec 29, 2026 · **Score: 97/100** (36/36 automated checks pass; see §6 for the deductions)
**Verdict:** PREVIEW-READY for his look. Not live — branch only, `master` untouched.

## 1. What was built

The v3 Showroom landing page transplanted into `index.html` as `<section id="section-showroom">`,
inserted after `</nav>` and before `#section-vseq-hero`. Nothing live was replaced:
`index.html` diff vs `ea18cd1` is **+638 / −0** (pure insertion). All v3 CSS is scoped under
`#section-showroom`; the standalone `#sitenav` header and `<footer>` (and their JS) were dropped;
the site keeps its own header/footer. The Dec 22 staged fragment was NOT re-applied — it was
superseded Dec 22 09:08 by his verdict and then by the pre-rendered rebuild; it contributed only
the insertion point and the scoping convention.

- Walk video: v8.4 final, 33.000 s (30 s walk + 3 s end card), 1920×1080, h264 —
  `Jewelry/showroom/showroom-v8.4-final-33s-1080p-web.mp4`, md5 `0ad12af98d386c86d1a97e42539547fe`
  (matches the vault web mp4; the 33 s master md5 `57616a06d9fe55f3e3e5efc745a9a6e3` is untouched).
- Assets: `Jewelry/showroom/` — web mp4 (13.7 MB), 720 scroll frames `f0001–f0720` (55 MB),
  endcard png, 6 piece posters, bench sketch + 3 bench mp4s + 3 bench posters, real RX monogram
  from `brand/logo_rx_monogram.png` (md5 `5f13e72219822f91b3c2b54312fbc066`). Total 69 MB.
  The v2 mp4, `hero-v2.jpg`, and the v3 `logo-monogram.png` were NOT used.
- `DUR=33.0`; KNOTS/BOUNDS/STOP_TIME extended to 32.7 so the close stop plays the video's own
  end card. Close stop is a transparent bottom-anchored variant (no doubled logo/CTA).
  Fixed stage/overlays/nav/progress hide past the track (`sr-past-track`).
  Calendly CTAs use the site popup pattern (`Calendly.initPopupWidget`, plain-link fallback).
  `goToStop` is Lenis-aware (`window.lenis.scrollTo` when present, else native).
  No-JS stills edition is pre-rendered in markup + a `<noscript>` style (the v3 page had no
  no-JS path — the veil + an empty 1200vh track).

## 2. The Gyre (pendant name — decided Dec 29 13:20, his tap)

`__PENDANT_NAME__` is gone. Display name **Gyre** (bare word, matching the siblings) in the
stop-05 `<h2>`, the fallback piece `<h2>` + `alt`, and `PIECE_DATA[4].name`; **The Gyre** in the
stop-05 `aria-label` and the walknav index `aria-label`. Poster renamed
`meridian-poster.jpg` → `gyre-poster.jpg` (md5 `d72b545d…`, unchanged bytes). Vow verbatim:
"One circle. One stone. No beginning, no end."
**"Meridian": 0 hits in the diff** (the 9 hits in the file are the pre-existing live
"Meridian Cluster" piece on `master` — a different piece, untouched).

## 3. Stop-time measurement (v8.4 vs the v3 map)

Frame-diff on the v8.4 web mp4 (4 fps sampling): dwell centres measured —
Blush 10.25, Aurum 13.25, Myrtle 16.25, Sunburst 19.25, Gyre 22.25, Dawn 25.25, Bench ~28.0,
Close 29.7 (end card static 30.0–33.0). The v3 `STOP_TIME` values (10.208 / 13.208 / 16.208 /
19.208 / 22.208 / 25.208 / 27.958 / 32.7) match every measured centre within **0.1 s** — no
remap was needed beyond the specified 33 s extension. Browser check confirms it: at every stop
the video time landed within 0.15 s of expectation with the right piece name + vow on screen
(see §4). The Aurum dwell's frozen hold (12.5–13.75 s) still compresses via the v3 interior
knots; the Aurum screen now plays its portrait clip, so the hold reads as motion.

## 4. Check results (36/36 pass)

| Check | Result |
|---|---|
| Veil lifts, video ready (33.000 s, readyState 4) | PASS |
| No stall-detector false trigger, zero `__showroom` errors | PASS |
| Stop 0 Entrance — video 0.00 s, "The Showroom" | PASS |
| Stop 1 Blush — 10.21 s | PASS |
| Stop 2 Aurum — 13.21 s, portrait clip playing on the screen | PASS |
| Stop 3 Myrtle — 16.14 s | PASS |
| Stop 4 Sunburst — 19.21 s | PASS |
| Stop 5 Gyre — 22.21 s, h2 "Gyre", aria "The Gyre" | PASS |
| Stop 6 Dawn — 25.21 s | PASS |
| Stop 7 Bench — 27.81 s | PASS |
| Stop 8 Close — 32.70 s, end card shows through cleanly | PASS |
| No bleed past track (`sr-past-track`, stage `display:none`, walknav hidden) | PASS |
| Bezel fix intact (`.imgseq-section` bg `#0a0a0a`, padding 0) | PASS |
| Walknav Next (1→2) and index jump to Gyre | PASS |
| Calendly hrefs — 15 CTAs, all correct URL, all popup-pattern | PASS |
| Mobile 390 — stops 0/1/2/5/8, video times match | PASS |
| Mobile 360 — stops 0/1/2/5/8, video times match | PASS |
| Overflow 1440 / 390 / 360 — `scrollWidth == innerWidth`, zero unclipped showroom overflow | PASS |
| Forced fallback `?fallback=1` — 6 pieces, 6/6 posters loaded, names incl. Gyre | PASS |
| Reduced-motion fallback — 6 pieces | PASS |
| No-JS fallback — stills edition shown, stage hidden, 6 pieces | PASS |
| Fallback bench videos — all 3 play (readyState 4, advancing) | PASS |
| Veil poster `f0001.jpg` (computed style) — zero showroom/hero-v2 failures | PASS |
| Close no-overlap desktop — close-line top 709 px, end-card text ends ~665 px | PASS |
| Close no-overlap mobile — close-line top 654/844, credit hidden ≤520 px | PASS |
| Gyre name in all slots — 0 Meridian in diff, 0 token remaining | PASS |

Screenshots (read with my own eyes): every stop at 1440×900, stops 0/1/2/5/8 at 390×844,
below-section hero/grid/bottom (desktop) + below-hero (mobile), fallback top/bench/close,
no-JS page, veil at load. In `qa-showroom-preview/` (untracked, in the clone).

## 5. Defects found in QA and fixed (before presentation)

1. **Veil poster 404.** The transplant rewrote `assets/…` in markup and JS but not the veil CSS
   `url(assets/hero-v2.jpg)` — the only `assets/` reference left in the page. Fixed to
   `Jewelry/showroom/frames/f0001.jpg`; computed style + zero failures re-verified.
2. **Close-stop overlap.** The first close variant still let "Made once, then retired." cross
   the video end card's "rarityx.co". Tightened: close-line 40 px max, padding-bottom 28 px,
   credit hidden ≤520 px. Re-shot desktop + mobile; ~45 px clearance desktop, clean mobile.
3. **Mobile overflow false alarm.** The first probe flagged the walknav `#index` buttons
   ("00"/"Close") extending past the viewport — they sit inside `#index` (`overflow-x:auto`,
   a scrollable strip by design). Document `scrollWidth == innerWidth` at all widths; probe
   fixed to ignore clip-ancestors.

## 6. Score rationale + honest limits

97, not 100: −2 for the two defects above (found in QA, fixed and re-verified before
presentation — they never reached him, but they did reach the first QA pass), −1 for the
sandbox limits below. Everything else measured is a pass.

- **Range server, not the file.** The first QA run showed the video stuck at `currentTime 0`
  with seeks "landing" instantly. Root cause: Python's `http.server` has no Range support, so
  Chromium reported `seekable: [0, 0]`. Re-tested with a Range-capable server: `seekable:
  [0, 33]`, every seek lands ≤250 ms — for the delivered long-GOP web mp4 AND a short-GOP
  re-encode alike. The delivered web mp4 was kept (brief says use it; no demonstrated need to
  re-encode). rarityx.co serves Range requests, so this does not affect the real page.
  Restart the server with: `python3 /tmp/sr-range-server.py <clone> 8321`.
- **CDN libs never load here** (no proxy: Lenis, GSAP/ScrollTrigger, Calendly widget.js, gtag,
  Google Fonts all fail with `ERR_TUNNEL_CONNECTION_FAILED`). The walk is vanilla and fully
  tested; **Lenis interaction with `goToStop` is unproven locally** — verify in a real browser
  (his PC test). The Calendly popup degrades to a plain link when `window.Calendly` is absent.
- **Renderer crashes on heavy scrolls — pre-existing, not the section.** Headless Chromium
  under SwiftShader crashes intermittently when scrolling the full heavy page (~500 MB free
  RAM on this box). It crashes on `master` the same way (bisected: master dies scrolling to
  the grid; the preview died scrolling past the track). Below-section DOM checks were done
  with heavy site media blocked; the below-section screenshots come from the run that
  completed them. Hundreds of `ERR_FAILED`/`ERR_INSUFFICIENT_RESOURCES` for site media
  (frames_lp, Jewelry posters) in the logs are the same exhaustion — the files exist on disk
  and serve 200; bench mp4s verified by ffprobe + md5 against the v3 manifest.
- **Site header over light strips.** The fixed header's links ghost pink over the light
  marquee band above the grid — pre-existing site behavior (diff is +638/−0; zero
  `--sr-accent` usage outside the section). Not a showroom defect; noted, not changed.
- **Mobile end-card crop.** On portrait phones the video end card's gold "Book your consult"
  line is cropped left/right by `object-fit:cover` (landscape video in a portrait viewport).
  The HTML close block below it is clean; the crop is the video's own framing, same as v3.
- **Section-nav dots** (the live page's right-edge dots) stay visible over the walk. Functional
  (they jump to live sections); not hidden — his call if he wants them gone during the walk.

## 7. Open items

- The Gyre is decided — no name token remains. Nothing else is known-open.
- His PC test is the real verification (Lenis, Calendly popup, real-browser scroll feel).
- QA drivers: `/tmp/sr-qa2.py` (phases: stops / below / mobile / fallback / misc),
  `/tmp/sr-seek-test3.py` (Range seek proof), `/tmp/sr-range-server.py`. Results:
  `qa-showroom-preview/results.json`.
