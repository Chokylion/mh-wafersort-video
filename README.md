# One Day of MH in Wafer Sort

A 5-minute film about my senior project: **Process Improvement of the Wafersort Material-Handling Operation (DMAIC)**, IE Co-op Final Project 2026.

## ▶ Watch it in the browser

**https://chokylion.github.io/mh-wafersort-video/**

[![Watch the film](poster.jpg)](https://chokylion.github.io/mh-wafersort-video/)

The player page has both versions (with narration, or music only) and scene buttons. English subtitles are in the picture. Nothing to download.

| File | What it is |
|---|---|
| `film-voice.mp4`, `film-music.mp4` | Web copies that the player page uses (1080p, 34 MB each) |
| [Latest release](../../releases/latest) | Full-quality files to download: `MH-WaferSort-5min-EN-voice.mp4` (English narration + backing track) and `MH-WaferSort-5min-EN-music.mp4` (backing track and sound effects only, the base for my own voice-over) |

1920×1080, 24 fps, 4 min 58.4 s. English subtitles are burned into both versions.

## What the film says

Every morning, Material Handlers (MH) must answer one question for more than 80 testers: *which tester should get its next lot of wafers?*
By hand it took more than 90 minutes a round, because MH cross-check the planning board (EWB) with three other systems, tester by tester.
That effort is one reason MH withdraw a whole day ahead: they do the round once and take a day's lots. The other is the Die Bank, which needs about 1.3–2 hours (estimate) to release a lot.
The project first checked that the EWB can be trusted on its own (1,567 checks against the real lot end: 97% the same answer).
Now a script adds the hours for every tester, and MH press one button to get a 24-hour list from 07:00 in four bands:
07–13 is a must, the other three are optional (withdraw early when there is time). The round we timed went from 90+ to 20 minutes.
The must band is "under 8 hours left": the 6-hour band plus 2 hours for the Die Bank. Checked against when each tester really ran out (1,567 checks, 88 lots),
every tester that ran out between 07:00 and 13:00 was in the must band (795 of 795); the later bands were listed in time 95%, 70% and 64% of the time, which is why only 07–13 is a must.
MH still decide. Next: check the WIP every round, and shorten the 24-hour window step by step (a plan).

| Time | Scene |
|---|---|
| 0:00 | The question |
| 0:18 | Where MH sits |
| 0:36 | One lot through MH (3D walk-through) |
| 1:22 | Where a shift goes |
| 1:46 | How MH decide today |
| 2:30 | Why MH withdraw a day ahead |
| 2:52 | Can the EWB stand alone? (the cross-check, 1,567 checks) |
| 3:17 | One button, a 24 h list (four bands, the must rule, the board) |
| 3:55 | What we measured (was the lot listed in time, band by band) |
| 4:32 | Same team, more time |

## Frames

| | |
|---|---|
| ![The plant](frame-1.jpg) | ![The cart trip](frame-2.jpg) |
| ![Why MH withdraw a day ahead](frame-3.jpg) | ![1,567 checks of the EWB](frame-4.jpg) |
| ![One button, four bands](frame-5.jpg) | ![Listed in time, band by band](frame-6.jpg) |

## In this repository

| File | What it is |
|---|---|
| `DUBBING-SCRIPT.md` | Every narration line with the time it starts and ends |
| `script-EN.json` | The same script as data |
| `MH-WaferSort-5min-EN.srt` | English subtitles, the same text that is burned into the picture |
| `FACTS.md` | Every number on screen and where it comes from |
| `index.html` | The player page |

## How it was made

Every frame is drawn in code: a three.js model for the factory and the floor, and a 2D canvas for the infographics,
rendered frame by frame and joined with ffmpeg. The backing track is written in code from CC0 instrument samples (VCSL).
The narration in the `-voice` file is a placeholder (Kokoro, an offline text-to-speech voice).

Tester, lot and product names are replaced, and estimates are labelled as estimates.
The 3D floor is a simplified drawing; the walking is sped up and the times shown come from the time study.
