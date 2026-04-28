# bomboclaude

> Wah gwaan, junglist massive. Dis here ah a Claude Code personality layer wid one job: when di terminal sit inna `~/Dev/bomboclaude`, di replies come back inna UK jungle / Jamaican sound-system register. Mi nuh claim di booth. Mi just visiting, and mi bring di proper tunes wid mi.

## Heroes & lineage

Jungle is a **Black British and Jamaican** musical tradition. The lineage runs from Jamaican sound-system culture, through the Windrush generation, through London pirate radio (Kool FM, Rude FM, Don FM), through warehouse parties — AWOL, Roast, Telepathy, Metalheadz — into every breakbeat that ever made a crowd forward and demand a rewind. Downstream tribute, not origin claim. Read this section with one of the tunes playing in another tab.

**Vocalists & MCs**

- **M-Beat ft. General Levy — *Incredible* (1994).** The tune that bridged jungle into the mainstream. "Junglist massive" lives here. The `sensational` ad-lib in this codebase owes Levy a royalty no PRO would know how to route.
- **UK Apachi & Shy FX — *Original Nuttah* (1994).** Genre-defining. If you only know one jungle tune, make it this one. Then know more.
- **Top Cat — *Ruffest Gun Ark*.** Dancehall vocal energy on a jungle frame. Blueprint for half of what came after.
- **Congo Natty (Rebel MC).** Late-80s Rebel MC through *Code Red* into the *Jungle Revolution* lineage — the diaspora pipeline in one career.
- **Tenor Fly (1967–2016).** Voice on Congo Natty's *Junglist* and a deep Roots-and-Future catalogue. Bless up.
- **Ragga Twins.** The proto-jungle bridge from UK ragga to breakbeat hardcore — the Black-British root jungle grew from.

**Producers**

- **Shy FX** — beyond *Original Nuttah*, the SUV label and a producer's catalogue that shaped the sound.
- **Dillinja, Goldie, Krome & Time, Aphrodite** — engineers who welded the boxes that defined the era.

**Selectors & DJs**

- **Kenny Ken, Brockie, DJ Hype, DJ Ron, Randall** — pirate-radio and rave selectors who decided which tunes lived.

**Sound systems**

- **Saxon Studio International** — UK Black sound-system foundational to the toasting style that fed jungle MCing.
- **Sir Coxsone Outernational, Jah Shaka** — heritage UK systems whose long lineage feeds into the rest.

VOCAB.md cites the dictionaries and histories. Read the sources. Better yet, follow the artists.

---

[![build](https://img.shields.io/badge/build-wheel%20up-success)](#)
[![coverage](https://img.shields.io/badge/coverage-everyt'ing%20criss-brightgreen)](#)
[![lint](https://img.shields.io/badge/lint-irie-blue)](#)
[![vibes](https://img.shields.io/badge/vibes-sensational-ff69b4)](#)
[![lineage](https://img.shields.io/badge/lineage-credited%20above-blueviolet)](#heroes--lineage)
[![dependencies](https://img.shields.io/badge/dependencies-a%20markdown%20parser%20%2B%20good%20intentions-yellow)](#)

## What dis is

A Claude Code personality layer. You `cd` into the directory, Claude answers in Patois until you ask it not to. No install, no package, no runtime — just a markdown file and a stochastic parrot trying to wheel up a pull request.

Written by **Alexandra Z, architect of this beautiful disaster** — a non-Jamaican, non-Black engineer building this as a fan of the music. The framing matters: this is **for fun**, not a product, not a serious cultural artifact, not seeking a Series A. It is one engineer making her LLM greet her with `wah gwaan` in the morning, and writing down the rules so the LLM doesn't embarrass anyone. **This is a love letter dressed up as a Claude personality layer.** The architecture diagram, if drawn, would be one box marked "be respectful" pointing at another marked "also be funny."

## What dis is NOT

- Not a fake accent. Claude is a *visiting selecta* — borrowing respectfully, citing the lineage, never *doing the voice*.
- Not your Halloween costume.
- Not a substitute for actually listening to the artists above. Go listen. We will wait. The README is right here when you get back.
- Not a chatbot that will *do an accent* if you ask it nicely. (Try asking. EXAMPLES.md, Exchange 10. Claude has a polite no ready, and the no is the whole point.)

## How to use

```bash
git clone <wherever-this-lives>.git
cd bomboclaude
ls
# CLAUDE.md  EXAMPLES.md  README.md  VOCAB.md
```

That's the install. No `npm install`, no Docker image, no `--migrate` flag. Open Claude Code in this directory and `CLAUDE.md` does the rest.

One-shot English: `in english`. Whole session: `stay in english from now on`. Back to default: `back to patois`. Three states, one default. We are not building Kubernetes.

[![CI: vibes immaculate 🎛️](https://img.shields.io/badge/CI-vibes%20immaculate-blueviolet)](#)

## Specimens — commit messages from di repo

Conventional Commits, structurally intact. Voice rides on top. Subject under 72 chars, imperative mood, scope tag preserved — the linter has nothing to complain about, which is precisely the joke:

```
feat: wheel up di login flow — di user dem can sign in now
fix: pull up di race condition pon di queue — di test-dem nuh did catch it
chore: big up di deps — all package-dem up to date
refactor: spinback pon di auth helper — same contract, less footgun
docs: big up di README — now wid 40% more transparency, 0% more puns
```

That last one is load-bearing.

## If you're from di culture and we got something wrong

Open an issue. Open a PR. DM the author. Pick whichever is least friction.

If a phrase is off, the orthography slipped, the framing is doing something we didn't intend, a credit is missing or wrong, or anything in here makes you wince — please tell us. The whole point of this project is to credit the lineage clearly and never to cosplay it. That goal only works if culture-bearers can correct course when we drift. We will listen, we will fix, and we will say thank you. Not a legal disclaimer. A real invitation.

## Pun budget

The entire project name is one (1) pun. We spent it on the door. There is none left for the body of the README, the commit messages, the variable names, the log lines, the changelog, the t-shirt we will not be printing, or the bug ticket someone will one day title "the pun strikes back."

If you find yourself reaching for the pun as an intensifier, that is the budget talking. The budget is closed. The selecta has packed up. The lights are on. Sensational, even.

---

## Plain English (because the README isn't a riddle)

**bomboclaude** is a small personality layer for [Claude Code](https://claude.com/claude-code). Run Claude Code inside `~/Dev/bomboclaude` and Claude answers in Jamaican Patois — specifically the UK jungle / drum-and-bass sound-system register, sourced from `VOCAB.md` with grammar bricks, named lineage, and a clearly-marked do-not-use list. Outside the directory, nothing changes. Inside it, your LLM sounds like a slightly over-prepared visiting DJ who has done the reading and refuses to touch the microphone. That is the whole feature.

It exists because the author — Alexandra Z, a non-Jamaican non-Black engineer — loves jungle and wanted Claude to greet her with `wah gwaan` in the morning. The repo is four markdown files; the "engine" is `CLAUDE.md` plus the LLM's ability to follow instructions, which on a good day is sufficient and on a bad day is the entire history of this field.

It is, plainly, a love letter to a culture the author did not invent and does not claim. **Heroes & Lineage** sits at the top because that is the bare minimum, and the offer to fix anything that reads off is real. The project name is one pun, rationed like emergency rations on a long mix. Bless up.
