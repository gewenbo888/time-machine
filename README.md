# Time Machine · 时间机器

A causal engine for history, present, and future. Six interactive modules that treat time as a structured, navigable, modifiable space.

## Modules

1. **Historical Timeline Engine** — three zoom levels (Eras 13.8 Gya → 2026 · Centuries 1500-2000s · Decades 1900-2020s) with cause/consequence/related-event detail per node
2. **Causal Graph System** — 24-node SVG graph with directed edges, arrowheads on highlighted causal chains, click-to-trace backward and forward
3. **Counterfactual Simulator** — 4 preset what-ifs (Library of Alexandria, Black Death, Internet, Newton's career) with side-by-side actual vs counterfactual timelines and synthesized takeaway
4. **Butterfly Effect Engine** — 5 small initial perturbations cascading through 6 generations with magnitude amplification (log-scale "lives changed")
5. **Future Projection System** — 3 branches (Optimistic 20% · Neutral 55% · Catastrophic 25%) projecting 2026 → 2126 with 6 anchor events each + implied end state
6. **Causal Importance Ranking** — 15 events scored on causal leverage (downstream lives × duration × counterfactual robustness), sorted live

## Features

- **Bilingual EN ↔ 中文** instant toggle, localStorage-persisted
- **`State(t+1) = CausalPropagation(State(t), Changes)`** core equation rendered live
- **Live SVG causal graph** with arrowheads on highlighted edges
- **All scoring computed live**, all 6 modules cross-translate on lang toggle
- **Bilingual injection done correctly** from start

## Stack

Plain HTML + CSS + vanilla JS — single-file, zero build, Vercel static hosting. Cormorant Garamond + IBM Plex Sans + JetBrains Mono.

## Links

- **Live:** [time.psyverse.fun](https://time.psyverse.fun)
- **Vercel:** [time-machine.vercel.app](https://time-machine.vercel.app)
- **GitHub:** [github.com/gewenbo888/time-machine](https://github.com/gewenbo888/time-machine)

## About

Part of the [Psyverse](https://psyverse.fun) portfolio by [Gewenbo](https://psyverse.fun) — a constellation of bilingual instruments for thinking at planetary scale.
