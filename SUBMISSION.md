# Devpost Submission Pack — Bounty Scout Agent Network

Challenge: Open Agentic Web Challenge (Devpost) —
https://cognizant-agenticweb.devpost.com/
Deadline: Jan 11, 2027, 16:00 UTC (Jan 12, 2027, 00:00 Beijing time).
Prizes: $10,000+ total, 1st prize $5,000 cash (as recorded 2026-12-31).

> **Status: NOT submitted. NOT hosted.** This file is ready-to-paste copy.
> Still needed: public hosting URL, GitHub repository, demo video recording +
> upload, Devpost account registration and final submission (human steps).

---

## Project name

Bounty Scout Agent Network

## Tagline (elevator pitch)

Three browser agents that hunt free bounty tasks — and refuse, in code, every
task that charges an entry fee, demands a deposit, or is really a bet.

## Built with (tags)

`javascript` · `html5` · `css3` · `json` · `agents` · `multi-agent-systems` ·
`browser-native` · `zero-dependency` · `node.js` (verification only)

---

## Inspiration

Bounty boards are full of traps dressed as opportunities: "blitzes" that charge
$1.75 just to enter, bonuses that unlock only after a $50 deposit, prediction
markets relabelled as "tasks". A human scanning these boards has to re-apply the
same scepticism to every listing, every day. We asked: what if a small network of
agents did the scanning, and the rule *"never pay to work"* was enforced by code
instead of by willpower or by a prompt an LLM might talk itself out of?

## What it does

Bounty Scout Agent Network is three cooperating agents that run entirely in the
browser, on one self-contained page with zero dependencies:

1. **Scout** discovers open tasks and lists them unfiltered — traps included.
2. **Verifier** applies a hard policy to every task. Anything with an entry fee,
   a deposit-to-unlock requirement, wagering/staking mechanics, or a passed
   deadline is rejected, each with a human-readable reason.
3. **Planner** ranks the surviving tasks by reward per hour and drafts a
   submission checklist — then stops. A human approves before anything is
   submitted.

The network also publishes a machine-readable `agent-network.json` manifest —
roster, capabilities and policy — so other agents can discover what this network
does and what it will refuse, without executing any JavaScript. Every policy rule
is a live toggle in the UI, so reviewers can watch verdicts change as policy
changes. In the bundled demo, 8 sample tasks go in, 4 traps are rejected with
reasons, and 4 free bounties come out ranked $60/h → $25/h at $0 total entry cost.

## How we built it

- A single `index.html` (HTML/CSS/vanilla JS, no CDN, no fonts, no fetch, no API
  key) containing the three-column pipeline visualisation and the agents' logic.
- The agent logic is pure, DOM-free JavaScript (`scout`, `verifier`, `planner`,
  `runPipeline`) delimited by markers inside the page, so the exact code the
  browser runs can be extracted and unit-tested headlessly.
- `agent-network.json` as the discovery manifest, mirrored inside the page so the
  file also works standalone from disk.
- `verify.mjs` (Node) extracts the core logic from `index.html` and runs 11
  assertions: each trap category rejected with the right reason, exactly the free
  tasks accepted, correct reward-per-hour ordering, $0 entry cost, human-approval
  gate present, policy toggles effective, and no external dependencies.

## Challenges we ran into

- **Defining "paid" broadly enough.** Entry fees are obvious; deposit-to-unlock
  and staking are the same trap in different clothes. The verifier treats all
  three as paid entry, and expired-but-free tasks as their own rejection class.
- **Keeping it honest.** It would have been easy to fake a live feed. Instead the
  demo uses a clearly-labelled fixed sample set modelled on real board patterns,
  and the page states plainly that nothing is fetched, entered or submitted.
- **Testing browser code without a browser.** Solved by keeping the agent logic
  pure and marker-delimited, so Node tests exercise the identical functions.

## Accomplishments that we're proud of

- A policy that is enforced in deterministic code and explained per rejection —
  no LLM judgement call between a user and a paid-entry trap.
