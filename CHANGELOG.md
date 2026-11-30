# CHANGELOG

## Cut 6 (30 Nov 2026): 07–13 MUST 100%

**Status:** the film in this repo (`film-*.mp4`, README, player page, release `v6`) is now **cut 6**, 4 min 58.4 s.

| # | Change | Why |
|---|---|---|
| F1 | "What we measured" (3:55), right panel: **was the lot listed in time, band by band**. 07–13 MUST **100%** (795 of 795) · 13–19 **95%** (386 of 407) · 19–01 **70%** (81 of 116) · 01–07 **64%** (62 of 97). The old panel (lots MH really withdrew: 57 / 86 / 78 / 66%, and 1,318 of 1,318) is gone. | The score now answers "does a tester ever wait?", not "which lot did MH pick" |
| F2 | The must rule is **under 8 hours left = 6 h band + 2 h for the Die Bank**; one new line in "One button" (3:17) and a note in the red column. | So the lot arrives before the tester runs out |
| F3 | New narration for the results: 1,567 checks on 88 lots; 07–13 100%; 13–19 95%, the night bands 70 and 64; the further away, the less sure, so only 07–13 is a must. | Follows the new panel |

Source of the numbers: `per-wafer-checks.csv` (1,567 checks, 88 lots, 19 testers), scored with `pwc5.js`. Everything else is cut 5b.

## Cut 5b (30 Nov 2026): cut 5 is live, with one more scene

**Status:** the film in this repo (`film-*.mp4`, README, player page, release `v5`) is now **cut 5b**, 4 min 49.5 s.

| # | Change | Why |
|---|---|---|
| E1 | New scene at 2:30, **"Why MH withdraw a day ahead"** (deck slide 6): making the list takes 90+ min a round, so MH do it once and take a day's lots; a lot takes about 1.3–2 h (estimate) to leave the Die Bank, so MH ask early. The project takes on the first. | Says from the start why MH withdraw so far ahead |
| E2 | The ending no longer names the Die Bank. Point 3 and the last line: **"Next: check the WIP every round, and shorten the 24-hour window, step by step"** (a plan). This replaces D6 below. | The Die Bank is a reason, not a bottleneck to stress |
| E3 | Timecodes after 2:30 move 23 s later than in the cut-5 list below: Can the EWB stand alone? 2:53 · One button 3:19 · What we measured 3:52 · Same team 4:23 · end 4:49 | The new scene |

## Cut 5 (30 Nov 2026): one button, a 24 h list

**Status:** done; see cut 5b above for what was added on top of this list.

### Decisions

| # | Decision | Why |
|---|---|---|
| D1 | Change the story to **one GENERATE button → a 24 h list from 07:00, 4 bands** | The real product on the web; easier to understand than the 24.5 h number |
| D2 | **07–13 is a must**, while 13–19, 19–01 and 01–07 are **optional** (withdraw early when there is time) | MH must withdraw what runs out this morning; the rest saves trips when there is time |
| D3 | **Cut S07 + S08** (one number, 24.5 h, window trials, 82% / 85%, target 90%) | No longer needed, because the list itself is the answer; it caused confusion |
| D4 | **Score per band** against what MH really withdrew (26 days): 57 / 86 / 78 / 66% + 1,318 of 1,318 | Shows how good each band is; no more "extra" |
| D5 | Board before pressing: **green = running, red = withdraw now, grey = no number** | Shows only what matters now |
| D6 | Next step: **check the WIP → turn the window down → cut the Die Bank lead time** | MH are already lean; the next bottleneck is the Die Bank |
| D7 | Keep: 90+ → 20 min, 140 min/day, +13 testers, ≈ $7,200/yr | Numbers unchanged (deck 25–26) |

Clip: https://github.com/Chokylion/mh-wafersort-video (the old cut 4 is on the web)
New story: **one button (GENERATE) → a 24 h list from 07:00, in 4 bands.** 07–13 is a must; 13–19, 19–01 and 01–07 are optional. The 24.5 h / 85% story is gone.

0:00–2:56 (S01–S06) **stays as it is.** Only the part after 2:56 changes.

---

### 1. Cut: 2:56 – 3:53 (S07 + S08)

| Old | Old content | Do |
|---|---|---|
| 2:56–3:08 | S07 "One number, one IF" (5.9 + 7.9 = 13.8 h, threshold = ?) | **cut all of it** |
| 3:08–3:53 | S08 "Finding the number": the 18 h / 19–27 h windows table, the 5 steps 75 lots → 24 h → 82% → 24.5 h → 85% | **cut all of it** |

![old S07](changelog/cut5/old-1-S07-one-number.jpg)
![old S08](changelog/cut5/old-2-S08-finding-number.jpg)

