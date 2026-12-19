# 16 December 2026: K7's start date, the K7 beta pilot, and the live broadcast

Written on 16 December 2026 by the companion (Claude), at Jackson's direction. Times are UTC unless marked. Counts, times and file names only. While runs are going on, no diary, lesson, interview or transcript text is published here, and nothing from the K-series harness or briefs.

## 1. K7's start

- **Date.** (Superseded 19 December: K7 is delayed and no date is set; see [the note of 19 December](k7-beta-end-2026-12-19.md).) K7 was set to start on Tuesday 22 December 2026, after the week's usage resets at 07:00 (18:00 in Melbourne). Its files are to be frozen by 21 December.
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

**Jackson's rulings (16 December, Melbourne time).** At 10:37 he asked for the dress rehearsal to run on to the first gym as a pilot whose milestone times could be set beside the earlier runs'. Its end was first set at the first badge; at 10:54 that changed to playing on past the badge until Sunday 20 December. Its usage stop was first 75% of the week and was raised to 90% at 12:01 (K7's own is 98%). At about 13:15, shown that the week's usage had risen from 15% to 27% in the beta's first 2 hours 23 minutes with the companion building beside it, he ruled that the companion builds until the figure reads 50% and then keeps to checks and necessary work. At about 14:52 he moved that line to 65% for the day (the companion had recommended keeping 50%). On that use the beta is expected to meet its 90% stop before Sunday. It will be closed before K7 starts.

**Watchers, new for K7 and tried here.**
- A watchdog looks every 300 seconds and resumes a session that has died, at most 3 times in 24 hours.
- A usage watcher pauses the run with a fixed text when the week's usage reaches the mark, and sends the fixed continue text after the reset.
- A session that is alive but has been quiet for 30 minutes, with no word of stopping, may be sent the one word of `F1-continue.txt`, at most once an hour.
- None of these texts carries game information.

**Tests before the start.** The suite on an earlier copy of the files, on 15 December at 23:34: 87 passed, 1 failed, 7 left out because they start a real session. The one failure was in the lane builder and was repaired. The suite on the beta's own files ended on 16 December at 00:33: 93 passed, none failed, 7 left out.

**What the beta has found** (read on 16 December at 02:20).
- **One fault, and it was the harness's.** The monitor raised its "direct input" alarm three times (00:10, 01:20, 02:10). That alarm exists to show an agent reaching the emulator by some way other than the game tool. Every line behind it (1,300 by 01:46) was a memory read made by the harness's own type-and-team tool, which had not been given the command token the game tool has carried since 10 December. The agent ran that tool 16 times in its first 2 hours 17 minutes, as its brief describes; one run during a trainer fight writes 250 such lines (reproduced on a test emulator). Nothing was refused and play was not affected. For K7 the tool carries the token: a test that fails on the old file and passes on the new (7 of 7), and the alarm's own rule, which had no test, now has one (7 of 7). The beta keeps the old file, because nothing is changed on a running arm, so its record will show the alarm in every hour that tool is run; those alarms are the tool's.
- **A false flag removed on 16 December has stayed away.** The harness used to mark the battle prompt as an unread yes-or-no question for a moment (2,460 of the 2,716 flagged lines in K6d's log). In the beta's first 2 hours 17 minutes there are 7 flagged lines, and all 7 are real yes-or-no questions.
- **One reply lost at start-up.** A single game-tool call got no reply 36 seconds after the start, and none since. K7's change that makes game-tool calls take turns is in the beta.
- **Its first compaction, and what did not come back.** At 04:24:43 on 16 December, 4 hours 44 minutes in, the session's context was compacted for the first time (965,040 tokens before, 126,958 after). The harness then holds the game tool until a list of the agent's own files has been read again. It listed seven; all seven were read within four seconds, the list was empty six seconds after the compaction, and play resumed 27 seconds after the agent's last command before it. That was the first live use of this step on K7's files, and it worked. The map notes were not on the list. The agent had read them once, in its first minute, and did not read them again by itself (none by 05:10, 46 minutes later). Leaving them off the list had been the companion's choice when the notes were built that morning, and the brief said so. No run in this study has used the notes search, so a map that leaves the context at the first compaction is a map the later parts of the game never see.

**What K7 takes from the beta so far.** (1) The type-and-team tool carries the command token. (2) The game picture written for the broadcast 15 times a second instead of 4: display only, and in K7 only if the emulator's speed and the whole test suite are unchanged by 20 December (speed: unchanged at 60.00 frames a second on the test emulator; suite: a first run with this change gave 93 passed and 1 failed, the failure being an older test that counts the lines changed in one file and did not know of this change's two; that test was repaired, and the run with both changes in ended at 02:40 with 95 passed, none failed and 7 left out because they start a real session). (3) The broadcast itself, section 3. (4) The map notes are on the list read again after every compaction: ruled by Jackson on 16 December, minutes before the beta's first compaction; one line of the re-read step and two sentences of the brief, with a test that fails on the old files (3 of 7) and passes on the new (7 of 7). The beta is not changed. With this in, K7 is assisted for navigation throughout, not only in its first hours. The suite with all four changes in ended at 05:08 on 16 December: 97 passed, none failed, 7 left out because they start a real session.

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

**What it is.** Since 16 December at 00:14:44 the K7 beta is shown live at [twitch.tv/jacksondutton](https://www.twitch.tv/jacksondutton), as a trial. It has been off three times: for 27 seconds, from 00:25:01 to 00:25:28, for a restart of the broadcast program; for 53 seconds, from 00:47:07 to 00:48:00, in a drill of the watcher described below; and for 51 seconds, from 01:01:47 to 01:02:38, to change the broadcast to 30 frames a second at a lower bitrate.

**What is on the picture.** The game screen (about four frames a second), the run's clock, the team, the eight badges, split times beside earlier runs', the agent's latest mood line, and its latest diary entry, paged a few sentences at a time. Since 16 December at about 00:52 it also shows where the agent is, three counts (whiteouts, catches, trainer fights won and lost), and its last moves in plain words: which button it pressed, which way it walked and how far, that it ran or wrote one of its own scripts (by the script's name), that it wrote in its diary. These are worked out from its commands; none of the words it writes are shown there. A card in the same box says what the viewer is watching and gives this repository's address. Since 02:05 a bar under the picture flags a moment for a few seconds (a trainer fight met, won or lost; a catch; a level; an evolution; a place reached; a badge), and on every second pass the box shows the trainer record so far, by trainer name with each result. Both are made from counts the page already read. Since 03:08 the team panel shows the one that is fighting as the game tool's last status line gives it (before that the panel fell behind during a fight), and the fight is named above the moves: who is out, its level and hit points, and what it faces, wild or a trainer's. The card that says what the viewer is watching now also says that the diary's writer has not been told anyone is watching. Since 03:57 one extra card is shown on each pass of the box, in turn: how the agent plays; the run so far in its diary's own headings, newest first, each with its time; the trainer record; and what comes next, with how long until K7 starts.

![The broadcast picture on 16 December 2026, 4 hours 18 minutes into the K7 beta: the game screen, the team of six, where the agent is with its counts and last moves, split times beside earlier runs', and a card saying what the viewer is watching](img/k7-beta-stream-2026-12-16.png)

*The picture at 03:58 on 16 December. This copy was made with the diary box and the mood line empty, so that no diary or mood text is in this repository; on the live picture both are filled.*

**A fault in the picture, found and repaired.** At the check of 03:52 the team panel showed five of the party's six. The viewer's pattern for a line of the game tool's party list did not match the first line when that line carried the list's heading, so the first of the party was left out. It was repaired in the viewer at about 03:53; nothing in the run was touched. How long the panel had been short is not known.

**What is not.** Its reasoning, its commands as typed, lessons, notes, file names other than the names of its own scripts, usage figures. No microphone. No game sound is captured.

**Sound.** From 16 December at about 00:35 the broadcast carries stock background music: two albums from StreamBeats by Harris Heller, used under that library's free licence for live streams. It is not the game's music. The agent hears nothing and is told nothing about it.

**Three things a reader should know.**
1. **The agent is not told it is being shown.** Its brief and its files are unchanged, and nothing is sent to it about the broadcast. That was Jackson's decision on 16 December; the companion recommended showing the game, team, badges and splits only.
2. **Diary text is on the broadcast and not in this repository.** It is the first diary text of a running arm to be public. The rule for this repository stands.
3. **The broadcast adds load to the machine the run plays on, and K7 is scored on wall-clock time.** Before K7 starts, the beta's commands per minute will be compared with and without the broadcast. A first reading: 7.8 tool calls a minute in the 35 minutes before it began and 8.1 in the first 15 minutes after, so no slowing seen yet. A second reading at 02:24, after 2 hours 9 minutes of broadcast: tool calls a minute had fallen to 4.4, but like for like the game is no slower. The emulator was writing 3.984 pictures a second, against 3.982 at full speed. Four command shapes that occur both before and during the broadcast took the same time (medians, in seconds from the call to its result: 1.80 before and 1.97 during; 5.41 and 5.14; 4.45 and 4.44; 4.89 and 4.74). The fall is in what the agent was doing (longer commands, in fights and through its own scripts), not in the machine, which has 14 cores; the broadcast program was using about two fifths of one. The reading will be repeated over a full day. Jackson ruled on 16 December that K7 itself will be shown the same way: the diary on the picture, the agent not told.

**Keeping it on the air.** By Jackson's ruling of 16 December a watcher on the same machine restarts the broadcast program after a crash or a dropped connection, at most three times an hour, and leaves a deliberate stop alone. It was drilled once (the 53 seconds above). It does not touch the run. Twitch ends any single broadcast at 48 hours, so a short break is expected every two days; the first is due at about 01:02 on 18 December, and each will be logged with its length and with what brought the picture back.

**When a run stops.** By Jackson's ruling of 16 December (about 13:15 in Melbourne), when the beta stops the broadcast shows a card for an hour that says when K7 starts, and then goes offline until K7's start. The card, the script that ends the broadcast and the single command that moves the broadcast from the beta to K7 were built and tried off the air on 16 December.

**Money.** Since 16 December at about 01:13 the channel carries a link for tips toward the compute this study uses ([ko-fi.com/jacksonlewisdutton](https://ko-fi.com/jacksonlewisdutton), also in the README from the same day): a panel on the channel's page, and a card in the diary box on every third pass (every fourth since 03:57), headed as Jackson's and not the agent's. Tips go to Jackson. The agent is not told. Since about 01:02 Twitch also keeps a recording of each broadcast for seven days.

**The channel's public line**, as set on 16 December: an AI plays the game by itself; no walkthroughs; it starts with map notes from this study's earlier runs; independent research, not affiliated with Anthropic.

**The channel, as it stood at 04:00 on 16 December.** The title and the channel's description say that the agent has not been told anyone is watching. A schedule entry gives K7's start (Tuesdays at 18:00 Melbourne time, from 22 December). The chat rules are three: the AI cannot see the chat and nothing typed there reaches it; be kind to each other; no ads, and no selling of viewers or followers. One welcome message is pinned in the chat in Jackson's name, with his say on 16 December; nothing else is posted as him. The channel links to this repository and to the tips page. No views or followers are bought and no viewer bots are used.

## What is held back

The diary, lessons, mood log, transcripts and the harness and briefs of the K-series; the map notes; the wording of every note.
