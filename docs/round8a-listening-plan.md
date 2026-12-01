---
title: "Round 8a-h: blind orca listening round"
date: 2026-12-01
type: plan
status: registered
tags: [wal.funk_891, orca, listening, round8]
---

# Round 8a-h: blind orca listening round (owner decision 2026-12-01)

Committed and pushed **before** any audio for this round is fetched. Owner chose this path (option b) over a round 11
with weaker counter-examples.

## Question

1. Are the human-reported orca encounters used in [[round8-plan]] (8a-r) audible in the archive at the block level?
2. Are the model's false alarms on quiet blocks (14 of 80 in 8a-r) partly unreported orcas?

This is a **listening round, not a test**. It has no pass mark. It never changes the verdicts of 7e, 8a-r or round 10.
It is counted on the page as a listening round.

## Blocks (all from 8a-r, `results/round8ar/blocks.jsonl`, scores already known)

| Group | Rule | n |
|---|---|---|
| Q+ firing quiet | quiet blocks with ≥ 3 windows ≥ 0.9 | all 14 |
| Q- non-firing quiet | quiet blocks with < 3 windows ≥ 0.9, seeded draw (seed 8811) | 14 |
| E- missed events | event blocks with < 3 windows ≥ 0.9 | all 6 |
| E+ detected events | event blocks with ≥ 3 windows ≥ 0.9, seeded draw (seed 8812) | 16 |
| Repeats | seeded draw (seed 8813) from the 50 above, hidden | 10 |

Total 60 clips, shuffled (seed 8814). If a block's audio can no longer be fetched it is replaced by the next draw of
its group (Q-, E+) or dropped and counted (Q+, E-).

## Clips

- One excerpt per block: **60 s centred on the block's highest-scoring 5-s window** (first one on ties), clipped to the
  block (start = min(max(5k + 2.5 - 30, 0), 540) s for window k). Same rule for every group, so the excerpt choice
  does not reveal the group.
- Shown with a spectrogram. No date, feed, score or group shown. Answer buttons unlock after one full playback.
- Answers: **orca calls yes / no / unsure**. Listening page: `label.html?mode=r8ah`.
- The manifest (clip → block, group) stays off the public repo until the labels are in.

## Measures (descriptive only)

1. Share "yes" in E+ and in E-, with unsure reported separately and excluded from the share.
2. Share "yes" in Q+ against Q-; Fisher's exact test reported as a description, not as a decision.
3. Owner test-retest Cohen's kappa on the 10 repeats. If kappa < 0.6 the round is reported as
   "labels too unreliable" and measures 1-2 are shown only with that warning.

## Known limits

- An excerpt around the highest-scoring window may miss the calls in a missed event (E-), where that window is weak.
  "No" in E- is a hint, not proof that the encounter was inaudible.
- One listener (the owner), not an orca expert; 60 s per block, not the full 10 minutes.
- Small groups (6-16): shares carry wide intervals and are reported with counts.
