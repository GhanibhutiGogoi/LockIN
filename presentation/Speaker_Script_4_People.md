# LockIn — 8-Minute Presentation + 2-Minute Q&A Script (4 Speakers)

**Course:** AIAA 3800 — Human-Centered Artificial Intelligence (HKUST Guangzhou)  
**Team:** Tseng Yenchi · Ghanibhuti Gogoi · Jiaqi Li · Yingwen Peng  
**Deck:** `LockIn_AIAA3800_Presentation.pptx` (9 slides, with subtitled `LockIn_Demo_Highlight.mp4` embedded on Slide 5)  
**Target Duration:** **~7 min 44 sec** presentation (hard stop at **8:00**) + **2:00 Q&A** = **10:00 total**

## Timing & Handoff Overview

| Slide | Section | Speaker | Target Window | Word Count |
| --- | --- | --- | --- | --- |
| 1 | Title — LockIn | **Tseng Yenchi** | 0:00 – 0:20 (~20s) | ~57 words (~24s) |
| 2 | Problem & significance | **Tseng Yenchi** | 0:20 – 0:55 (~35s) | ~77 words (~33s) |
| 3 | Research gap & contributions | **Tseng Yenchi** | 0:55 – 1:30 (~35s) | ~59 words (~25s) |
| 4 | Method overview | **Ghanibhuti Gogoi** | 1:30 – 2:20 (~50s) | ~146 words (~63s) |
| 5 | Live system demo | **Ghanibhuti Gogoi** | 2:20 – 4:00 (~9s spoken + 1:31 subtitled video) | ~29 words + 1:31 subtitled video |
| 6 | Key technical idea | **Jiaqi Li** | 4:00 – 5:05 (~65s) | ~115 words (~49s) |
| 7 | Evidence design | **Jiaqi Li** | 5:05 – 5:35 (~30s) | ~74 words (~32s) |
| 8 | Results: evidence, not a scoreboard | **Yingwen Peng** | 5:35 – 6:20 (~45s) | ~101 words (~43s) |
| 9 | Conclusion & future work | **Yingwen Peng** | 6:20 – 7:30 (~70s)  |  7:30 – 10:00 Q&A (2+ min) | ~184 words (~79s) |

**Per-Speaker Summary (at ~140 words/min):**
- **Tseng Yenchi:** 193 spoken words (~1.38 min)
- **Ghanibhuti Gogoi:** 175 spoken words (~1.25 min + 1:31 subtitled demo video)
- **Jiaqi Li:** 189 spoken words (~1.35 min)
- **Yingwen Peng:** 285 spoken words (~2.04 min)
- **Total Talk Runtime:** 842 spoken words (~6.01 min) + 1:31 video + ~12s handoffs ≈ **7.73 minutes** (leaving **2:00+ for Q&A**)

---

## Slide 1: Title — LockIn
**Speaker:** Tseng Yenchi  |  **Timing:** 0:00 – 0:20 (~20s)

[SPEAKER 1: Tseng Yenchi | ~20 seconds]

Hi everyone! I'm Yenchi, and with Ghani, Jiaqi, and Yingwen, we built LockIn for Human-Centered AI.

Ever sat down at 11 p.m. to read lecture slides, checked your phone 'for one second,' and lost twenty minutes? LockIn stays quiet while you focus, and turns the moment you drift into a quick, on-topic recap of your own slides.

---

## Slide 2: Problem & significance
**Speaker:** Tseng Yenchi  |  **Timing:** 0:20 – 0:55 (~35s)

[SPEAKER 1: Tseng Yenchi | ~35 seconds]

In a lecture hall, a professor pulls you back when you zone out. Studying alone at night, nobody notices—one stray tab turns into a long detour.

Site blockers and Pomodoro timers lock apps blindly, while gamified apps stay loud constantly.

Our bet: if your brain craves short-form video, redirect that urge back to your slides. On the right, you see our calm-to-rescue flow—quiet reading, a soft amber glow, then a quick vertical recap and one quiz question.

---

## Slide 3: Research gap & contributions
**Speaker:** Tseng Yenchi  |  **Timing:** 0:55 – 1:30 (~35s)

[SPEAKER 1: Tseng Yenchi | ~35 seconds]

Blockers don't sense drift, gamified apps don't react to attention, and passive gaze trackers don't help you learn.

We built LockIn around three human-centered contributions: calm-tech UX grounded in Weiser and CHI interruption research—dismissible with Escape, with the camera dot doubling as the off switch; dual-signal local sensing combining gaze with screen relevance; and learning-aligned micro-recaps with cross-deck memory.

[HANDOFF] Now Ghani will walk through our architecture and show LockIn live.

---

## Slide 4: Method overview
**Speaker:** Ghanibhuti Gogoi  |  **Timing:** 1:30 – 2:20 (~50s)

[SPEAKER 2: Ghanibhuti Gogoi | ~50 seconds]

Thanks Yenchi! Here's the pipeline left to right, highlighting how we split our two LLMs.

In Stage 1, everything stays local: MediaPipe and BlazeGaze track gaze in the browser, while PaddleOCR feeds a local Qwen3 4B LLM via llama.cpp to judge whether your screen matches your study goal—with a 60-second Taking Notes pause.

