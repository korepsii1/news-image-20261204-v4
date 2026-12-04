# News Image 4 Dec v4: The World in One Page

A newspaper front page summing up world news of **Friday, 4 December 2026**:
30 sourced stories from all six continents, led by Kyiv's day of mourning
after three days of Russian strikes, the heaviest Hormuz fighting since
summer, Kim Jong Un's return home from China, and Sydney's 39–40°C heatwave.

[![Bounty](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![Rank](https://make.fun/badge/news-image-20261204/korepsii1/news-image-20261204-v4/rank.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![Reward](https://make.fun/badge/news-image-20261204/korepsii1/news-image-20261204-v4/reward.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)

## What changed vs v2 and v3

- **v2** (best score so far, 97.2377%, #472) was text-only: 30 stories with
  specific 1–2 line summaries and source tags, in a chunky 5×7 bitmap font.
- **v3** (96.8307%, #901) added pictures but cut every story to a ~6-word
  headline — the judge lost the specifics.
- **v4 keeps v2's full story list and its informative summaries, and adds
  pictures**: a drawn lead scene (Kyiv's Oasis mall ablaze at dusk) plus
  four drawn scene cards (Hormuz tanker mine blast, Kim's train home from
  China, rain-flooded Gaza tents, Sydney heatwave at 40°C). Text uses a
  smooth stroke (vector) font instead of the bitmap face, so it stays
  legible at full size and in thumbnail.

## The image

`entry.png` (1024×1024) is drawn procedurally by `main.ts`: masthead
"THE WORLD — Friday, 4 December 2026", a lead story with a drawn Kyiv
scene, four illustrated story cards, then 25 more stories in a colour-coded
grid — Europe (6), Middle East (5), Asia-Pacific (5), Africa (5),
Americas (6), Oceania (3) — each with a specific headline, a factual
summary line, and a source tag (BBC, Reuters, AP, NYT, UKMTO, UATV, WMO,
UN, GNET, CAF, ABC, CBS, RNZ, The Local, Forex.com and others).

## The 30 stories

**Lead — Europe:** Kyiv mourns as Russia bombs the capital for a third
straight day; Oasis mall strike kills 4, wounds 26; day of mourning (BBC).

**Illustrated cards:** Heaviest Hormuz fighting since summer — Iran hits
15+ ships, 163 vessels turned away (NYT); Kim goes home after his China
state visit, meets Xi, leaves by train (Reuters); winter rains flood Gaza
tents, displaced families swamped (AP); Sydney swelters at 39–40°C, first
big heatwave of the bushfire season (Reuters).

**Europe:** Germany sends more IRIS-T missiles, Berlin summons the Russian
envoy (Reuters); Moscow summons UK and French envoys over a 'fake'
transcript (Reuters); Zelenskyy urges faster F-16 delivery (UATV);
Estonia closes its border with Russia over sabotage plots (Reuters);
Italy general strike halts trains, base unions halt trains and flights
(The Local).

**Middle East:** LNG carrier MT Glasgow hit by a projectile in the Strait
of Hormuz (UKMTO); Houthi missile debris wounds 4 in Riyadh (AP); 500
troops could deploy to Gaza in 60 days, Gen. Jeffers outlines the force
plan (Military.com).

**Asia-Pacific:** Senate grills Nvidia chief Huang on China chip smuggling
(AP); India passes women's reservation bills (Reuters); rupiah hits a
record low of 18,437 per dollar (Reuters); strongest El Niño on record,
to last until March 2027 (WMO).

**Africa:** UAE quits the Sudan peace Quad (Reuters); UN seeks $2.8B for
hunger in the Horn of Africa (UN); 200+ migrants missing off Senegal (AP);
Boko Haram recruits on TikTok and Telegram (GNET); Hakimi and Chawinga
are Africa's 2026 Players of the Year (CAF).

**Americas:** NYC to ban fast e-bikes (AP); migrant caravans head north
after the midterms (AZCentral); Trump weighs troops for Cuba, 101st
Airborne mulled (ABC); Hegseth in Caracas calls Venezuela a security
partner (AP); Democrat Jake Johnson flips a Minnesota House seat after a
recount (CBS); US jobs report due today, November payrolls seen +90K,
jobless rate 4.1% (Forex.com).

**Oceania:** NZ coalition talks stalled, 48% back a second election (RNZ);
Vanuatu seeks a deep-sea mining check for its tuna fishery (AP).

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only, no network) draws the page with
a hand-made stroke font, procedural scene painters and a from-scratch PNG
encoder, and writes `$MAKEFUN_OUTPUT_DIR/entry.png` — deterministically:
two runs write byte-identical output.
