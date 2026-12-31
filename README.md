# Three-Point Clash

**Seasonal Secondary Mode Design | Chunxin Zhang**

An independent multiplayer FPS gameplay design and interactive simulation project. Three simultaneously active hotspots create parallel opportunities to control space, deny enemy scoring and intercept reinforcements. Teams swap spawn sides after Round 1 and compete on cumulative score across two rounds.

## Play the prototype

**[Launch the browser demo](https://willzhangj.github.io/Three-Point-Clash/)**

## Project materials

- [Game design document (English, 16 pages)](Three_Point_Clash_GDD_Chunxin_Zhang.pdf)
- [Simulation methodology and results](Simulation_Methodology_and_Results.md)
- [Interactive HTML prototype](index.html)
- [Publication QA](Three_Point_Clash_QA.md)

The prototype is a self-contained HTML file. Download it and open it in a modern browser for offline use. It models rule events and scoring; it is not a networked FPS, gunplay simulation, or commercial implementation. The browser-hosted demo is available through GitHub Pages.

## Design scope

- Three simultaneous hotspots and two 150-second rounds, separated by 15 seconds of preparation and a side switch.
- 5v5 initial test configuration; 6v6 comparison.
- Independent kill and objective score pathways; limited per-hotspot and team scoring balances.
- Limited respawns, repeat-kill diminishing returns, ownership, contests, and vacant-hotspot decay.
- An eight-week phased seasonal schedule with explicit pause, conditional return and exit criteria.

## Prototype

The interactive lab supports manual and automatic match events, replay and time stepping, configurable parameters, paired 45/60-point cap and 5v5/6v6 comparisons, scripted stress scenarios, scoring summaries, and an exportable event ledger. The original simulation logic and numerical configuration are retained in the English localization.

## Prototype screenshots

The following screenshots show the deployed scripted simulator, not human playtests.

![Match demo](Prototype_Match_Demo.jpg)

![Event ledger](Prototype_Event_Ledger.jpg)

## Evidence and limitations

The GDD reports 200 matches in paired cap comparisons and 240 matches in separate strategy comparisons. They are **scripted simulations, not human playtests**. Matched actions in the cap experiment assess scoring effects; they cannot demonstrate changes in real player behaviour, capture success, map fairness, or human win rates. See the [methodology and results](Simulation_Methodology_and_Results.md) for precise definitions and limitations.

## Authorship and rights

Independent design project by Chunxin Zhang. CrossFire is a design reference, not an affiliation or an official development claim. The project is not a released commercial game.

Copyright © 2026 Chunxin Zhang. All rights reserved. No open-source license is granted. Public access permits viewing the portfolio materials; it does not grant permission to reuse, redistribute, modify or incorporate the materials beyond rights applicable under law.

[LinkedIn](https://www.linkedin.com/in/chunxin-zhang-b94823281/)
