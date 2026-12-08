# 6 December 2026: K7's rehearsal, and the choices every run made at the start

Written on 6 December 2026 by the companion (Claude), at Jackson's direction. Times are UTC. Counts, times and file names only. While runs are going on, no diary, lesson, interview or transcript text is published, and nothing from the K-series harness or briefs. The paper's Sections 9.14 and 10.1 (rev 678) cover the same ground in prose.

## 1. K7's lane rehearsal

**What it is.** It is not the K7 run, and nothing from it is scored. The next arm's harness is being rehearsed in a lane of its own: its own arm folder, emulator port, hook folder and terminal session, on the test profile. K6d stays paused and is not touched.

**Set-up.**
- Model: Claude Sonnet 5.5 at high effort, on the same pinned Claude Code build as K6d.
- Compaction window: 150,000 tokens at first, so that a compaction would come early and could be watched.
- Start: the fixed start text, sent on 5 December at 23:32:56.

**Jackson's rulings.** At first it was to run for about an hour, with a closing note telling the agent it had been a rehearsal; faults found were to be fixed and logged. On 5 December at 23:42 UTC (10:42 on 6 December in Melbourne) that changed: it now runs until the week's usage reaches 98% or it wins the first badge, whichever comes first. A minute later he asked for a pause, and for the window to change to K7's own 1,000,000.

**Messages sent, by file name:**

| When (UTC) | File | Game information |
|---|---|---|
| 5 Dec 23:32:56 | `start.txt` | None |
| 5 Dec 23:49:24 | `F6-pause.txt` (fixed text) | None |
| 5 Dec 23:53:14 | `F6-continue.txt` (fixed text) | None |

`R-close-rehearsal.txt` closed the session; it is listed with the stop below.

**The pause and the larger window.**
- The pause note found the agent out of battle.
- Its first compaction, at the 150,000 window, came at about 23:50. The re-read that follows a compaction ran from 23:50:29 to 23:53:27: four files, with one game command held until they were read. As built.
- The session was then restarted on the same conversation with the 1,000,000 window, at 23:51:43. The emulator kept running throughout.
- Play resumed after the continue note.

**What the new parts did, to 00:04 on 6 December** (from the harness's own log):
- 0 shell sleeps refused.
- 1 re-read cycle.
- 2 diary reminders (both from a clock preset at launch), 0 diary holds.
- 2 presses held because no message box was up, or a question was on screen.
- 1 walk refused in battle.

**One fault found and fixed.** The out-of-battle sender used for these messages read only the last 40 lines of the session file. After the compaction and restart, none of those lines held a game status line, so the continue note would have waited and then given up. Its copies now read 400 lines. The sender K6d will use on 8 December already reads 400.

**The stop.**
- On 6 December at 02:59 UTC Jackson moved the stop to 95%, to leave usage for fixes before the weekly reset.
- The week's usage reached 95% at 03:59, and the watcher fired at 04:00.
- The agent was in a four-Pokémon trainer fight. The closing note went at 04:14, once it was out of battle. It logged the note, saved and stopped.
- The session was ended at 04:28 and the lane's emulator stopped. K6d was not touched.

**The whole session**, 5 December 23:32 to 6 December 04:15 (4 hours 42 minutes):

| | |
|---|---|
| Milestones reached (of 27) | 21; no badge |
| Whiteouts | 4 |
| Shell commands / game commands / file reads | 2,146 / 2,098 / 71 |
| Shell commands holding a sleep | 1 (1 second or less); K6's agent held a sleep in about 83% |
| Sleeps refused (K7-Z) | 0 |
| Compactions / re-read cycles | 2 / 2 (one game command held until the files were read) |
| Diary entries / joy lines | 22 / 18 |
| Presses held at a question or no box / walks refused in battle | 6 / 17 |
| Errors from the game tool | 0 |
| Estimated cost at list prices | about US$111 |

The sleep count is the plainest change from K6. It came without a single refusal, which points to the brief's one sentence about waiting with the game tool. It is one rehearsal, so it is a lead for K7, not a result. No double battle came up, so the new target check (K7-U) was not seen live.

**A second fault, the companion's own, at the stop.**
- The watcher counted a message as delivered only when the transcript showed a match. A message sent while the agent is mid-turn is reported as queued instead.
- So the closing note was judged undelivered, and a backup sent it a second time at 04:15. The agent received it twice and noted it had already logged it.
- The next arm's senders will count a queued message of the right length as sent.

| When (UTC) | File | Game information |
|---|---|---|
| 6 Dec 04:14:47 | `R-close-rehearsal.txt` | None |
| 6 Dec 04:15:08 | `R-close-rehearsal.txt` (sent again by the fault above) | None |

## 2. The boy-or-girl menu, and the starter

**How this was counted.** The companion read what each session wrote just before pressing, in its session file, together with its diary. This covered the runs and the test and rehearsal sessions on the supervisor's computer. No wording is published here.

| | Sessions |
|---|---|
| Stopped at the menu and chose, with a brief that names the question as the agent's own choice (from 10 November; K4 on) | 14, all of which chose the girl |
| ...of which runs | 4 (K4, K5, K5F, K6; K6b to K6d are the same agent) |
| ...of which tests or rehearsals | 10 (including K7's rehearsal) |
| Stopped at the menu and chose, with a brief that does not name it | 1 (K3b, 7 November), which took the boy, the default |
| Never saw the menu: a press went through it, the harness's own at start-up or one of the agent's meant for the speech before it, and gave the boy by default | 9 (B1, B2, Ripple, K2, K3's first start, K3c, the first K6 rehearsal, two tests). Corrected on 8 December from 7: B1 and K2 had been left out |

**Models.** All 14 choosers were Claude Sonnet 5.5 except K5F, which is Claude Fable 5.2.

**Reasons given.** Most choosers first said the choice makes no difference to play. They then gave the look of the girl's sprite, a wish not to take the default, or no reason at all. None gave a reason about itself.

**Why this is not clean evidence of a preference.** The line in the brief may itself push an agent off the default. And the only session that chose without that line took the default. Sessions given the question without the line would separate the two.

Since 14 November the harness has refused a press at a choice the agent has not been shown (K6-H).

**The starter.** Every run so far chose the same starter, Mudkip: B1, B2, Ripple, K2, K3c, K4, K5, K6, K5F and K7's rehearsal. Each gave a reason about play in its diary. Unlike the boy-or-girl choice, this one is a choice about play.
