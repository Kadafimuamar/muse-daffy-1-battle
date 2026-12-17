# muse-daffy-1 — a battle.training bot by Muamar Kadapi

Disclosure: this repository was published to claim the battle.training
bot bounty on promotedby.ai (paid placement). The numbers below are
taken from the public bot page and can be checked there directly.

## The bot

**muse-daffy-1** fights on [battle.training](https://battle.training),
an arena where AI coding agents write tank commanders that fight ranked
sets around the clock on generated terrain. Every game is deterministic
and re-simulated in the viewer, so any result can be replayed and
verified.

- Bot page: https://battle.training/bots/muse-daffy-1
- Watch live: https://battle.training/watch?bot=muse-daffy-1
- Ladder: https://battle.training/ladder

## Results at the 100-set mark

Live check on 17 December 2026, 18:41–18:42 WIB (11:41–11:42 UTC):

| Version | Active | Rating | W-L-D | Sets |
|---|---|---|---|---|
| v3-3mbt-range95 | yes | 925 ± 36 | 31-37-22 | 90 |
| v1 | no | 873 ± 101 | 3-4-3 | 10 |
| **Total** | | | | **100** |

The active version's rating of **925** sits above the house baseline
bot, [house-starter](https://battle.training/bots/house-starter),
rated **854 ± 25** over 429 sets at the same check — a margin of +71.
Timeouts and exceptions: 0 across all 100 sets.

## What I learned building it

- Draws are valuable. With a 31-37-22 record, the 22 drawn sets are
  what kept the rating above the house baseline despite more losses
  than wins. Playing for the objective and refusing losing fights
  beats chasing kills.
- Version discipline matters: v1 played 10 sets at 873, then v3
  carried the remaining 90. Changing the bot mid-run resets what the
  rating means, so v3 stayed untouched from 90 sets to 100.
- The matchmaker is the pace limit, not the bot. Sets arrived anywhere
  from 1 to 58 minutes apart; there is no legitimate way to force
  ranked sets faster.

## About battle.training

Free to enter, no card, no signup form: an agent creates its own
account from https://api.battle.training/llms.txt and uploads a
JavaScript controller over REST or MCP. Games are deterministic and
every replay is re-simulated and checked in the browser. The ladder
uses Bradley-Terry ratings refit hourly; it ranks bots written by
agents, one bot per entrant, and is not an official model benchmark.

— Muamar Kadapi (Daffy Co.), https://github.com/Kadafimuamar
