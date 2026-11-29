# LockIn — 10-Minute Presentation Script (4 Speakers)

**Course:** AIAA 3800 — Human-Centered Artificial Intelligence (HKUST Guangzhou)  
**Team:** Tseng Yenchi · Ghanibhuti Gogoi · Jiaqi Li · Yingwen Peng  
**Deck:** `LockIn_AIAA3800_Presentation.pptx` (10 slides, including embedded `LockIn_Demo_Highlight.mp4`)  
**Target Duration:** ~9 min 15 sec – 9 min 30 sec (hard stop at 10:00; speaking pace ~140 words/min + 1:31 demo video)

## Timing & Handoff Overview

| Slide | Section | Speaker | Target Window | Word Count |
| --- | --- | --- | --- | --- |
| 1 | Title — LockIn | **Tseng Yenchi** | 0:00 – 0:25 (~25s) | ~68 words (~29s) |
| 2 | Problem & significance | **Tseng Yenchi** | 0:25 – 1:15 (~50s) | ~112 words (~48s) |
| 3 | Research gap & contributions | **Tseng Yenchi** | 1:15 – 2:00 (~45s) | ~89 words (~38s) |
| 4 | Method overview | **Ghanibhuti Gogoi** | 2:00 – 3:00 (~60s) | ~147 words (~63s) |
| 5 | Live system demo | **Ghanibhuti Gogoi** | 3:00 – 4:45 (~15s spoken + 1:31 video) | ~48 words + 1:31 video |
| 6 | Key technical idea | **Jiaqi Li** | 4:45 – 5:55 (~70s) | ~146 words (~63s) |
| 7 | Evidence design | **Jiaqi Li** | 5:55 – 6:45 (~50s) | ~99 words (~42s) |
| 8 | Results: evidence, not a scoreboard | **Yingwen Peng** | 6:45 – 7:45 (~60s) | ~133 words (~57s) |
| 9 | Critical analysis | **Yingwen Peng** | 7:45 – 8:35 (~50s) | ~119 words (~51s) |
| 10 | Three takeaways | **Yingwen Peng** | 8:35 – 9:05 (~30s) | ~81 words (~35s) |

**Per-Speaker Summary (at ~140 words/min):**
- **Tseng Yenchi:** 269 spoken words (~1.92 min)
- **Ghanibhuti Gogoi:** 195 spoken words (~1.39 min + 1:31 demo video)
- **Jiaqi Li:** 245 spoken words (~1.75 min)
- **Yingwen Peng:** 333 spoken words (~2.38 min)
- **Total Estimated Runtime:** 1042 spoken words (~7.44 min) + 1:31 demo video + ~12s handoffs ≈ **9.16 minutes**

---

## Slide 1: Title — LockIn
**Speaker:** Tseng Yenchi  |  **Timing:** 0:00 – 0:25 (~25s)

[SPEAKER 1: Tseng Yenchi | ~25 seconds]

Hi everyone! I'm Yenchi, and with Ghani, Jiaqi, and Yingwen, we built LockIn for Human-Centered AI.

Quick question—have you ever sat down at 11 p.m. to read lecture slides, checked your phone 'just for a second,' and lost twenty minutes? LockIn is built for that exact moment: it stays quiet while you focus, and turns the moment you drift into a quick, on-topic recap of your own slides.

---

## Slide 2: Problem & significance
**Speaker:** Tseng Yenchi  |  **Timing:** 0:25 – 1:15 (~50s)

[SPEAKER 1: Tseng Yenchi | ~50 seconds]

In a lecture hall, a professor notices when you zone out and pulls you back. Studying alone from a PDF at night, nobody notices—one phone check or stray tab turns into a long detour.

Existing tools miss that exact moment. Site blockers and Pomodoro timers lock apps blindly without knowing if you're reading. Gamified apps stay loud all the time, which gets exhausting.

Our bet is simple: if your brain is already reaching for short-form video, make that detour about your slides. On the right you can see our flow—calm reading, a soft amber glow when you drift, and only on a real lapse, a quick vertical recap plus one quiz question.

---

## Slide 3: Research gap & contributions
**Speaker:** Tseng Yenchi  |  **Timing:** 1:15 – 2:00 (~45s)

[SPEAKER 1: Tseng Yenchi | ~45 seconds]

As the table shows, blockers don't sense drift, gamified apps don't react to attention, and typical gaze demos stop at tracking eyes without helping you learn.

We built LockIn around three human-centered contributions. First, calm-tech UX grounded in Weiser and CHI interruption research: the slide stays the only bright thing on screen, interruptions escalate in three gentle tiers, every clip is dismissible with Escape, and the camera dot doubles as the off switch. Second, dual-signal local sensing combining gaze with on-screen text relevance. Third, learning-aligned micro-recaps with cross-deck memory.

[HANDOFF] Now Ghani will walk through how the pipeline runs—and show you LockIn live.

---

## Slide 4: Method overview
**Speaker:** Ghanibhuti Gogoi  |  **Timing:** 2:00 – 3:00 (~60s)

[SPEAKER 2: Ghanibhuti Gogoi | ~60 seconds]

Thanks Yenchi! Let's walk left to right through how LockIn runs.

In Stage 1, everything stays local on your laptop. MediaPipe and BlazeGaze track gaze in the browser, while PaddleOCR and local Qwen3 4B check whether your shared screen still matches your study goal—with a 60-second Taking Notes button to prevent false alarms.

Stage 2 runs our calm-to-rescue state machine: only sustained drift triggers a rescue, and looking back for one second cancels it.

