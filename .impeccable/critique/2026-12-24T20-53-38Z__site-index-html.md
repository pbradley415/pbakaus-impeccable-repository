---
target: the homepage
p3_count: 5
url: "https://bradley-code.netlify.app/"
pr: 
title: "One-page websites for small businesses, $150 flat | Bradley Code"
total_score: 28
max_score: 36
na_heuristics: 7
p0_count: 0
p1_count: 1
p2_count: 6
heuristics: [{"n":1,"score":3},{"n":2,"score":4},{"n":3,"score":3},{"n":4,"score":4},{"n":5,"score":2},{"n":6,"score":3},{"n":8,"score":3},{"n":9,"score":3},{"n":10,"score":3}]
target_identity: "file:/home/user/pbakaus-impeccable-repository/site/index.html"
target_fingerprint: "sha256:b03d9907d462b62a925073b05dd6f3c87dc7950eb9cf188733ed9520dce27deb"
target_path: /home/user/pbakaus-impeccable-repository/site/index.html
timestamp: 2026-12-24T20-53-38Z
slug: site-index-html
---
⚠️ DEGRADED: single-context (both assessments run inline, by the same agent that built the previous fixes)

# Homepage critique: 28/36 (Good)

Scores: H1 3, H2 4, H3 3, H4 4, H5 2, H6 3, H7 n/a (one-visit sales page), H8 3, H9 3, H10 3.

## Design Specificity Verdict
Mostly specific: photo, first-person copy and mock-up tool are authored; the navy-and-white shell remains generic. Detector: live page clean at 1440x900, one straggler advisory at 390x844; two source false positives (hidden photo slot, soft shadow). No overlay was run.

## Priority Issues
- [F1 · P1] Pinned mock-up can cover the focused field on phones. /impeccable adapt
- [F2 · P2] No real customer work. /impeccable clarify
- [F3 · P2] Photo is dark and serious beside polished samples. /impeccable polish
- [F4 · P2] "I'm a barber" / "We are a..." read wrong. /impeccable harden
- [F5 · P2] Business names cut at 40 characters. /impeccable harden

## Since Last Run (26/36)
Fixed: F1, F3, F4, F6, F8, F9, F10, F11, F12, F16. Partly fixed: F2 (photo and bio added, no client), F5 (pinned mock-up covers fields with long text), F7 ("we do" only), F13 (phone link only), F14 (description only). Still open: F15.

## All Findings
| ID | P | H | Where | What | Fix |
|---|---|---|---|---|---|
| F1 | P1 | 5 | #try, phone | Pinned mock-up grows to 393px with long text and hides the focused field above a keyboard | Pin a slim version, or unpin when tall |
| F2 | P2 | 10 | #examples | No real customer site or quote | Add first finished site |
| F3 | P2 | 8 | #about | Dark flash photo weakens trust | Daylight photo |
| F4 | P2 | 5 | #what | "I'm a" and "We are a" produce broken headline and message | Strip those openings |
| F5 | P2 | 5 | #biz | 40-character limit cuts long names | Raise to 60 |
| F6 | P3 | 8 | dialog, 320px | "Get one like this" label clipped on very small phones | Shorter label or stacked bar |
| F7 | P2 | 1 | dialog | "Get one like this" returns keyboard focus to the sample card | Focus the message box |
| F8 | P3 | 3 | #msg | Liked sample can only be removed by hand | Add a way to clear it |
| F9 | P2 | 9 | #pic | Photo the browser cannot read disappears silently | Say it did not work and suggest JPG or PNG |
| F10 | P3 | 6 | #msg | Longer messages hide their last line | Grow the box to fit |
| F11 | P3 | 8 | all | Netlify badge overlaps content | Paid plan only |
| F12 | P3 | 8 | footer | Photo credit links are 20px tall | Leave, or add spacing |
