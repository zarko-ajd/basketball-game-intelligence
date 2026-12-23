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
| Camera systems (Pixellot, Hudl Focus) | Need dedicated hardware |
| Solo training apps (HomeCourt) | Track one player's drills, not a 5v5 game |
| Upload-your-footage services (Superstat, SportsVisio) | The closest. [Superstat's FAQ](https://superstat.com.au/faq) asks for visible jersey numbers and mid-court footage (checked December 2026) |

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

## Results

### Who is who: 61% → 90%

| Version | Held-out player photos named right | Right shooter (110 shots) |
|---|---|---|
| First whole-game run | 61% | 52% |
| Re-tracking + learning today's players from today's game | 74% | 70% |
| + pretrained re-identification embeddings | 73% | 71% |
| **+ cutting tracks where players cross** | **90%** | **89%** |

*Game 1. The photos are 634 crops from a 90-second segment that nothing was tuned on. The shooter column is scored about a second before the release. At the release itself, with players in contact, current code names 80%.*

### Who took the shot

On game 2, the first game recorded after the pipeline was built, it **answers ~2 of 3 shots and is ~99% right when it does; the rest go to the user**. That is 69 right, 1 wrong and 36 left blank, out of 106 shots scored.

Game 4 is the newest test, run with all code frozen. Of 43 made baskets, 28 had the right scorer with no question asked and 2 had the wrong one. So coverage held at about 2 in 3, but precision was nearer 93%.

### Made or missed

The system sorts each shot into *made*, *missed* or *ask the user*.

| Game 2 | Count | Errors |
|---|---|---|
| Called made | 33 | 0 in live play |
| Called missed | 61 | 0 real makes lost |
| Sent to the user | 20 | – |

*Cross-validated: each clip was scored by a model that had not seen it, but other clips from games 1 and 2 were in training. Four more baskets were called made after play had stopped; the ball went in, but they don't count.*

On game 4, which the model had never seen, 36 of 43 makes were counted automatically and 3 were lost. It also counted 2 baskets during the game that weren't real.

## What it produces

**Shot chart**

![Shot chart with 110 shots by zone, Dark and Light teams](docs/shot-chart.png)

**Game report, page 1**

![Anonymised box score, Dark 57, Light 51](docs/game-report.png)

*Both are screenshots of real reports from game 1, **built from my hand-logged ground truth, not from automatic detection**. The vision pipeline writes to the same event-log format. Automatic output covers points first; rebounds, assists and the rest are later work.*

## What isn't solved yet

- **Too many questions.** Game 4 needed 19 during play. The target is 10 or fewer per game.
- **Naming players in contact.** Accuracy drops at the moment of release, when bodies overlap.
- **Knowing when play is dead.** Baskets after a whistle still cause errors.
- **Generalisation.** All four test games come from one gym, with many of the same players. Other venues, balls and lighting are untested.
- **Settings that don't transfer.** Several thresholds chosen on some games fail on others, so each new game is scored once, frozen, before any tuning.
- **Cost.** A game takes roughly 3.5–6 GPU-hours, which needs to come down.

## My role

**I lead the project, its decisions, ground truth and evaluation; the code is written with Claude.**

- **Ground truth.** I hand-logged four full games, named players in about 1,300 image crops, and marked the shooter and release on about 320 shots.
- **Evaluation.** Every change is scored on all logged games, and one that makes any of them worse needs a stated reason to stay. Ideas dropped on the numbers include a public basketball dataset and using players' gaze to find the ball.
- **Field testing.** I tested camera position, lens, shutter speed, flicker and heat in the gym, including 56 minutes of continuous 4K60 recording.

## Stack

Python · PyTorch · OpenCV · ffmpeg · TrackNetV3 (ball) · RF-DETR (ball holder and shooter) · FastReID (appearance) · custom ByteTrack (tracking) · SciPy MILP (global assignment) · RunPod GPU jobs · single-file HTML/JS tools · pytest

---

© 2026 Zarko Ajdinovic. All rights reserved.