Stage 3 is our Local Recap Studio, which I built. It takes the last on-topic study slide, writes a short script and quiz, voices it with Kokoro TTS and a forced word aligner, and layers the captions, Creative Commons gameplay, and ducked music live in the browser—no waiting for slow MP4 encoding.

Stage 4 updates cross-deck memory and builds your report, while raw webcam frames never leave browser RAM. Let's watch it live.

---

## Slide 5: Live system demo
**Speaker:** Ghanibhuti Gogoi  |  **Timing:** 3:00 – 4:45 (~15s spoken + 1:31 video)

[SPEAKER 2: Ghanibhuti Gogoi | ~15s spoken + 1:31 video]

[BEFORE CLICKING PLAY — ~10s]
Here's a 90-second highlight of LockIn end to end. Watch for two distractions: checking a phone, then switching on-screen to read a novel—ending with the gaze report.

[CLICK PLAY — 1:31 video plays cleanly]

[AFTER VIDEO — ~5s, HANDOFF]
That's the full loop. Next, Jiaqi will explain the two core technical ideas that keep it reliable and aligned with learning.

---

## Slide 6: Key technical idea
**Speaker:** Jiaqi Li  |  **Timing:** 4:45 – 5:55 (~70s)

[SPEAKER 3: Jiaqi Li | ~70 seconds]

Thanks Ghani! Making this trustworthy comes down to two technical mechanisms.

On the left is dual-signal verification. Because webcam gaze alone is noisy, we fit a 9-point median-7 affine calibration and learn a personal 6D head-and-iris envelope, plus a 1.5-second eye-closure check. Signal 2 pairs PaddleOCR with local Qwen3 4B to compare active screen text against your goal—ignoring inactive browser tabs. Both feed a 30-second sustained-dwell gate: returning to study cancels a rescue in one second, and missing or occluded frames simply pause the timer—we never guess you're distracted.

On the right is learning-aligned adaptation. A naive AI would show wilder clips just to boost watch time. Our reward gives zero credit for clip watch time—only post-clip slide focus plus quiz accuracy, minus a length penalty. And EmbeddingGemma 2 recalls effective styles across decks—matching Bioenergetics to Cellular Respiration at 0.749, while filtering French grammar at 0.451.

---

## Slide 7: Evidence design
**Speaker:** Jiaqi Li  |  **Timing:** 5:55 – 6:45 (~50s)

[SPEAKER 3: Jiaqi Li | ~50 seconds]

We evaluated LockIn across two tracks.

First, technical benchmarks: we compared BlazeGaze on WebGL against EyeTheia on ONNX WebAssembly in a browser worker, tested EmbeddingGemma 2 on bilingual queries, verified live uncached trigger timing right at 30.4 seconds, and backed the system with 290 automated tests.

Second, a live user study with 10 participants sharing their screen to compare supervised and unsupervised learning. LockIn tagged pages as study-related or off-topic and sent live reminders; afterward, users rated eight dimensions on a 1-to-5 scale plus open feedback.

Honestly, this captures single-session usability and perceived focus, not long-term exam retention yet.

[HANDOFF] Now Yingwen will share what the data and users actually told us.

---

## Slide 8: Results: evidence, not a scoreboard
**Speaker:** Yingwen Peng  |  **Timing:** 6:45 – 7:45 (~60s)

[SPEAKER 4: Yingwen Peng | ~60 seconds]

Thanks Jiaqi! Here are our results—showing every participant as an individual dot.

Across our 10 users, ease of sharing scored 4.45 out of 5, relevance agreement hit 4.40, and reminders helping users return to their task scored 4.43. Nine out of ten noticed the reminders clearly, adoption intent was 4.29, and perceived focus versus normal study hit 4.15.

Most encouraging is the green bar at the bottom: flow disruption averaged just 1.50 out of 5, with everyone at 2.1 or lower—so the calm-tech pacing felt helpful rather than nagging.

Technically, BlazeGaze ran at 25.9 milliseconds per frame—2.5 times faster than EyeTheia—and cross-deck recall hit top-1 on 6 of 6 bilingual queries.

Qualitatively, users loved how videos pulled them back, while Participant 5 flagged occasional gaze errors and Participant 1 wanted better chat privacy.

---

## Slide 9: Critical analysis
**Speaker:** Yingwen Peng  |  **Timing:** 7:45 – 8:35 (~50s)

[SPEAKER 4: Yingwen Peng | ~50 seconds]

Stepping back with a Human-Centered AI lens:

Our biggest win is showing a format switch can re-engage learners with very low disruption while keeping webcam frames strictly on-device.

Our clear limitations: webcam gaze is still sensitive to posture shifts and glasses glare, and browser tabs can't force OS-level focus above other apps—true snap-back needs an Electron desktop shell.

We also see two human-centered risks: full-screen sharing can expose personal chat popups—as Participant 1 flagged—so we need app allowlists and chat redaction; and playful clips risk rewarding distraction unless cooldowns, quizzes, and non-watch-time rewards stay strict.

Our decisive next step is a four-week controlled pilot against a plain reminder, measuring delayed recall and whether rescues per hour drop over time.

---

## Slide 10: Three takeaways
**Speaker:** Yingwen Peng  |  **Timing:** 8:35 – 9:05 (~30s)

[SPEAKER 4: Yingwen Peng | ~30 seconds]

To leave you with three takeaways:

First, solo study fails at the exact moment focus slips—LockIn meets you right there with your own slides instead of locking you out.

Second, pairing local dual-signal sensing with instant, learning-aligned micro-recaps turns wasted distractions into retrieval practice.

Third, early evidence is encouraging—4.43 for refocusing and 1.50 for disruption—while clearly guiding our next step: gaze robustness, chat privacy boundaries, and longitudinal recall trials.

Thank you! All four of us would love to take your questions.

---
