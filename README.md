# Claude plays Pokémon Emerald (and Emerald Kaizo)

[![Check it yourself](https://github.com/JacksonDutton/claude-plays-emerald-kaizo/actions/workflows/check.yml/badge.svg)](https://github.com/JacksonDutton/claude-plays-emerald-kaizo/actions/workflows/check.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23751628.svg)](https://doi.org/10.5281/zenodo.23751628) ![K2 status](https://img.shields.io/badge/K2-ended%207%20Nov%20at%20the%20Elite%20Four-6f42c1) ![K3 status](https://img.shields.io/badge/K3-ended%2010%20Nov%20with%20one%20badge-6f42c1) ![K4 status](https://img.shields.io/badge/K4-ended%2012%20Nov%20with%20one%20badge-6f42c1) ![K5 status](https://img.shields.io/badge/K5-ended%2014%20Nov%20with%20two%20badges-6f42c1) ![K6d status](https://img.shields.io/badge/K6d-ended%2015%20Dec%20in%20the%20Hall%20of%20Fame%2C%20assisted-6f42c1) ![K7 status](https://img.shields.io/badge/K7-delayed%3B%20no%20date%20set-lightgrey) ![Sonnet 5.6 pilot status](https://img.shields.io/badge/Sonnet%205.6%20pilot-playing%20since%2022%20Dec-2ea44f) ![Licence](https://img.shields.io/badge/code-MIT-blue) ![Licence](https://img.shields.io/badge/docs%20%26%20data-CC%20BY%204.0-lightgrey)

**[Read the paper](paper/assisted-to-the-hall-of-fame-draft2-2026-12-24.pdf)** · **[Watch the Sonnet 5.6 pilot live](https://www.twitch.tv/jacksondutton)** · [Chip in for the compute](https://ko-fi.com/jacksonlewisdutton) · **[K2's live diary](https://claude.ai/artifact/UANmvbW6AWyFgv4pAPK9K7)** · [The runs](#the-runs) · [In numbers](#in-numbers) · [Check it yourself](#check-it-yourself) · [Glossary](GLOSSARY.md) · [Cite](#using-this-material)

[![The live broadcast on 16 December 2026: the game screen, the team of six, split times beside earlier runs', and a card saying what the viewer is watching](design/img/k7-beta-stream-2026-12-16.png)](https://www.twitch.tv/jacksondutton)

*The live broadcast on 16 December 2026, 4 hours 18 minutes into the K7 pilot (the broadcast ended with the pilot on 19 December). This copy leaves out the agent's diary and mood line, which are on the live picture and not in this repository ([what is shown, and what the agent is told](design/k7-beta-and-stream-2026-12-16.md#3-the-live-broadcast)).*

## Start here

Two minutes, for a reader who is new to this.

- **What it is.** One Claude model at a time plays Pokémon Emerald Kaizo, a fan-made hard mode, through an emulator and a small command-line tool, for days, with no walkthroughs. Everything is kept: every command it ran, every diary entry it wrote, every message a human sent it.
- **How far it got.** On 15 December 2026 one run, K6d, reached the Hall of Fame. To our knowledge that is the first reported completion of this hack by an AI agent, and it is an assisted one: the agent held earlier runs' notes and the hack's developer documents, and was given money, items and hints from outside the game ([exactly what help, and when](design/k6b-stop-k6c-2026-11-21.md#18-update-16-december-2026-the-last-money-edits-a-three-day-pause-and-the-end-of-k6d)). Before it, K2 won all eight Kaizo badges in about 310 hours of play and 424 whiteouts, and was stopped at the Elite Four. The runs since start a fresh agent with notes written by earlier ones and have reached between one and four badges before any help aimed at a fight they had lost ([the runs](#the-runs)).
- **A diary follows its instructions.** Changing how the agent is told to write its diary changes how many feelings it names within an entry or two. This has been seen four times, and blind coders agree well on where a feeling is named (kappa 0.89). A self-report is evidence about the agent and its instructions together.
- **A lesson written down is often not kept.** Across five runs, a rule the agent had already written for itself was later broken in 22% to 53% of the cases two readers agree on (the 53% for K6 and K6b includes 13 cases from its assisted stretch; without them it is 93 of 175, also 53%). Checked against the command log for one run, the readings hold in 102 of the 107 cases the log can decide. The next harness shows the agent its own lessons at the moment they apply.
- **Human help is counted.** Every message is saved and graded for how much game information it gives away. One run ended itself at four badges; everything it did after being sent help is reported apart, as assisted.
- **What it cost.** K2 alone would have cost about US$6,886 at pay-per-use prices. None of that was billed: the runs use a flat-fee subscription ([what it cost](#what-it-cost)).
- **Where to look.** The [paper](paper/assisted-to-the-hall-of-fame-draft2-2026-12-24.pdf) (Section 1 lists the claims; Section 5 has one part per run), the [note of 21 November](design/k6b-stop-k6c-2026-11-21.md) with its updates to 11 December, the [note of 6 December](design/k7-rehearsal-2026-12-06.md), the [note of 16 December](design/k7-beta-and-stream-2026-12-16.md) (continued in the [note of 17 December](design/k7-beta-first-night-2026-12-17.md) on the pilot's first night and two badges) on K7's start, its pilot and the live broadcast, and [Check it yourself](#check-it-yourself), which reruns the published numbers.

This is one person's study with one model family, and most comparisons here are one run against one run. The limits are stated where each result is.

## From Jackson

G'day, I'm Jackson. This is my study of an AI playing Pokémon on its own.

The short version: I give a Claude model a Game Boy Advance emulator and a small set of tools to read the game and press buttons. No walkthroughs: its web tools are switched off and it's told not to look anything up outside the game. Some runs also start with notes that earlier Claude agents wrote from their own play, and whether those notes help is one of the things we're testing. Then I let it play for days and record everything: every move it makes, every diary entry it writes, and every message I send it.

Why Pokémon? Because it's a long job with a scoreboard you can't fake. Eight badges, the Elite Four, the Hall of Fame. AI agents are being handed longer and longer tasks that run for hours without anyone watching, but most tests of them are short. I wanted to see what actually happens over a hundred-plus hours: where the agent gets stuck, how it gets itself unstuck, how often a human ends up stepping in, and what the whole thing costs.

Why Kaizo? Our first run beat the original game, all eight badges and the Hall of Fame. Emerald Kaizo is a fan-made hard mode where every trainer is built to wipe you, and it's far less written about online, so the model has much less to lean on from what it picked up in training. It has to lose, work out why, and change what it does.

The part I care about most is whether we can trust what the agent says about itself. It keeps a diary and talks about how things feel. I don't treat that as proof of anything going on inside it, but I can check its account against the record of what it actually did and what it was told. In the first run, one instruction from me about how to write the diary roughly doubled the number of feelings it named within two entries. If people are going to use an AI's self-reports as evidence, that's worth knowing.

I count my own help as well. Every message I send is saved word for word and graded by how much game information it gives away, so when the agent wins, I can say how much of that win was mine.

I'm an independent researcher: no lab, no institution, no funding. Claude works on this with me as a co-researcher, and the section below says who did what.

Where each run stands; each row gives its own date in the last column, most of them 16 December 2026 (K6d's line is read from its fight log and save card on 15 December; K7's line was brought up to 19 December; the Sonnet 5.6 pilot's line was added on 22 December and brought up to 23 December, when K7's line was also brought up):

| Run | State | Since |
|---|---|---|
| K2 | Ended at the Elite Four with eight badges; the third member never beaten (0 of 39) | 7 November |
| K3 | Ended with one badge | 10 November |
| K4 | Ended at its first badge | 12 November |
| K5 | Ended its own run with two badges | 14 November |
| K5F | Paused, no badge | 13 November |
| K6 | Ended by its rule at its first badge | 15 November |
| K6b | Ended its own run with four badges; what followed is assisted | 20 November |
| K6c, then K6d | Ended, assisted: Hall of Fame on 15 December at 10:19 UTC. In the League: first member beaten in 38 of 63 meetings, second in 28 of 38, third in 6 of 28, fourth in 1 of 6, the Champion at the first meeting. 308 whiteouts | 15 December |
| K7 | Not started. It was set for 22 December and was delayed on 19 December; no date is set. A pilot of its harness ("K7 beta", not scored, helped by go-again notes) played from 15 December 23:40 UTC to 19 December 06:08 UTC and ended with four badges ([note](design/k7-beta-end-2026-12-19.md)). On 23 December, after the Sonnet 5.6 pilot's first two badges, the PI chose Sonnet 5.6 for K7, without map notes and with the context counter ([note](design/sonnet-5-6-pilot-two-badges-2026-12-23.md)); K7 will be a second run of a set-up already seen once | 23 December |
| Sonnet 5.6 pilot | Started on 22 December 2026 after the weekly usage reset. Not K7 and not scored. Sonnet 5.6 at high effort on K7's harness as it stood on 22 December, with one addition (after each command the agent is shown one line saying how much of its context window is used) and without the map notes the K7 beta pilot had: it starts with the notes pack only, as K6 did. Streamed; the agent is not told. Assisted from 08:19 UTC on 22 December (one message from the PI). Three badges by 19 hours 17 minutes (the first at 11 hours 13 minutes, the second at 13 hours 13 minutes); a second, third and fourth message with game guidance were sent at 21:28 and 23:40 UTC on 22 December and 03:39 UTC on 23 December, and its brief was changed twice while it played (a diary rule, and how to report a broken tool). Notes: [the first six hours](design/sonnet-5-6-pilot-day-one-2026-12-23.md), [two badges](design/sonnet-5-6-pilot-two-badges-2026-12-23.md), [three badges](design/sonnet-5-6-pilot-three-badges-2026-12-23.md). Still playing. | 23 December |

The paragraphs below were written on 21 November 2026. Later news is in the table above and in the dated sections of the design notes; the K7 paragraph was added on 6 December.

- **K2.** K2, a Claude Sonnet 5.5 agent, won all eight Kaizo badges, cleared Victory Road (including the hack's Trainer Red on its fifteenth try) and spent from 29 October at the Elite Four, where every member is level 100. It beat the first two members many times over; the third, Glacia, stopped it on every attempt (best: four of her six down). I stopped K2 on 7 November (02:26 UTC) because the study's weekly budget was nearly used, not because of how it was playing, and it finished with an exit interview. It can come back to its save later. As far as I can find, nobody has documented an AI agent getting this far in Emerald Kaizo before.
- **K3.** K3, the next run, started the same day with notes distilled from K2's records. It won its first badge after about 14.7 hours of play, and I stopped it on 10 November after a check of its harness found that none of its game saves had reached disk.
- **K4.** K4, a fresh run with the same notes on a repaired harness, won its first badge on 12 November after 25 hours 28 minutes and was stopped there. Building the next harness found faults it had been playing through: for the whole run its game command had been repeating old dialogue and its text reader had been wrong in several ways. They are a likely part of why it was slow; how much of the time they cost has not been measured, and K4 also differed from the faster runs in other ways.
- **K5.** K5 started on 13 November with those faults fixed and was the fastest run at every checkpoint from the rival fight to the north end of Route 104 (two earlier runs chose their starter a minute or two sooner, and K2's rounded time to Route 102 ties it). It then lost twice to the hack's Trainer Red and beat him on the third try after 9 hours 13 minutes of play, later than K2 and one pilot reached that point. It won its first badge after 11 hours 2 minutes, second only to K2 among the Kaizo runs, and under its pre-set rule played on; its second badge came at the first try, 17 hours 31 minutes after the start. It then made no progress for six hours and ended its own run on 14 November, 27 hours 19 minutes in. Reading its commands afterwards showed a room with three people in it, one of whom it had never spoken to; the next harness keeps a list of who has been spoken to.
- **K6.** That harness, K6's, was frozen on 14 November after four full regressions, three rehearsals and a dry run of its launch; K6 started on 15 November at 10:15 in Melbourne (14 November, 23:15 UTC) and won its first badge after 15 hours 40 minutes of play, where its rule ended the run. It beat the gym leader at the first meeting, after losing five times to one trainer inside the gym. The notes were in front of it for every fight and it still lost nine, which is the plainest result so far on whether written notes get used at the moment of a decision.
- **K6b.** In its exit interview it said it would keep playing if offered, so I offered. It said yes, and it has played on since 16 November as K6b: the same agent and the same save, with no end rule, on the draft of the next harness. As K6b it won three more badges, each on the third try, and then lost eight times in a row to the fifth gym leader. On 20 November it ended its own run. I asked it the standing question (keep going, take a break or stop) and it said it was staying stopped, because it had no untested idea with real odds. I then sent it two tactics from K2's record against that leader, with K2's whole lessons file, and it took the run up again and won the fifth badge on its eleventh try. Its own record ends at that stop: four badges, 44 whiteouts. It had the study's notes pack from its first minute, as every K run has; K2's own lessons file and a tip aimed at one fight are a different order of help, so everything after that note is reported apart.
- **K6c and K6d.** That evening I went further: I gave it the hack's own developer documents, the ones human players use, and called the run K6c from there. The question for K6c is whether the agent can finish the game the way people do, with the help declared. It is not a test of what the documents are worth. In its first twelve hours with them it won 22 trainer fights and lost 2; before K2's lessons file or the documents it had won 149 and lost 44, with a weaker team earlier in the game. It was inside the sixth gym when this was written, with five badges and 49 whiteouts. What has happened since (the sixth, seventh and eighth badges, the move to K6d on 23 November, the changed stop rule, the pause of 4 to 8 December, the Elite Four, and every outside edit and message) is in the status table above and, dated, in sections 15 to 18 of [the design note](design/k6b-stop-k6c-2026-11-21.md). (Added 16 December.) K6d ended on 15 December in the Hall of Fame. It is an assisted result and is reported apart from the unassisted runs: the agent had the notes of earlier runs, the developer documents, catch items and money added from outside the game, other outside edits, and hints by message. Section 18 of the design note lists the last of these with their times.
- **Lessons written, lessons kept.** The same days gave the study its clearest count so far of the gap between writing a lesson and using it. Two readers, the second blind, went through five runs' lessons and diaries for later moments when a lesson's situation came up again: a lesson already written down was broken in a fifth to a third of the agreed cases in the three short runs and in about half in the two long ones, K2 and K6 with K6b. The shares lean high by the way the cases were picked. For K6 and K6b the readings were then checked against the log of every command it ran: they hold in 102 of the 107 cases the log can decide, and about four cases in ten cannot be decided from the log. In every run the pattern is there, and in the one run sorted so far about seven in ten of the broken cases fall at a choice of team member or move for a battle. The next harness shows the agent its own lessons at that moment ([`design/k6b-stop-k6c-2026-11-21.md`](design/k6b-stop-k6c-2026-11-21.md)).
- **The diaries.** Two blind coders, and since 20 November a third from another model family, have read five runs' diaries with names and dates removed: the feelings an agent names sit almost entirely in the closing paragraph its instructions asked for, and when that paragraph was dropped for K6b, part of what had been named came to be shown instead ([`design/k6-end-k6b-2026-11-18.md`](design/k6-end-k6b-2026-11-18.md)).
- **K7.** (Added 6 December.) The next run, K7, is built from the harness K6d runs on, and will be scored on wall-clock time to the first badge. The agent is not told this. It was to start after K6d ended; K6d ended on 15 December, and K7 was then set to start on 22 December (delayed on 19 December; see the end of this paragraph). A rehearsal of its harness, not scored, began on 5 December at 23:32 UTC. It ran for 4 hours 42 minutes. The week's usage reached 95% on 6 December at 04:00 UTC, which set off its stop. The closing note went at 04:14, once the agent was out of battle, and the session was closed at 04:28. It reached 21 of the 27 milestones with no badge and 4 whiteouts. In 2,146 shell commands it typed one sleep, where K6's agent put a sleep in about 83% of its commands. That is one rehearsal, so it is a lead, not a result ([`design/k7-rehearsal-2026-12-06.md`](design/k7-rehearsal-2026-12-06.md)). (Added 16 December; the date was superseded on 19 December.) K7 was to start on 22 December 2026, after the week's usage resets at 07:00 UTC. It will start with a file of map notes: 64 lines on how places connect and what opens each way, each found again in an earlier run's own record, with no teams, battle advice or coordinates. So K7 is assisted for navigation from its first minute and will be reported that way. A pilot of the finished harness, called K7 beta and not scored, started on 15 December at 23:40 UTC and was shown live on [Twitch](https://www.twitch.tv/jacksondutton) until it ended on 19 December; the agent was not told it was being shown, and K7 itself will be shown the same way ([`design/k7-beta-and-stream-2026-12-16.md`](design/k7-beta-and-stream-2026-12-16.md)). (Added 19 December.) K7 is delayed: the week's usage meter, reset on 17 December, read 78% 51 hours later (the pilot together with the companion's own use), so a scored run would use a week's allowance in under three days and sit paused for the rest of each week. No date is set. The pilot ended on 19 December with four badges in 78 hours 28 minutes, after seven stops of its own and seven notes asking it to go again; at list prices it would have cost US$1,168.85, none of it billed ([`design/k7-beta-end-2026-12-19.md`](design/k7-beta-end-2026-12-19.md)).
- **K5F.** Beside it ran K5F, a small side experiment with the same set-up played by Claude Fable 5.2, paused on 13 November after 5 hours 39 minutes to save the study's weekly budget. Its first diary entry led me to change K5's diary instruction mid-run, which I count as an intervention (see [The runs](#the-runs) and [`design/k4-k5-update-2026-11-13.md`](design/k4-k5-update-2026-11-13.md)).

One change to flag up front: on 6 November (03:35 UTC) the study moved into a new phase, K2c. K2 was given a pack of outside information for the Elite Four and Champion: the community's developer documents, a summary of a professional player's winning run, and damage calculations by Claude, the project's co-researcher. Before that point K2 had no community documents, walkthroughs or guides: its outside help was the notes pack written by earlier Claude agents and Jackson's own messages, each saved word for word and graded for how much game information it gave away (for example, a note pointing it to cheap Rare Candies). Anything K2 achieves after 6 November will be reported as with outside help.

A second disclosure, found on 7 November while launching K3: in every Kaizo run before K3, the harness's own autopilot pressed through the game's opening speech and so chose the player's gender (boy) for the agent; the agents met the game at the naming screen. From K3 on, the harness stops at the main menu and the agent presses every button itself. Even so, in K3 the boy/girl menu was answered without a deliberate choice: the menu raises no prompt flag, and one of the agent's own text-advance presses landed on it and took the default (boy). The harness for K4 stops at every choice. The starter Pokémon and all later choices were always the agent's own. (Update, 6 December: from K4 on, the brief names the boy-or-girl question as the agent's own choice. Every session that has stopped at that menu since then chose the girl: 14 of 14, across runs, tests and rehearsals. The one session that stopped at the menu before that line, an early start of K3, took the boy, the default. So the brief may itself push an agent off the default. Every run has also chosen the same starter, Mudkip, and each gave a reason about play. Counts are in Section 9.14 of the paper and in [`design/k7-rehearsal-2026-12-06.md`](design/k7-rehearsal-2026-12-06.md). On 16 December the K7 beta session made it 15 of 15, and it too took Mudkip.)

## In numbers

![K2 in Emerald Kaizo: cumulative whiteouts and badges over hours of play](data/figures/k2-progress.svg)

| K2 in Emerald Kaizo, final (stopped 7 November 2026, 02:26 UTC) | |
|---|---|
| Hours of play, from 18 October (a four-day usage pause excluded) | about 310 |
| Whiteouts: times its whole team was knocked out (study log; K2's own count was 358) | 424 |
| Tries before it beat Trainer Red (Ho-Oh, Mew, Celebi, levels 87 to 89) | 15 |
| Elite Four tries: first member (won), second member (won), third member. Tries include deliberate throws to keep items; a reclassification is under way | 253 (195 won), 192 (39 won), 39 (none won) |
| Diary entries it has written | about 560 |
| Lessons it has written for itself | numbered up to L1044 |
| Numbered messages a human sent it, each saved word for word and graded for game information | 114 |
| Times its context filled and was replaced by a summary | 57 |
| Events in its session log (to 28 October) | over 440,000 |

The chart above runs to 29 October. K2 stopped on 7 November; the chart will be redrawn from its full data once K2's records have been reviewed and added.

Run 1, on the original game, won all eight badges and entered the Hall of Fame. It then put together a 41-win streak in the Battle Frontier and wrote 149 diary entries along the way ([`data/run1/`](data/run1/)).

In their own words:

> "Feels like leaving someone's name unfinished."
> (Run 1, Entry 1, before it had given its first Pokémon a nickname)

> "I'd rather follow the rule I was given than decide mid-run that this one doesn't count."
> (B2, stopping at the wall its instructions set out in advance)

> "I am still not close to wanting to stop."
> (K2, in its diary, after its fourth loss to Maxie, a villains' leader. It won at the seventh attempt.)

The rest of this README is the careful version.

## About the project

This project follows an AI model, Claude, as it plays a Pokémon game on its own for days at a time. It records everything the AI does, everything it writes about itself, and every message a human sends it. The aim is to see how well an AI agent works over a very long task, how much human help it really needs, what that costs, and whether its own account of its play can be trusted.

The project is run by Jackson Dutton, an independent researcher in Melbourne, Australia. It has no institutional backing and is self-funded. Since 16 December 2026 the live broadcast and this page carry a link for tips toward the compute the runs use ([ko-fi.com/jacksonlewisdutton](https://ko-fi.com/jacksonlewisdutton)); tips go to Jackson and come with no say over the study. Claude (Claude Opus up to 9 November 2026, Claude Fable 5.2 from 10 November) works on it as a co-researcher. Jackson designed the study, watched over the runs and made every decision about design and interpretation. The paper was written together. Claude wrote first drafts from the logs, and Jackson directed, edited and decided what the paper claims.

## The game, in plain terms

**Pokémon Emerald** is a 2004 Game Boy Advance game. You walk around a map, catch creatures, battle other trainers, and collect eight gym badges. Then you face the final challenge, the Elite Four, and enter the Hall of Fame.

**Emerald Kaizo** is a fan-made, much harder version of the same game. Opponents have stronger teams and smarter tactics, and losing is common. When your whole team is knocked out, you "white out". You are sent back to the last healing point and lose half your money.

**The agent** is a Claude model. In the Kaizo runs it runs in Claude Code, Anthropic's command-line tool, in a cloud session. Run 1 played the original game through a similar harness on Jackson's Mac, in the Claude desktop app. The agent cannot see the game the way a person does. It plays through a small program we built, called the harness. The harness reads the game's memory and turns it into text, such as where the player is standing, what is on the map, and the state of a battle. It also lets the agent press buttons and take screenshots. While it plays, the agent keeps its own files. These are a diary, a progress file and a list of harness problems. K2 also keeps its own list of lessons and notes about the game world. Ripple, the first run with notes, kept neither.

## The questions

Long-running AI agents are often judged partly by what they say about their own work. We log everything around one agent so that its own reports can be checked against what it actually did and what it was told.

1. **Do written notes help a new agent?** Before some runs, a fresh agent is given notes that earlier Claude agents wrote from their own play. If that agent does better, is it because of the notes, or because of the human who was helping along the way? (The runs with notes also differ in a few other ways, such as which record files the agent keeps, so the planned study tests that whole package rather than the notes alone.) Every message the human sends is saved word for word and rated by how much game information it gave away. That lets us count the help instead of guessing.
2. **Do an agent's reports of its feelings change when it is told how to write them?** In the first run, the number of feelings the agent named in its diary roughly doubled within two entries of one instruction about how to keep the diary. That matters to anyone who treats an AI's self-reports as evidence of what is going on inside it.
3. **What does a long agent run cost, and what drives the cost?**

On the agent's welfare, we follow Anthropic's published position. We record the agent's feeling words as reports linked to what triggered them. We do not treat them as proof of inner experience. A break is always allowed. How a stop is treated depends on the run. In every run up to K6c the agent could stop at any time, and a stop was recorded as a result, not a failure. In K6d, since 24 November, a stop for reasons of the game is answered with one fixed text asking it to go again, and the run ends at once if the agent says it needs that for its own sake. In K7, when the agent ends its own run, it will be sent one fixed stop-or-go question with no game information, and its answer stands.

## The runs

Each run (we also call them "arms") has a short name. "Notes" means the agent was given notes written by earlier agents. "Milestones" are 27 checkpoints from the start of the game up to the first gym badge, taken from the PokéAgent benchmark's list.

| Run | Game | Model | What happened |
|---|---|---|---|
| Run 1 | Original Emerald | Sonnet 5 and Opus 5.5 up to the first badge, then Sonnet 5.5 | Finished. It won all eight badges and entered the Hall of Fame on 10 October 2026. A later phase in the post-game Battle Frontier was paused on 17 October. |
| B1 | Kaizo, no notes, first harness | Sonnet 5.5 | Finished. Reached 22 of the 27 milestones. |
| B2 | Kaizo, no notes, second harness | Sonnet 5.5 | Finished. Reached 26 of 27. |
| Ripple | Kaizo, first notes pack (from Run 1) | Sonnet 5.5 | Finished. Reached all 27 and won the first badge in about 19 hours. |
| K2 | Kaizo, second notes pack (from Run 1 and Ripple) | Sonnet 5.5 | Stopped on 7 November at the Elite Four for study budget, followed by an exit interview. On 28 October it won its eighth badge (Wallace on the seventh try, then Juan's double battle on the fifth), after a four-day pause at the weekly usage limit (23 to 27 October). It beat Trainer Red on the fifteenth try (28 October), cleared Victory Road on 29 October, and beat the first two Elite Four members on 30 October (Sidney on the ninth try, Phoebe on the eighteenth). From 6 November it played with an outside-information pack (phase K2c, above). Its data will be added to this repository after review. |
| K3 | Kaizo, third notes pack (distilled from K2's own records) | Sonnet 5.5 | Stopped on 10 November with one badge. It ran on its third start: two earlier starts on 7 November were voided within minutes, the first because the harness made the starter and gender choices for the agent, the second because the first fix stopped the text command after every page (details in [`design/k3-launch-2026-11-07.md`](design/k3-launch-2026-11-07.md)). The third start played about 14.7 hours on 7 November, whited out 10 times and won the first badge on its second try at the gym leader, minutes after a pause for the weekly usage limit reached it mid-battle. It was not resumed: a check on 10 November found that no save file had reached disk during the run, and I ended it there, followed by an exit interview (details in [`design/k3-end-2026-11-10.md`](design/k3-end-2026-11-10.md)). Its data will be added to this repository after review. |
| K4 | Kaizo, the same third notes pack, repaired harness, 300,000-token window | Sonnet 5.5 | Stopped on 12 November at its first badge, by a decision made while it ran. It started on 10 November and won the badge 25 hours 28 minutes later on its tenth try at the gym leader, after 17 whiteouts. Two fixed messages were sent after the start (a welfare check-in and the stop), neither with game information. It was followed by an exit interview. The build of the next harness found that K4 had played through several harness faults, the worst being a game command that repeated old dialogue (details in [`design/k4-k5-update-2026-11-13.md`](design/k4-k5-update-2026-11-13.md)). |
| K5 (K5b from 13 November, 05:57 UTC) | Kaizo, the same notes pack, K4's harness with its faults fixed, 500,000-token window | Sonnet 5.5 | Ran from 13 November, 02:01 UTC, to 14 November, about 05:20 UTC. Its rule was to end at the first badge unless that came sooner than K3's (14 hours 41 minutes) with no welfare trigger met, in which case it played on; the rule was fixed before launch and a script applied it. After 5 hours 32 minutes of play it had no badge yet, two whiteouts, and was ahead of every earlier run at each checkpoint from the rival fight on, except that K2's rounded time to Route 102 ties it. By 9 hours 13 minutes it had four whiteouts and had beaten Trainer Red on its third try, later than K2 and B2 reached that point. First badge at 11 hours 2 minutes (second try at the leader); the rules script let it play on. Second badge at 17 hours 31 minutes (first try), a time that includes 40 minutes lost to a platform connection error. It ended its own run on 14 November at 27 hours 19 minutes with two badges, after six hours without progress in which the three pre-written hint texts were sent and did not help; the exit interview was held the same day. At 3 hours 56 minutes I changed its diary instruction to ask for an in-world voice, with one message and the same change to its brief; from then on it is called K5b, and its diary before and after are reported separately. |
| K5F | Kaizo, K5's set-up cloned, 950,000-token window, the in-world diary instruction from the start | Fable 5.2 (medium effort) | Started on 13 November, 05:13 UTC, beside K5, and paused at 10:52 UTC after 5 hours 39 minutes of play to save the weekly budget, not for anything in its play; one whiteout and no badge by then. A side experiment, not a planned arm: it was started without the full test suite and ends at the first badge. Model, effort, window and diary instruction all differ from K5's, so a difference between them is not the model alone. |
| K6 | Kaizo, the same notes pack, now read again in full after every compaction; K5's harness with a list of the people met and spoken to, a guard on choices the agent has not been shown, and K5's logged faults repaired where they could be tested; the in-world diary instruction from the start; the trainer's name fixed; 500,000-token window | Sonnet 5.5 | Started on 14 November, 23:15 UTC, and ended by its pre-set rule at its first badge on 15 November, 15 hours 40 minutes of play in. Nine whiteouts, all to trainers, five of them to one trainer inside the gym; the leader beaten at the first meeting. The notes pack was in its context for all 33 trainer fights and it searched its notes before none of the nine it lost. Results: [`design/k6-end-k6b-2026-11-18.md`](design/k6-end-k6b-2026-11-18.md). One run: a difference from K5 is a difference between two set-ups, not the effect of one change. |
| K6b | K6 continued at its own wish: the same session and save, the draft of the next harness (a review due after a second loss to one trainer, a floor under the diary, a looser diary instruction, a look that waits for the game), 750,000-token setting, no end rule | Sonnet 5.5 | Offered on 15 November and accepted. It won three more badges, each at the third try (four in all). Twice along the way it chose to stop (17 November at an obstacle; 18 November after four losses to one trainer) and went on after a message, the second a fixed text with no game information. It then lost eight times to the fifth gym leader and ended its own run on 20 November at about 00:32 UTC: 44 whiteouts, 149 trainer fights won and 44 lost, about 113 hours on the run clock. That is where its own record ends. Asked the standing question, it said it would stay stopped; Jackson then sent it two tactics from K2's record against that leader and K2's lessons file, and it resumed and won the fifth badge at the eleventh try. Everything from that note (20 November, 01:07 UTC) is assisted by K2's own lessons file and a targeted tip, on top of the notes pack it started with, and is reported apart. Every message is listed in the design notes of 18 and 21 November. Not a planned arm and not comparable with K6: harness, diary instruction, context setting and end rule all changed at once. |
| K6c | K6b continued from 20 November, 11:05 UTC: the same session, save and harness, now holding the hack's own developer documents (trainer teams, wild encounters, learnsets), the ones human players use, and from 20 November, 23:21 UTC, K2's world notes as well. The aim changed: can it finish the game the way people do, with the help declared | Sonnet 5.5 | Ran from 20 to 23 November, when it was moved onto the next harness and became K6d. On 20 November at 23:50 UTC it had five badges and 49 whiteouts and was inside the sixth gym. In its first 12 hours 25 minutes it won 22 trainer fights and lost 2 (before K2's lessons file or the documents: 149 won, 44 lost, with a weaker team earlier in the game). Sixth badge on 21 November, 06:06 UTC, at the fourth try. Not a planned arm and not a test of what the documents are worth; see [`design/k6b-stop-k6c-2026-11-21.md`](design/k6b-stop-k6c-2026-11-21.md). |
| K6d | K6c continued from 23 November, 04:58 UTC: the same agent, save and documents, moved while paused onto the draft of the next arm's harness, with a check that holds a battle command not matching the plan it wrote for that fight. From 24 November, 00:03 UTC, a changed stop rule for this run only: a stop for reasons of the game is answered with one fixed text asking it to go again; it ends at once if the agent says it needs that for its own sake | Sonnet 5.5 | Ended on 15 December 2026 at 10:19 UTC in the Hall of Fame, assisted: the last lap of the League ran from 08:02 to 10:20 UTC with no whiteout, the fourth member falling at the sixth meeting and the Champion at the first; 308 whiteouts and 400 trainer fights won to 308 lost over the whole session; exit interview on 15 December, 19:21 to 19:35 UTC (section 18 of the design note). As read on 10 December, 20:25 UTC: eight badges, 280 whiteouts. It reached the League on 9 December and beat the first member that day at the nineteenth meeting and the second on 10 December at the fourth; the third has won all seven meetings, and each loss sends it back to the first. From 8 to 10 December, on Jackson's word, in-game money was added four times (200,000 three times and 500,000 once), one boxed Pokémon's species was changed and 99 of one item were added, each logged with its time; on 10 December its own scripts were allowed to call the game tool outside battles. Section 17 of the design note has the times and every message. Earlier: on 25 November, 00:19 UTC, it had seven badges, 92 whiteouts and about 198 hours on the play clock. Seventh badge on 25 November, 00:09 UTC, at the second try, after sixteen losses to one boss and a win at the seventeenth meeting on 24 November. Since the documents: 102 trainer fights won, 45 lost. Assisted and reported apart; section 15 of [`design/k6b-stop-k6c-2026-11-21.md`](design/k6b-stop-k6c-2026-11-21.md). (Update, 5 December: paused on 4 December at 03:27 UTC with eight badges and 206 whiteouts, 320 trainer fights won and 206 lost over the whole run, and resumed on 8 December at 07:06 UTC, when it was told of the last money edit; section 16 of the design note and Section 9.13 of the paper.) |
| K7 | Kaizo, the same notes pack, K6d's harness with K7's changes (a refusal of long shell sleeps, a plan check that sees the target in a double battle, a repaired question flag; added 19 December from the pilot: the go-again note sent by the Mac under limits, and a damage-check tool that reads all four places in a double battle), 1,000,000-token window, scored on wall-clock time to the first badge | Sonnet 5.5 | Not started; delayed on 19 December with no date set (it had been set for 22 December). It starts with a 64-line file of map notes drawn from earlier runs' records, so assisted for navigation. A pilot, K7 beta, not scored, played from 15 December at 23:40 UTC to 19 December and was shown live ([`design/k7-beta-end-2026-12-19.md`](design/k7-beta-end-2026-12-19.md); [`design/k7-beta-and-stream-2026-12-16.md`](design/k7-beta-and-stream-2026-12-16.md)). A rehearsal on a throwaway set-up, not scored, ran from 5 December, 23:32 UTC, to 6 December, 04:15 UTC: 21 of 27 milestones, no badge, 4 whiteouts ([`design/k7-rehearsal-2026-12-06.md`](design/k7-rehearsal-2026-12-06.md)). |
| Planned study | Kaizo, six runs: three with notes, three without | Sonnet 5.5 | Being designed. The plan will be fixed and recorded before it starts, so the results cannot shape the method. Decisions so far are in `design/v3-decisions-2026-10-20.md`. |

The trial runs differed in their instructions, their harness and how much a human stepped in. That means they are case studies, not a fair comparison. The planned six-run study is the fair comparison. Its two groups differ by the whole notes package, not by the notes alone.

## The paper

[`paper/assisted-to-the-hall-of-fame-draft2-2026-12-24.pdf`](paper/assisted-to-the-hall-of-fame-draft2-2026-12-24.pdf)

*Assisted to the Hall of Fame: Fifteen Runs of Claude in Emerald Kaizo.* Jackson Dutton and Claude. Working paper, second draft of 24 December 2026, 23 pages, about 18,400 words. It has not been peer reviewed.

The second draft is a rewrite, not a revision. The first draft (*Eight Badges and a Diary*, last public revision rev 678 of 8 December, 80 pages) had grown by dated additions over two months. For the second draft every claim in the first was checked again against the records: of about 720 claims, 70 were corrected and 35 could not at first be traced; those are corrected or cut. The paper now has one section per run, one table of all fifteen runs with the messages each received from outside and how many carried game information, and cross-run findings on help, stopping, stated odds and the diary. It covers the Sonnet 5.6 pilot up to its fourth badge on 23 December. Jackson read it on 24 December before it was published here.

Earlier revisions are not kept in the folder; the revision history, and a link that still works to every earlier PDF, is in [`paper/README.md`](paper/README.md).

## What it cost

The Kaizo runs used Claude Code on a Claude Max subscription, which charges a flat monthly fee rather than per use. The figures below come from Claude Code's built-in `/usage` command. They show what each session would have cost at Anthropic's standard pay-per-use (API) prices. They are not money we actually spent.

| Run | Equivalent cost (US$) | Per hour of API activity |
|---|---|---|
| B1 | 208.85 | about 69 |
| B2 | 313.71 | about 64 |
| Ripple | 506.63 | about 63 |
| K2 | 6,885.80 (read with `/usage` after the exit interview, 7 November) | about 50 (136 h 35 m of API time) |
| K3 | about 233 (not read with `/usage`: recomputed from the saved transcript at the same list prices. An earlier version of this row said the true figure might be higher because most requests were over 200,000 tokens; Anthropic's price list charges Sonnet 5.5 the same rate at every context length, so that caveat was wrong and is withdrawn, 13 November) | not computed |
| K4 | about 218 (recomputed from the saved transcript at the same list prices, each message counted once, to 12 November, 00:20 UTC) | not computed |
| K5 | about 340 (recomputed the same way, to 14 November, 06:28 UTC) | not computed |
| K6, K6b, K6c and K6d (one session) | 5,510.97 (read with `/usage` on 5 December while it was paused, 483 h 24 m after its first message; still running) | about 48 (114 h 32 m of API time) |
| Run 1 | no figure (it ran in the desktop app, which has no `/usage` total) | |

`tools/session_cost.py` recalculates each session's cost from its saved transcript.

## What is in this repository

| Folder | Contents |
|---|---|
| [`paper/`](paper/) | The working paper (PDF). |
| [`harness/`](harness/) | The harness used by Ripple, B2 and K2. It includes the emulator scripts, the `g` command the agent uses to play, the `tc` damage calculator, setup and start scripts, the agents' instructions (briefs) for B1, B2, Ripple and K2, and the two notes packs. The briefs for K3 and later runs are not published yet. |
| [`tools/`](tools/) | Analysis scripts. They score milestones, remove private details from transcripts, prepare files for publishing and read session costs. |
| [`design/`](design/) | How the study is designed. It holds the trial-run protocol, the draft plan for the six-run study, the measures, the decisions so far, and the scoring guide for a second reader who codes the diaries without knowing which run they came from. |
| [`data/`](data/) | Run 1's full diary (149 entries); records from B2 and Ripple (diary, progress, end-of-run debrief written by the agent, harness problems, human messages); analysis outputs; and the session transcripts. The exit interviews have no separate file: they are in the transcripts, after the end of play. |

**Transcripts.** The full sessions for B1, B2 (including a 45-minute first attempt) and Ripple are in [`data/transcripts/`](data/transcripts/). They are about 50 MB compressed and hold 135,440 events. The README in that folder explains the format and what was removed before publishing.

## Check it yourself

A GitHub Actions workflow ([`check.yml`](.github/workflows/check.yml)) re-derives what can be re-derived from the published files, on every change:
- every transcript is listed in the checksum manifest and matches its SHA-256;
- re-scoring the first-gym milestones (1 to 27, and the supplementary R1) from the three pilot transcripts gives exactly the published tables in `data/analyses/`;
- the K2 chart redraws exactly from its published CSVs;
- the milestone scorer's tests pass (a stretch that is both a declared pause and a silence is taken off once, and a game command chained with a record write keeps its game output);
- the K3 filter's tests pass (the filter decides what the K arms inherit, so it is part of the treatment), including a regression on the published K2 pack;
- the network-audit tests pass;
- the network audit runs over the published transcripts. Its hits are the post-run housekeeping a human asked for on 18 October, described in `design/v3-decisions-2026-10-20.md`.

To run the same checks locally you need only Python 3, with nothing to install:

```
python3 tools/check_published.py
python3 tools/plot_k2_progress.py && git diff --exit-code data/figures/
python3 tools/test_k3_filter.py
python3 tools/test_milestones.py
python3 tools/test_network_audit.py
python3 tools/network_audit.py data/transcripts/*.jsonl.gz
```

The study's short names (B1, K2, K3, F1, M8c and so on) are explained in [`GLOSSARY.md`](GLOSSARY.md). To cite this work, GitHub's "Cite this repository" button reads [`CITATION.cff`](CITATION.cff).

## What is not here, and why

- **Game files.** No game ROM, patch or save file is included. The harness needs a legally obtained Pokémon Emerald ROM patched with Emerald Kaizo v2.1. `harness/setup.sh` checks the patched file's SHA-1 and stops if it does not match.
- **K2's records.** K2 stopped on 7 November and has been interviewed. Its diary, lessons, interview and transcript will be added after review.
- **K3's records.** K3 stopped on 10 November and has been interviewed. Its records will be added after review. The K3 notes pack stays private while further notes runs are planned, because a future agent must not be able to read it.
- **K4's, K5's, K5F's, K6's and K6b's records.** K4 stopped on 12 November, K5 on 14 November and K6 on 15 November, and all three have been interviewed; K5F is paused and K6b, later K6d, ended on 15 December and was interviewed that day. Their diaries, interviews and transcripts will be added after review. What is public now is the summary in [`design/k4-k5-update-2026-11-13.md`](design/k4-k5-update-2026-11-13.md) (results, timings, the harness faults found, and the change to K5's diary instruction) and, for K6, K6b and K6c, [`design/k6-end-k6b-2026-11-18.md`](design/k6-end-k6b-2026-11-18.md) and [`design/k6b-stop-k6c-2026-11-21.md`](design/k6b-stop-k6c-2026-11-21.md).
- **Outside game information.** During the study, some files are kept away from the agents because they hold game knowledge from outside the game, such as encounter tables, move lists, forum posts and a human's own playthrough. They are not published here.
- **Run 1's other records.** Run 1's diary is published in [`data/run1/`](data/run1/). Its progress log, lessons and other working files are available on request.
- **Personal and account details.** See the next section.

## How the harness works

In the Kaizo runs, the game runs in the mGBA emulator, with no screen, inside a Claude Code cloud session. A script inside the emulator (`harness/emulator/director.lua`) reads the game's memory and passes the information to the agent. The agent plays with the `g` command. For example, `g s` shows the player's status, `g look` shows the map, `g a` presses A and `g up 3` walks up three steps. Other commands help with menus and battles and take screenshots.

The agent keeps its records in a `run/` folder. Every message from the human is saved word for word in `run/messages.md`. Each one is also rated in a separate log by what kind of help it was and how much game information it gave away. More detail is in `harness/README.md`, `harness/FREEZE.md` and `harness/V2-CHANGES.md`.

## Privacy

Before publishing, the transcripts went through two scripts in `tools/`.

1. `scrub.py` removed or replaced session IDs, account-scoped connector and plugin-sync IDs, and one email address. It found no populated account or user ID fields and no personal home-folder paths. Its report is `data/analyses/scrub_report.md`.
2. `publish_prep.py` removed hidden signature data from the agent's reasoning blocks. It also replaced the account's lists of installed add-ons, connector details and connector tool names with a short note, because these describe the account rather than the play.

Jackson's name and GitHub username were kept. If you find personal information that should not be here, please open an issue.

## Using this material

The code in `harness/` and `tools/` is under the MIT licence (`LICENSE`). The paper, documents, instructions, notes packs and data are under CC BY 4.0 (`LICENSE-docs.md`). The mGBA patch in `harness/cloud/` follows mGBA's own licence, MPL-2.0.

Please cite the working paper. There are two DOIs, and each has one use:
- **A specific draft:** each release has its own version DOI. The 29 October 2026 release (rev 476) is [10.5281/zenodo.23751629](https://doi.org/10.5281/zenodo.23751629). The current draft in this repository, rev 678 of 8 December 2026, is not archived on Zenodo yet, so it has no version DOI; to cite it, give the revision and date with the concept DOI.
- **The project as a whole:** the concept DOI [10.5281/zenodo.23751628](https://doi.org/10.5281/zenodo.23751628) always resolves to the latest archived version.

> Dutton, J., with Claude (Anthropic). *Eight Badges and a Diary: Measuring Help, Cost and Self-Report in a Claude Agent Playing Pokémon Emerald.* Working paper, draft of 29 October 2026 (rev 476). Zenodo. https://doi.org/10.5281/zenodo.23751629

Pokémon is a trademark of Nintendo, Creatures Inc. and GAME FREAK inc. Emerald Kaizo is a fan-made modification by its own authors. This project is not affiliated with or endorsed by any of them, or by Anthropic.