---

### 2. Replace: old S09 (3:53–4:18, the A4 list + IF ≤ 24.5 h) → new S09 "One button" (≈ 33 s)

![old S09](changelog/cut5/old-3-S09-A4-list.jpg)

**New S09: 3 parts**

1. Navy box: `running lot + lots already waiting = hours left`, plus a red button **GENERATE 24 h LIST**; the pointer clicks it.
   ![new 1](changelog/cut5/new-1-S09-formula-button.jpg)
2. Click → **4 band** columns open, with real lots from 16 Nov 08:21 (names replaced). 07–13 is red, **Must: withdraw now**. The other 3 are amber, **Optional: early is fine**.
   ![new 2](changelog/cut5/new-2-S09-four-bands.jpg)
3. The board before anyone presses: **green = running, red (pink) = withdraw now, grey = no number, MH check**. The Thai legend is overlaid in English.
   ![new 3](changelog/cut5/new-3-S09-board.jpg)

Narration (new):
- "Now a script adds the hours for every tester: the running lot, plus the lots already waiting."
- "MH press one button, and get a 24-hour list from 7 a.m., in four bands."
- "7 a.m. to 1 p.m. is a must: withdraw now. The other three bands are optional: MH can withdraw early when they have time."
- "On the board, only what matters now: green is running, red is withdraw now, grey has no number, so MH check it."

---

### 3. Change: S10 "What we measured" (old 4:18 / at 4:36): **swap the right panel only**

The left panel (90+ → 20 min, −70 min) **stays the same.**

| | Right panel |
|---|---|
| Old | Old rule 56% (45/80) vs 24.5 h rule 85% (68/80), target 90%, "5 points short" |
| New | **Lots on the list that MH really withdrew, per band (26 days, 13 Oct–24 Nov):** 07–13 **57%** (12/21, MUST) · 13–19 **86%** (69/80, best) · 19–01 **78%** (80/103) · 01–07 **66%** (76/116) + **1,318 of 1,318** run-outs before 01:00 were on the list |

Old:
![old S10](changelog/cut5/old-4-S10-right-56-85.jpg)
New:
![new S10](changelog/cut5/new-4-S10-bands-scored.jpg)

Narration (new, after the 90+ → 20 min line):
- "Then we scored the list against what MH really withdrew, over 26 days, band by band."
- "1 to 7 p.m. was the best, at 86 percent. 7 a.m. to 1 p.m. is small: the night shift takes the urgent lots first."
- "And every lot that ran out before 1 a.m. was on the list."

Why 07–13 is only 57%: 9 lots were not taken. 4 were taken later, 2 had no rack location, 3 stayed in the rack.

---

### 4. Change: S11 + closing card (old 4:37)

The 140 min/day, +13 testers and ≈ $7,200 lines **stay the same.** Only the 3 points and the closing card change.

| | Old | New |
|---|---|---|
| Point 1 | One written rule | **One button**: the same 24 h list for anyone |
| Point 2 | Anyone gets the same list | **MH still decide**: 07–13 is a must, the rest optional |
| Point 3 | MH still decide | **Next**: check the WIP, turn the window down, then cut the Die Bank lead time |
| Closing card | "One number, one IF." | **"One button, a 24 h list. MH still decide."** |

![new S11](changelog/cut5/new-5-S11-points.jpg)
![closing](changelog/cut5/new-6-closing.jpg)

New narration (end):
- "One button, the same list for anyone, and MH still decide."
- "Next: check the WIP, turn the window down, and cut the Die Bank lead time."

---

### 5. New timecodes

| Scene | Old (cut 4) | New (cut 5) |
|---|---|---|
| S01–S06 | 0:00–2:56 | 0:00–2:56 (same) |
| S07, S08 | 2:56–3:53 | — (cut) |
| S09 The product | 3:53 | **2:56** |
| S10 What we measured | 4:18 | **3:29** |
| S11 + closing | 4:37 | **4:00** |
| End | 4:59 | **4:26** |

---

### 6. Assets to use

| File | What it is |
|---|---|
| [img/asset-list24.png](changelog/cut5/asset-list24.png) | The 24 h list after GENERATE (16 Nov 08:21, 8 lots) |
| `changelog/cut5/old-*.jpg` | Frames from the old clip, for finding the cut points |
| `changelog/cut5/new-*.jpg` | What the new scenes should look like |

Number sources: deck slides 19–21 (band list, board, per-band scoring) and slide 25–26 (time, +13 testers).

---

## Cut 4 (ae4e6e5): English subtitles in the picture, the EWB check, five windows in lots
## Earlier: player page (0d90228), first film (facd3dc)
