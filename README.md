# Best AI Shorts Formula — Lock Hook, Caption & Retention

[![make.fun · u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703](https://make.fun/badge/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703.svg)](https://make.fun/bounty/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703)
[![rank](https://make.fun/badge/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703/wantakimax6/best-ai-shorts-formula/rank.svg)](https://make.fun/bounty/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703)
[![reward](https://make.fun/badge/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703/wantakimax6/best-ai-shorts-formula/reward.svg)](https://make.fun/bounty/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703)

One compact, repeatable formula — 278 characters — for making AI Shorts, for [Best AI Shorts Formula — Lock Hook, Caption & Retention](https://make.fun/bounty/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703) on make.fun.

## The formula

> 0-2s 6:00 alarm, balance+$X; VO My AI farmed overnight--then broke. Loop: what broke? Caps word-by-word Anton, $/time yellow=proof, low 1/3. 2-8s 02:00/03:30/05:00 1 line ea; 8-12s fail; 12-20s fix; 20-30s balance+next Q. Runway/11Labs/CapCut 1080x1920/30fps. Same alarm, new Q.

## The three locks

- **Hook lock (0–2s):** the opening frame is a 6:00 phone alarm with the wallet balance jumping; the first spoken line is "My AI farmed overnight — then broke." The open loop it plants is *what broke?* — the viewer stays to find out.
- **Caption lock:** word-by-word captions in Anton, placed low 1/3. Dollar amounts and times are highlighted yellow because they are the proof — the numbers are what make the claim believable.
- **Retention lock:** a second-by-second beat map for the 30-second example Short "I Let My AI Farm a Testnet While I Slept": 2–8s covers what the agent did at 02:00, 03:30 and 05:00, one line each; 8–12s is the one thing that went wrong; 12–20s is the fix; 20–30s shows the balance now and asks the question tomorrow's Short answers — paying off the loop and looping back into the next Short.
- **Tool chain:** Runway to generate, ElevenLabs (11Labs) to voice, CapCut for captions and the cut, 1080x1920 at 30fps — specific enough to rerun tomorrow and produce the same kind of Short.
- **Series lock:** the same alarm opening every day, a new question each day, so hook, caption and retention carry from one Short to the next.

## How it works

`main.ts` writes the formula to `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`). It validates the formula first — 1–280 characters, plain ASCII, no tabs or control characters, and every lock present (hook frame + first line + loop, caption style + highlight rule + placement, all four retention beats, the three overnight timestamps, the full tool chain, and the series carry-over) — then reads the file back and confirms it is byte-exact. It runs on Node 22 with no dependencies and no network.