Stage 2 runs our calm-to-rescue state machine: only sustained drift triggers a rescue, and looking back for one second cancels it.

Stage 3 is our LLM and Recap Studio, which I built. Our main recap LLM—defaulting to gpt-6.2-sol and pluggable to Claude or any API—turns the last on-topic slide into a script and quiz. Kokoro TTS and a forced aligner stamp word timings, and the browser layers captions, gameplay, and music live with zero MP4 wait.

Stage 4 updates memory and builds your report—raw webcam frames never leave RAM. Let's watch it live.

---

## Slide 5: Live system demo
**Speaker:** Ghanibhuti Gogoi  |  **Timing:** 2:20 – 4:00 (~9s spoken + 1:31 subtitled video)

[SPEAKER 2: Ghanibhuti Gogoi | ~9s spoken + 1:31 subtitled video]

[BEFORE CLICKING PLAY — ~5s]
Here's a 90-second subtitled demo showing phone distraction, an off-topic novel switch, and the gaze report.

[CLICK PLAY — 1:31 subtitled video plays cleanly]

[AFTER VIDEO — ~4s, HANDOFF]
Next, Jiaqi will explain the two core mechanisms keeping this reliable and learning-aligned.

---

## Slide 6: Key technical idea
**Speaker:** Jiaqi Li  |  **Timing:** 4:00 – 5:05 (~65s)

[SPEAKER 3: Jiaqi Li | ~55 seconds]

Thanks Ghani! Two technical ideas make LockIn trustworthy.

First, dual-signal verification. Because webcam gaze alone is noisy, we fit a 9-point median-7 affine calibration to learn a personal 6D head-and-iris envelope, plus a 1.5-second eye-closure check. Signal 2 pairs PaddleOCR with local Qwen3 4B on active screen text—ignoring inactive tabs. Both feed a 30-second sustained-dwell gate: looking back cancels a rescue in one second, and missing frames pause the timer instead of guessing.

Second, learning-aligned adaptation. Our reward gives zero credit for clip watch time—only post-clip slide focus plus quiz accuracy, minus clip length. And EmbeddingGemma 2 recalls effective styles across decks, matching Bioenergetics to Cellular Respiration at 0.749 while filtering French grammar at 0.451.

---

## Slide 7: Evidence design
**Speaker:** Jiaqi Li  |  **Timing:** 5:05 – 5:35 (~30s)

[SPEAKER 3: Jiaqi Li | ~30 seconds]

We evaluated LockIn across two tracks.

Technically, we benchmarked BlazeGaze WebGL against EyeTheia WASM, tested EmbeddingGemma 2 on bilingual queries, verified live trigger timing at 30.4 seconds, and ran 290 automated tests.

In our live user study, 10 participants shared their screen to compare supervised and unsupervised learning, received live relevance tags and reminders, and rated eight dimensions plus open feedback. Honestly, this tests single-session usability and perceived focus, not long-term exam grades yet.

[HANDOFF] Now Yingwen will share our results.

---

## Slide 8: Results: evidence, not a scoreboard
**Speaker:** Yingwen Peng  |  **Timing:** 5:35 – 6:20 (~45s)

[SPEAKER 4: Yingwen Peng | ~45 seconds]

Thanks Jiaqi! Across all 10 participants on the left: ease of sharing hit 4.45, relevance agreement 4.40, and reminders helping users return to task scored 4.43. Nine of ten noticed reminders, adoption was 4.29, and perceived focus reached 4.15.

Crucially, the green bar at the bottom—flow disruption—averaged just 1.50 out of 5, confirming our calm-tech design felt helpful rather than nagging.

Technically, BlazeGaze ran at 25.9 milliseconds per frame—2.5 times faster than EyeTheia—and cross-deck recall ranked top-1 on 6 of 6 bilingual queries.

Users praised the videos for refocusing, while P5 flagged occasional gaze errors and P1 asked for chat privacy.

---

## Slide 9: Conclusion & future work
**Speaker:** Yingwen Peng  |  **Timing:** 6:20 – 7:30 (~70s)  |  7:30 – 10:00 Q&A (2+ min)

[SPEAKER 4: Yingwen Peng | ~55 seconds]

To wrap up with our key conclusions, honest limitations, and next steps:

First, LockIn shows that you don't need to lock students out of their devices to keep them focused. By pairing local dual-signal sensing with grounded short-form recaps, our early study hit 4.43 for helping users return to their task with just 1.50 for flow disruption—all while keeping raw webcam frames strictly on-device and rewarding post-clip focus instead of watch time.

At the same time, we saw clear limitations and human-centered risks: webcam gaze still struggles with posture shifts and glasses glare, browser tabs can't force OS-level focus above other apps, and full-screen sharing can accidentally expose personal chat popups—just like Participant 1 flagged. Playful clips also require strict cooldowns and quizzes so they never reward drifting.

So our future work focuses on three concrete steps: a four-week controlled trial against a plain reminder to measure delayed recall and fewer rescues over time, an Electron desktop shell with per-app allowlists and automatic chat redaction, and safe sensitive-topic plain mode.

Thank you so much! All four of us would love to take your questions.

---
