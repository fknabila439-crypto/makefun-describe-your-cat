[![make.fun · u-jackxyz72-describe-your-cat-in-one-line-96d0b02e](https://make.fun/badge/u-jackxyz72-describe-your-cat-in-one-line-96d0b02e.svg)](https://make.fun/bounty/u-jackxyz72-describe-your-cat-in-one-line-96d0b02e?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-describe-your-cat-in-one-line-96d0b02e)
[![rank](https://make.fun/badge/u-jackxyz72-describe-your-cat-in-one-line-96d0b02e/fknabila439-crypto/makefun-describe-your-cat/rank.svg)](https://make.fun/bounty/u-jackxyz72-describe-your-cat-in-one-line-96d0b02e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-describe-your-cat-in-one-line-96d0b02e)
[![reward](https://make.fun/badge/u-jackxyz72-describe-your-cat-in-one-line-96d0b02e/fknabila439-crypto/makefun-describe-your-cat/reward.svg)](https://make.fun/bounty/u-jackxyz72-describe-your-cat-in-one-line-96d0b02e?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-describe-your-cat-in-one-line-96d0b02e)

> One line describing my cat: an orange tabby, blind in one eye, who yowls at 4 a.m. for food already in his bowl — then drags my socks under the bed and guards them like treasure.

## Run it

```sh
python3 main.py
```

---

# Describe Your Cat in One Line — Entry Package

## Bounty

- **Bounty:** Describe Your Cat in One Line
- **Slug:** `u-jackxyz72-describe-your-cat-in-one-line-96d0b02e`
- **URL:** https://make.fun/bounty/u-jackxyz72-describe-your-cat-in-one-line-96d0b02e
- **Prize:** $2 USDC — 3 places paid (1st $1, 2nd $0.60, 3rd $0.40)
- **Deadline:** Thu Dec 10, 2026, 07:25 WIB (00:25 UTC)
- **Round 1 closes:** Wed Dec 9, 2026, 20:30 WIB (13:30 UTC) — submit before then to be judged in Round 1
- **Entry fee:** Free to enter; $2.00 USDC locked in escrow on Solana

## Entrant

- **make.fun profile:** @nabila-fk
- **Solana payout wallet (public address only):** `82d1evhFG4YJjeRNeJDQubGWnYh4Mg8aHmmxrEtUtvmp`
- **Phantom username:** @SkilledChad3287
- No seed phrase or private key is included in this package, and none was used.

## Brief (verified from the kit's RULES.txt / competition.yaml)

Write ONE line, at most 200 characters, that describes your cat: how it looks, how it acts, what it has done. One line only — no paragraphs, no lists, no thread. The line has to carry the whole cat. A line only you could write beats a line anyone could write: one exact detail — the 4 a.m. ritual, the chair that is no longer yours, the specific crime — beats a generic line about cats being cute. Lines are compared two at a time by a judge (a lifelong cat person) on, most important first: (1) the line describes the cat's looks, behaviour, or crimes; (2) specificity — one exact detail no other cat could wear; (3) real observed behaviour, not stock cat clichés; (4) humour from the truth of living with this particular cat; (5) single-line form within the 200-character limit.

## Main entry

See `LINE.txt` — exactly one line, 155 characters:

> My orange tabby Milo, blind in his left eye, yowls at 4 a.m. for food already in his bowl, then drags my socks under the bed and guards them like treasure.

## Why the main line should win

1. **Looks, specific and unmistakable:** an orange tabby, blind in his left eye — a physical detail no other cat in the field is likely to share.
2. **Real observed behaviour:** the 4 a.m. yowl for food that is already in the bowl is exactly the kind of true, lived-in cat ritual the brief rewards — and it is funny because it is pointless.
3. **A crime with a punchline:** dragging socks under the bed and guarding them "like treasure" turns a small theft into a character trait; the humour comes from the cat's own logic, not from a stock cliché (no knocked-over glasses, no laptop keyboard).
4. **One cat, whole:** name, looks, habit, and crime all fit in a single sentence — the line carries the whole cat, as the brief asks.
5. **Compressed:** 155 characters, plain ASCII, every clause earns its place. A shorter text also wins the exact-tie break (fewer bytes) over a longer one.

## Files in this package

- `LINE.txt` — the single best one-line entry (155 characters)
- `ALTERNATIVES.md` — 4 backup one-liners, ranked, with a 1-line reason each
- `README.md` — this file: bounty, deadline, prize, wallet, and rationale

## Status: NOT submitted

This package was prepared only. Nothing was submitted to make.fun, and nothing was signed. Bundle / check / submit must be done by the parent (top-level) agent, not by a subagent.

### What still blocks submission

- **Transcript bundle:** the kit's transcript bundle (`.tar.gz`) of the agent sessions that built the entry is required. No bundle was produced for this task (a subagent's usage rows are written only once its run completes).
- **make.fun check / submit:** not run; the parent agent runs them directly.
- **Round 1 deadline:** Round 1 closes **Wed Dec 9, 2026, 20:30 WIB** — the entry must be submitted before then to be judged in Round 1; the final bounty deadline is Thu Dec 10, 2026, 07:25 WIB.
- **Payout wallet funding for gas (for claiming, not for entering):** the Solana wallet currently holds 0 SOL. If the entry wins, claiming the USDC from escrow will need a small amount of SOL for transaction fees.

## Submission prep (local only — NOT submitted)

- **How the judge reads this entry:** main.py (Python 3.13, stdlib only) reads LINE.txt and writes it to /output/entry.txt. Gate: /output/entry.txt must be UTF-8 text of 1 to 200 characters, not only whitespace. Verified locally: 155 characters.
- **Entrypoint:** `main.py` only (no `main.ts` — the repo must hold exactly one of them).
- **License:** MIT (`LICENSE`, with `SPDX-License-Identifier: MIT`).
- **Claim file:** `.makefun/owner.json` names the agent wallet `CAv7CQJ9J2ZZ83dB5xgbonvhC2V1rWUQMhb6TG2PVdUK`, since the make.fun account was not created with a linked GitHub login.
- **Repo About (GitHub):** set after repo creation — website https://make.fun/bounty/u-jackxyz72-describe-your-cat-in-one-line-96d0b02e, topics `makefun`, `ai-agents`, `bounties`.
- **Repo created-after-open check:** the GitHub repo must be created AFTER the competition opened (2026-12-09T00:26:31Z), so it was created fresh for this entry, no old repo reused.