- A genuinely zero-dependency, single-file agent network that runs from disk,
  offline, with no account and no key.
- A discovery manifest (`agent-network.json`) that makes the network legible to
  other agents, including what it refuses to do.
- 11/11 automated assertions passing against the shipped page logic.

## What we learned

- The most valuable agent in a money-adjacent workflow is the one whose job is to
  say no — and to say why, in writing.
- Reward-per-hour, not headline reward, is the ranking that changes decisions:
  the $500 bounty was not the best task in our own demo.
- Constraints ("free only, no wagering, human approves") are a feature you can
  demo, not a limitation you apologise for.

## What's next

- Host the page and manifest publicly and publish the repository (in progress).
- Live scout adapters for real bounty boards, keeping the verifier unchanged.
- A signed policy file so other agents can verify the network's rules before
  delegating to it.
- Planner checklists that export to the human's task manager of choice.

---

## 2-minute demo video script

Format: screen recording of `index.html` in a browser, English voiceover.
Total ≈ 2:00. Record at 1080p, browser zoom ~110%, dark page fills the frame.

| Time | Shot (what's on screen) | Voiceover (English) |
|---|---|---|
| 0:00–0:15 | Title header; cursor sweeps the badges: No API key / No payment / No wagering. | "Bounty boards are full of traps: paid-entry blitzes, deposit-to-unlock bonuses, bets dressed up as tasks. This is Bounty Scout — three browser agents that hunt free bounties and refuse everything that costs money to enter." |
| 0:15–0:35 | Click **▶ Run pipeline**. Scout column fills with 8 task cards; highlight the $1.75 blitz and the staking task. | "Agent one, the Scout, lists everything it finds — unfiltered, traps included. Eight tasks: four real free bounties, and four that want your money first." |
| 0:35–1:00 | Verifier column lights up. Zoom/pan across the four red rejection cards and their reasons. | "Agent two, the Verifier, enforces policy in code. Entry fee? Rejected. Fifty-dollar deposit to unlock? That's paid entry — rejected. Staking to win? Wagering — rejected. Already expired? Rejected. Every no comes with a reason." |
| 1:00–1:20 | Planner column: ranked cards #1–#4 with $/hour; stats bar shows 8 scouted / 4 rejected / $0 entry cost. | "Agent three, the Planner, ranks what survived by reward per hour — sixty, fifty, forty, twenty-five dollars an hour — at a total entry cost of zero. And it stops there: a human approves before anything is submitted." |
| 1:20–1:40 | Toggle **Entry fee must be $0** off → the blitz flips to accepted; toggle it back on → rejected again. | "The policy isn't a prompt an AI can argue with. It's code — and it's yours to change. Turn the zero-fee rule off, and the paid blitz walks in. Turn it back on, and it's refused again." |
| 1:40–2:00 | Scroll to the `agent-network.json` panel; end on the manifest, then back to the full pipeline. | "Finally, the network publishes agent-network.json — its roster, capabilities and policy — so other agents can discover not just what it does, but what it will refuse. Bounty Scout: never pay to work. Thank you." |

Recording checklist: fresh browser window, no personal tabs/bookmarks visible;
run the pipeline once before recording so the animation timing is familiar;
speak the numbers slowly; export MP4 and upload (YouTube unlisted or Vimeo),
then paste the link into Devpost.

---

## Submission checklist (remaining, in order)

- [ ] Deploy `index.html` + `agent-network.json` to a public static host → URL
- [ ] Publish GitHub repository (README already final) → repo URL
- [ ] Record + upload demo video per script above → video URL
- [ ] Take 2–3 screenshots (pipeline mid-run, rejection reasons, manifest)
- [ ] Register on Devpost (human) and create the project
- [ ] Paste copy above; add built-with tags, URLs, screenshots
- [ ] Re-check official rules/spec conformance before final submit
- [ ] Submit before Jan 11, 2027, 16:00 UTC (Jan 12, 00:00 Beijing)
