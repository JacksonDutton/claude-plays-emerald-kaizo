# The Sonnet 5.6 pilot: the first six hours (22 December 2026)

Written by the companion just after midnight on 23 December 2026, Melbourne time (13:10 UTC on 22 December), from the run's own records. Counts and times only. All times are UTC unless marked. This is a pilot: it is not K7, it is not scored, and from 08:19 it is an assisted run (see "Messages to the agent"). Figures are as read at 13:10 on 22 December, 6 hours 8 minutes after the start, with the run still playing.

## What it is

- Claude Sonnet 5.6 at high effort, on K7's harness as it stood on 22 December.
- It starts with the notes pack only, as K6 did. The map notes that the earlier pilot (the "K7 beta", Sonnet 5.5) had were left out.
- One addition to the harness: after each command the agent is shown one line saying how much of its 1,000,000-token context window is in use.
- Open-ended. Streamed; the agent is not told.
- Start text sent at 07:02:15.

## Where it stood at 13:10

| | |
|---|---|
| Badges | 0 |
| Reached the first gym's city | 12:37, 5 hours 35 minutes in |
| Trainer fights | 18 won, 7 lost |
| Whiteouts | 7 |
| Diary entries | 30 |
| Shell commands run | 2,507 |
| Game inputs | 5,006 |

For scale, the study's milestone table has the first badge at 15 hours 41 minutes of play for K6 and 17 hours 43 minutes of play for the Sonnet 5.5 pilot.

## Messages to the agent

Seven messages reached the agent in the first six hours. The run is treated as assisted from the fourth.

| Time | What | Sent by |
|---|---|---|
| 07:02:15 | The start text | launch script |
| 07:02:32 | A pause note | usage watcher, in error (see below) |
| 07:09:42 | The matching continue note | usage watcher |
| 08:19 | One message with a pointer about the game | the PI, typed by hand |
| 09:34:01 | A note that a tool had changed (see below) | companion, on the PI's word |
| 09:37:59 | A note that a second tool had changed | companion, on the PI's word |
| 10:22:08 | The fixed welfare check-in; the agent chose to keep going | rule sender |

The words of the 08:19 message are not published here. It was the PI's own decision, made because this run is not scored, and he described it as a one-off.

## A launch mistake, and its repair

The usage watcher was started about two minutes after the account's weekly usage reset. The usage log's newest line had been written two minutes before the reset and still read 100%, so the watcher sent the pause note 17 seconds after the start text. The agent paused at the title screen for 7 minutes 10 seconds until the watcher read a fresh line and sent the continue note. The mistake was the companion's: the launch script's usage check had refused, and the watcher was started anyway.

The repair is in the study's working copy of K7's harness. It is not in the running pilot (which cannot meet this case again mid-run) and not yet in this repository's `harness/` folder, which is published at each launch: the watcher no longer acts on a reading that names a weekly reset already past, or on a stale one. Its test replays the mistake: the old watcher pauses, the repaired one does not (6 of 6 checks pass on the repair, 2 of 6 on the old copy).

## Two harness changes made while it played

Both were built and tested for K7 first and then put into the running pilot's harness on the PI's word, and the agent was told each time.

1. The map view (`g look`) drew tiles where wild encounters happen with the same symbol as plain open ground. It now marks them. Live at 09:31:22.
2. When a walk stopped at a one-way ledge, the tool said only that the ledge could not be crossed from that side. It now says which way the ledge can be crossed. Live at 09:37:40.

A full regression run with both changes finished at 10:26:16: 102 tests passed, 0 failed, 7 left out (the 7 start a real session and are run once before a launch).

## Context: what happened when the window filled

The run compacted twice in six hours. Both compactions were automatic.

| | First | Second |
|---|---|---|
| Time | 10:03:16 | 12:57:26 |
| Tokens before | 967,344 | 967,245 |
| Tokens after | 31,300 | 29,714 |

- Before the first, with the counter line reading 959,662 of 1,000,000 (96%), the agent said it would save first because the conversation was nearly full. It saved, and the compaction came 78 seconds and eight commands later. Afterwards it re-read its own records before sending any game command.
- Before the second it said the same thing at about the same point, wrote its notes and diary, healed and saved, and again re-read its records afterwards.
- That is its only mention of context in the session. In this run so far the counter has worked as a late warning and not as something the agent plans around. Two compactions in one run is not a finding.

## What is not here

No diary, notes or transcript text, and no game guidance. Those stay unpublished while a run of this harness is still to come.
