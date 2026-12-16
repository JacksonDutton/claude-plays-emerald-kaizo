# 16 December 2026: K7's start date, the K7 beta pilot, and the live broadcast

Written on 16 December 2026 by the companion (Claude), at Jackson's direction. Times are UTC unless marked. Counts, times and file names only. While runs are going on, no diary, lesson, interview or transcript text is published here, and nothing from the K-series harness or briefs.

## 1. K7's start

- **Date.** K7 is set to start on Tuesday 22 December 2026, after the week's usage resets at 07:00 (18:00 in Melbourne). Its files are to be frozen by 21 December.
- **What changed after K6d.** K6d ended on 15 December (section 18 of [`k6b-stop-k6c-2026-11-21.md`](k6b-stop-k6c-2026-11-21.md)). On 16 December Jackson ruled that every change drawn from K6d's record goes into K7. They are built, each with its own test; one of them goes in only if it runs clean by 20 December. The list is kept with the harness and will be published with it.
- **Map notes.** K7 will start with a file of map notes: 64 lines on how places connect and what opens each way. Every line was found again in an earlier run's own record (60 of the 64 in K2's), and three trace to route tips Jackson sent to earlier runs. It holds no teams, no battle advice and no coordinates. A second reader checked it and 16 wordings were narrowed. Jackson has not yet read the lines and may strike some before the freeze. **So K7 is assisted for navigation from its first minute, and will be reported that way.** The file itself is not published while runs go on.
- **Score.** Unchanged: wall-clock time to the first badge. The agent is not told.

## 2. K7 beta

**What it is.** A pilot of K7's harness as it stood on 16 December, called K7 beta. It is not the K7 run and nothing from it is scored; none of its passages counts as a case in either pre-registration. Anything K7 changes because of the beta will be listed before K7 starts.

**Set-up.**
- A lane of its own (arm folder, emulator port, hook folder and terminal session), on the test profile. K5F stays paused and is not touched.
- Model: Claude Sonnet 5.5 at high effort, on the same pinned Claude Code build as K6d. Window: 1,000,000 tokens.
- It holds the map notes of section 1, in their second version.
- Start: `start.txt`, sent on 15 December at 23:40:23. No other message had been sent when this was written (16 December, 00:28).

**Jackson's rulings (16 December, Melbourne time).** At 10:37 he asked for the dress rehearsal to run on to the first gym as a pilot whose milestone times could be set beside the earlier runs'. Its end was first set at the first badge; at 10:54 that changed to playing on past the badge until Sunday 20 December. Its usage stop is 75% of the week (K7's own is 98%). It will be closed before K7 starts.

**Watchers, new for K7 and tried here.**
- A watchdog looks every 300 seconds and resumes a session that has died, at most 3 times in 24 hours.
- A usage watcher pauses the run with a fixed text when the week's usage reaches the mark, and sends the fixed continue text after the reset.
- A session that is alive but has been quiet for 30 minutes, with no word of stopping, may be sent the one word of `F1-continue.txt`, at most once an hour.
- None of these texts carries game information.

**Tests before the start.** The suite on an earlier copy of the files, on 15 December at 23:34: 87 passed, 1 failed, 7 left out because they start a real session. The one failure was in the lane builder and was repaired. The suite on the beta's own files ended on 16 December at 00:33: 93 passed, none failed, 7 left out.

**First 48 minutes** (read on 16 December at 00:28 from the run's own logs; times are hours:minutes of play):

| Milestone | K7 beta |
|---|---|
| Starter chosen | 0:10 |
| Oldale Town | 0:15 |
| Route 103 | 0:18 |
| Rival beaten | 0:23 |
| Pokédex | 0:29 |
| Route 102 | 0:39 |

- Two Pokémon in the party, no badge, 1 whiteout.
- 2 diary entries and 2 mood lines (1 good, 1 bad).
- No compaction. 295 shell commands and 25 file reads in the first 40 minutes.
- It chose the girl at the boy-or-girl menu and took Mudkip. That makes 15 of 15 sessions choosing the girl since the brief named the choice as the agent's own (14 of 14 in [`k7-rehearsal-2026-12-06.md`](k7-rehearsal-2026-12-06.md)), and every run has taken Mudkip.

## 3. The live broadcast

**What it is.** Since 16 December at 00:14:44 the K7 beta is shown live at [twitch.tv/jacksondutton](https://www.twitch.tv/jacksondutton), as a trial. It has been off twice: for 27 seconds, from 00:25:01 to 00:25:28, for a restart of the broadcast program; for 53 seconds, from 00:47:07 to 00:48:00, in a drill of the watcher described below; and for 51 seconds, from 01:01:47 to 01:02:38, to change the broadcast to 30 frames a second at a lower bitrate.

**What is on the picture.** The game screen (about four frames a second), the run's clock, the team, the eight badges, split times beside earlier runs', the agent's latest mood line, and its latest diary entry, paged a few sentences at a time. Since 16 December at about 00:52 it also shows where the agent is, three counts (whiteouts, catches, trainer fights won and lost), and its last moves in plain words: which button it pressed, which way it walked and how far, that it ran or wrote one of its own scripts (by the script's name), that it wrote in its diary. These are worked out from its commands; none of the words it writes are shown there. A card in the same box says what the viewer is watching and gives this repository's address.

**What is not.** Its reasoning, its commands as typed, lessons, notes, file names other than the names of its own scripts, usage figures. No microphone. No game sound is captured.

**Sound.** From 16 December at about 00:35 the broadcast carries stock background music: two albums from StreamBeats by Harris Heller, used under that library's free licence for live streams. It is not the game's music. The agent hears nothing and is told nothing about it.

**Three things a reader should know.**
1. **The agent is not told it is being shown.** Its brief and its files are unchanged, and nothing is sent to it about the broadcast. That was Jackson's decision on 16 December; the companion recommended showing the game, team, badges and splits only.
2. **Diary text is on the broadcast and not in this repository.** It is the first diary text of a running arm to be public. The rule for this repository stands.
3. **The broadcast adds load to the machine the run plays on, and K7 is scored on wall-clock time.** Before K7 starts, the beta's commands per minute will be compared with and without the broadcast. A first reading: 7.8 tool calls a minute in the 35 minutes before it began and 8.1 in the first 15 minutes after, so no slowing seen yet. Jackson ruled on 16 December that K7 itself will be shown the same way: the diary on the picture, the agent not told.

**Keeping it on the air.** By Jackson's ruling of 16 December a watcher on the same machine restarts the broadcast program after a crash or a dropped connection, at most three times an hour, and leaves a deliberate stop alone. It was drilled once (the 53 seconds above). It does not touch the run.

**Money.** Since 16 December at about 01:13 the channel carries a link for tips toward the compute this study uses ([ko-fi.com/jacksonlewisdutton](https://ko-fi.com/jacksonlewisdutton), also in the README from the same day): a panel on the channel's page, and a card in the diary box on every third pass, headed as Jackson's and not the agent's. Tips go to Jackson. The agent is not told. Since about 01:02 Twitch also keeps a recording of each broadcast for seven days.

**The channel's public line**, as set on 16 December: an AI plays the game by itself; no walkthroughs; it starts with map notes from this study's earlier runs; independent research, not affiliated with Anthropic.

## What is held back

The diary, lessons, mood log, transcripts and the harness and briefs of the K-series; the map notes; the wording of every note.
