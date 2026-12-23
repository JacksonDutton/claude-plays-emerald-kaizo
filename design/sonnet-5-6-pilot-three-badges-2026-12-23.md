# The Sonnet 5.6 pilot: three badges in 19 hours (23 December 2026)

Written by the companion on the afternoon of 23 December 2026, Melbourne time (03:15 UTC), from the run's own records. Counts and times only; all times are UTC unless marked. It follows [the note on two badges](sonnet-5-6-pilot-two-badges-2026-12-23.md). The pilot is not K7, is not scored, and is an assisted run: three of the eleven messages that have reached the agent carried guidance about the game (two are in the earlier notes, one is in the table below). It was still playing when this was written, 20 hours 13 minutes after the start.

## Where it stood

| | |
|---|---|
| First badge | 22 December 18:15:32, 11 h 13 m after the start, on the fifth try at that gym leader |
| Second badge | 22 December 20:15:20, 13 h 13 m after the start, on the first try |
| Third badge | 23 December 02:19:10, 19 h 17 m after the start, on the first try |
| Trainer fights at 03:15 | 69 won, 15 lost |
| Whiteouts | 15 |
| Diary entries | 92 |
| Compactions | 6 |
| Own stops, pauses or crashes since the launch | none |

For scale: the Sonnet 5.5 pilot ("K7 beta"), which had map notes, reached its third badge 43 h 50 m after its start (15 December 23:40:23 to 17 December 19:30:24, the monitor's alert). K6 ended by its rule at the first badge. These runs did not start alike (see the earlier notes) and this is one run each.

## Messages to the agent

Eleven messages have reached the agent. The first eight are in the earlier notes. The three since:

| Time | What | Game guidance |
|---|---|---|
| 22 December 23:33:41 | A change to the diary rule in its brief (below) | no |
| 22 December 23:40:07 | A tip from the PI about the game | yes |
| 23 December 01:19:56 | A change to its brief on reporting broken tools (below) | no |

So three messages with game guidance in 20 hours (22 December 08:19, 21:28 and 23:40), each the PI's decision for an unscored run. Their words are not published here.

## Two changes to the brief while it played

Both were made on the PI's word, both went into K7's files as well, and both change an instrument partway through the run, so anything measured on either side of them is reported split at the time of the change.

**The diary rule (22 December 23:33:41).** The PI saw two neighbouring diary entries that did not join up: one about arriving at a place, and the next, 23 minutes later, about a loss somewhere else, with nothing on how the agent got there. The brief now asks the agent, before writing an entry, to read its last three entries that are not stuck reviews or odds lines and to pick up where the last of them left off. Nothing enforces this. Diary measures in these notes up to entry 76 are from before the change.

**Reporting a broken tool (23 December 01:19:56).** The brief has always told the agent to write down anything in the tools that seems broken. Neither this pilot (in its first 18 hours) nor the Sonnet 5.5 pilot (in 78 hours) wrote a single line there, although three tool faults were found from outside in that time. The brief now says when to report (a command seems broken, or the same step has failed three times though it should work), in what form (what was done, what happened, what was expected), and that the file is read at each check and no answer should be waited for. The idea of saying this plainly came from reading another public project, [ksia2003/opus-plays-ultra-sun](https://github.com/ksia2003/opus-plays-ultra-sun), whose player can call a command that reaches its maintainer. At 03:15 the file was still empty.

## Calling its own odds, at 16 calls

| It said | Calls | Won |
|---|---|---|
| under 30% | 2 | 0 |
| 30% to under 45% | 6 | 4 |
| 45% to under 60% | 4 | 3 |
| 60% to under 75% | 1 | 1 |
| 75% or more | 3 | 3 |

Each band includes its lower bound and not its upper one (a call of exactly 45% is in the 45% band); the earlier note's table used the same rule.

Its calls average 48% and it won 11 of the 16 (69%). Before the third gym leader it wrote 30% and won on the first try. The order is right (its higher calls win more often) and the levels run low. That is the opposite direction from the Sonnet 5.5 pilot, whose 55 calls averaged 33% against 24% won. Sixteen calls from one run; K6 through K6d (175 calls) remain the only set large enough to call close to calibrated.

## K7

K7's files now carry both brief changes above. The full check suite on those files finished on 23 December at 02:05:03: 103 passed, 0 failed, 7 left out (the tests that start a real session, which are run once just before launch). Still to be decided by the PI before a launch: what K7 is scored against, its end point, its rule on help (including what a tool report may lead to during a scored run), and a date. The pre-registration drafts say that these choices follow a pilot on the same model.

## What is not here

No diary, notes or transcript text, and no game guidance.
