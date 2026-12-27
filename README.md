# BonsaiKit — Small Tree, Patient Hands

A calm, single-file bonsai companion for Indian balconies and windowsills.
**Live:** https://abhiramunni.github.io/bonsaikit/

No signup, no backend, no tracking. Everything you enter stays in your browser (localStorage).

## What it does
- **My bench** — add your trees; each gets a watering rhythm from species × pot size × season, a thirst ring, repot due date, and one-tap "Watered today".
- **Watering calculator** — pot diameter/depth → soil litres, millilitres per deep drink, rhythm, weekly/monthly water.
- **Soil mix lab** — four recipes (classic, thirsty tropical, dry & gritty, balcony budget) weighed out in litres, kilos and rupees, with a copyable shopping list.
- **Season wheel** — tap any month for pruning, repotting, wiring and feeding guidance per species.
- **Species library** — eight forgiving favourites (ficus, juniper, dwarf jade, bougainvillea, tamarind, Chinese elm, adenium, serissa), filterable by beginner-kind / indoor-tolerant / flowering.
- **Wire sizer** — branch thickness + bend → wire gauge, cut length, bite-in check schedule.
- **Bench journal + weekly round** — dated notes per tree and a six-item Monday-reset checklist.
- **Quiz + plain-words guides** — six questions, six short guides.

## Worked example (hand-checked)
A 20 cm × 7 cm pot: soil = π × 10² × 7 ÷ 1000 × 0.85 ≈ **1.9 litres**; one deep drink ≈ 25% of that ≈ **470 ml**.
A ficus (base rhythm 2 days) in that pot in winter: 2 × √(20/20) × 1.5 = **every 3 days**, ≈ 1.1 L/week.
Classic mix, 5 litres: akadama 2.5 L (₹450) + pumice 1.25 L (₹75) + lava 1.25 L (₹56) = **₹581**.
A 9 mm branch bent to a new direction: 9 ÷ 3 × 1.25 = 3.75 mm → use **4 mm wire**, cut ≈ 48 cm for a 25 cm branch.

## Design
Warm editorial palette (ivory paper, espresso ink, bronze/amber/terracotta), Fraunces + Inter,
cinematic intro with tap-to-skip (quick on return), Ken Burns photography, left bench-rail layout
with a season-wheel signature interaction. Fully responsive, keyboard accessible, reduced-motion aware.

## Tech
One `index.html` (no build step) + two WebP photos. QA: 54/54 headless jsdom assertions,
`node --check` clean, zero uncaught errors, zero emoji. Run it with `node qa-test.js`
(jsdom is resolved from a sibling project in the author's workspace).

## Honest limits
Rhythms and recipes are starting points for Indian conditions, not laws. The fingertip test
in the soil always outranks any app. Prices are editable defaults, not live market rates.

MIT licensed. Built 27 Dec 2026 as part of a daily helpful-app series.
