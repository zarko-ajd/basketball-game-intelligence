# Basketball Game Intelligence

**Per-player box scores for full-court 5v5 basketball, from one phone on a stand.**

![Top-down replay of a tracked possession ending in a made three](docs/court-replay.gif)

*A real possession, redrawn from the system's own player tracks and names. It credited this three to Player 4 without asking, and the hand log agrees. The dashed shot line is drawn, not tracked.*

> Source is private, walkthrough and access on request. To ask, open an issue here.
> Players are anonymised (Player 1–10, Dark/Light), and this repo contains no code, footage or game logs.

## The problem

Clubs and pickup groups want real box scores, but few have anyone to keep them by hand.

| What exists | Where it falls short for a pickup game |
|---|---|
| Camera systems (Pixellot, Hudl Focus) | Need dedicated hardware, expensive |
| Solo training apps (HomeCourt) | Track one player's drills, not a 5v5 game |
| Upload-your-footage services (Superstat, SportsVisio) | [Superstat's FAQ](https://superstat.com.au/faq) asks for visible jersey numbers and mid-court footage which is rarely available |

**The gap I'm building for is games without jersey numbers.** Three things make that hard:

- **Identity.** Teammates dress alike and hide behind each other constantly, and the system has to know who is who for the whole game.
- **Scale.** The camera stands near a corner. In 4K, a player in the farthest corner is about 120 pixels tall, and the ball at the far rim is about 16 pixels wide.
- **Rules.** A ball through the net after the whistle doesn't count, so seeing the basket isn't enough.

## How it works

![Eight-step pipeline: record, calibrate, detect and track, name players, find events, event log, ask when unsure, outputs](docs/pipeline.svg)

Steps 1–3 turn video into player and ball tracks. Steps 4–5 decide who did what. Everything after that reads the event log, so a rule can change without processing the video again.

## Key decisions

| Decision | Why | Rejected alternative |
|---|---|---|
| The whole court is always in frame | A corner three that isn't recorded makes the box score wrong, and nobody is told | Main lens: 1.85x more pixels per player, but only ~88% of the play area in frame |
| Identity = pre-game line-up + global assignment | Players line up for a minute; tracks are then matched to those known players in one optimisation, so nobody is in two places at once | Jersey numbers or appearance matching as the main signal: pickup has no numbers, and teammates look alike |
| Cut tracks where players cross | Tracks often swap players when boxes overlap; the cut pieces are ~99% pure | Longer tracks: fewer pieces, but ~89% pure |
| The event log is the product | Stats, reports and highlights are computed from logged observations | Storing computed stats |
| Ask instead of guessing | A wrong name on a basket is obvious to the player who scored it | Forcing a name on every track: right shooter fell from 71% to 56% |
| No AGPL code in the shipped product | It will run as a server product, where AGPL requires offering users the source | Shipping YOLO. The tracker and ball detector are already replaced; the player detector is still YOLO in research runs and must be replaced before launch |
| Rented cloud GPU, one job per game | No upfront hardware cost while the pipeline is still changing | Buying a GPU before the pipeline is proven |

## Hurdles solved

| Hurdle | How it was solved | Result |
|---|---|---|
| No jersey numbers, similar clothes | A one-minute line-up, a model that learns today's players from today's game, and one global assignment | 61% → **90%** of held-out player photos named right |
| Players swap identities when they cross | Cut every track at contact, then name the pieces again | Track purity 89% → **99%** |
| A 16-pixel ball at the far rim | TrackNetV3 fine-tuned on our own footage | Ball found in **86%** of held-out frames (was 78%), with about 5x fewer false detections |
| Who took the shot, in a crowd | Trace the ball back from the rim, backed by a detector trained to recognise a player shooting | Scorer named automatically on **about 8 in 10** made baskets |
| Made or missed, from a steep angle | A video model on the rim, combined with geometry and net movement | **90%** of made baskets counted with no user input |
| Two or three points | Find where the shooter's feet left the floor, not where he landed | **93%** of 410 shots valued correctly |
| The camera sags or gets bumped | Re-align the court to the video through the game, and detect a moved stand | Small shifts are followed automatically; a moved stand is flagged for recalibration |
| Copyleft licence in the tracker | Wrote our own ByteTrack | Identical output on all **836,074** detections of a full game |
| Heat and light flicker while recording | Tested lens, shutter and position in the gym | **56 minutes** of continuous 4K60 without overheating |
| Slow manual logging | Built a keyboard-driven logging tool | 4.5x → **2.9x** real time |

## Results

### Who is who: 61% → 90%

| Version | Held-out player photos named right | Right shooter (110 shots) |
|---|---|---|
| First whole-game run | 61% | 52% |
| Re-tracking + learning today's players from today's game | 74% | 70% |
| + pretrained re-identification embeddings | 73% | 71% |
| **+ cutting tracks where players cross** | **90%** | **89%** |

*Game 1. Nothing was tuned on the photo segment. The shooter is identified about a second before the release.*

### Who scored

- **Across all four logged games**, the system named the scorer by itself on 134 of 166 made baskets and was right on 130 of them (**97%**).
- **On game 2**, counting misses too, it **answers ~2 of 3 shots and is ~99% right when it does; the rest go to the user**.

### Made or missed

- **Across all four games**, 150 of 166 made baskets (**90%**) were counted with no user input.
- **On game 2**, the first version sorted 94 shots by itself: 33 made and 61 missed, with no errors in live play. Another 20 went to the user.

*Games 1–3 were also used for development; game 4 was scored with the code frozen. The game 2 make/miss result is cross-validated.*

## What it produces

**Shot chart**

![Shot chart with 110 shots by zone, Dark and Light teams](docs/shot-chart.png)

**Game report, page 1**

![Anonymised box score, Dark 57, Light 51](docs/game-report.png)

*Both are screenshots of real reports from game 1, **built from my hand-logged ground truth, not from automatic detection**. The vision pipeline writes to the same event-log format. Automatic output covers points first; rebounds, assists and the rest are later work.*

## What isn't solved yet

- **Fewer questions.** The goal is at most 10 quick confirmations per game.
- **Heavy contact.** Naming players at the exact moment of release, when bodies overlap, is the main accuracy work left.
- **Dead balls.** Recognising that play has stopped, so late baskets don't count.
- **New gyms.** All four games come from one venue; recording elsewhere is the next real test.

## My role

**I lead the project, its decisions, ground truth and evaluation; the code is written with Claude.**

- **Ground truth.** I hand-logged four full games, named players in about 1,300 image crops, and marked the shooter and release on about 320 shots.
- **Evaluation.** I had the evaluation built as an automatic benchmark. Every change is now scored on all logged games, and each new game is scored once with the code frozen before anything is tuned on it.
- **Decisions.** Ideas are kept or dropped on measured results, and each decision is written down with its evidence.
- **Field testing.** I ran the camera, lens, shutter and heat tests in the gym.

## Stack

Python · PyTorch · OpenCV · ffmpeg · TrackNetV3 (ball) · RF-DETR (ball holder and shooter) · FastReID (appearance) · custom ByteTrack (tracking) · SciPy MILP (global assignment) · RunPod GPU jobs · single-file HTML/JS tools · pytest

---

© 2026 Žarko Ajdinović. All rights reserved.
