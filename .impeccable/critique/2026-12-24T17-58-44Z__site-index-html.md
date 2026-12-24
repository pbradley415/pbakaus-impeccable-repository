---
target: the homepage
p3_count: 8
url: "https://bradley-code.netlify.app/"
pr: 
title: "Bradley Code websites"
total_score: 26
max_score: 36
na_heuristics: 7
p0_count: 0
p1_count: 2
p2_count: 6
heuristics: [{"n":1,"score":3},{"n":2,"score":4},{"n":3,"score":3},{"n":4,"score":3},{"n":5,"score":2},{"n":6,"score":3},{"n":8,"score":3},{"n":9,"score":3},{"n":10,"score":2}]
target_identity: "file:/home/user/pbakaus-impeccable-repository/site/index.html"
target_fingerprint: "sha256:9088e85d3d55b5fb1cb6eab2472db6cb816e3d8ac1c81ee0630b4f7f1606b8e1"
target_path: /home/user/pbakaus-impeccable-repository/site/index.html
timestamp: 2026-12-24T17-58-44Z
slug: site-index-html
---
⚠️ DEGRADED: single-context (both assessments run inline; no sub-agents requested)

# Homepage critique: 26/36 (Good)

Scores: H1 3, H2 4, H3 3, H4 3, H5 2, H6 3, H7 n/a (one-visit sales page), H8 3, H9 3, H10 2.

## Design Specificity Verdict
Partly specific. The mock-up tool, plain copy and four varied samples are authored for this business; the navy-and-white shell is interchangeable and Preston is present only as a name. Detector: live page clean at 1440x900; one straggler advisory at 390x844. Two source findings are false positives (hidden photo slot, soft elevation shadow). No overlay was run.

## Priority Issues
- [F1 · P1] No call to action after the mock-up; about 3,600px of phone scrolling to "Text it". /impeccable layout
- [F2 · P1] No evidence of a real person or customer. /impeccable clarify
- [F3 · P2] Chosen color and photo are not carried into the message. /impeccable harden
- [F4 · P2] Turnaround, hosting cost and later changes unanswered. /impeccable clarify
- [F5 · P2] Phone mock-up sits below the form while typing. /impeccable adapt

## All Findings
| ID | P | H | Where | What | Fix |
|---|---|---|---|---|---|
| F1 | P1 | 6 | #try | No contact action after mock-up | Add "Get my free sample" under it |
| F2 | P1 | 10 | #contact | No photo, bio or real client | Add photo and short bio; real work later |
| F3 | P2 | 5 | #try, #msg | Color and photo dropped from message | Add color; remind to attach photo |
| F4 | P2 | 10 | #price | Turnaround, hosting cost, changes unanswered | Answer near price |
| F5 | P2 | 6 | #try, phone | Mock-up below fields | Put mock-up first on phones |
| F6 | P2 | 1 | #msg | Message silently stops syncing after an edit | Offer to refresh it from the form |
| F7 | P3 | 5 | #what | "We do X" reads badly in headline and message | Strip leading "we do" / "I do" |
| F8 | P2 | 3 | #try | Refresh loses typed details | Keep in sessionStorage |
| F9 | P2 | 6 | dialog | Sample viewer has no next step | Add "I want one like this" |
| F10 | P3 | 4 | mock-up | "Call us" and "Get in touch" look tappable | Make them lead to contact |
| F11 | P3 | 8 | page order | Price precedes How it works | Swap the sections |
| F12 | P3 | 4 | title | "Bradley Code websites" says little in a tab or search | Name the offer and town |
| F13 | P3 | 4 | #contact, footer | Phone link 41px tall on phones; credit links 20px | Raise to 44px |
| F14 | P3 | 5 | #what | 44-character limit cuts mid-word silently | Raise limit |
| F15 | P3 | 8 | all | Netlify badge overlaps content while scrolling | Paid plan only |
| F16 | P3 | 9 | #copy | Copy fallback says "press and hold" on computers | Device-neutral wording |
