# Competitive Pokémon Learning Path

> A structured guide from zero to tournament-ready for VGC (Video Game Championships) competitive play — Gen 9 focused, with pointers to the best free resources at each stage.

This is not a strategy guide. It is a **curated learning roadmap** that tells you *what to learn, in what order, and where to learn it*. Every resource linked is free and publicly accessible.

**Last updated:** 2026-03-31 · [Changelog](CHANGELOG.md)

---

## Contents

- [Who This Is For](#who-this-is-for)
- [Stage 1: Understand the Rules](#stage-1-understand-the-rules)
- [Stage 2: Master the Core Mechanics](#stage-2-master-the-core-mechanics)
- [Stage 3: Build Your First Team](#stage-3-build-your-first-team)
- [Stage 4: Read the Meta](#stage-4-read-the-meta)
- [Stage 5: Improve Through Play](#stage-5-improve-through-play)
- [Stage 6: Tournament Preparation](#stage-6-tournament-preparation)
- [Tools Reference](#tools-reference)
- [Glossary](#glossary)

---

## Who This Is For

| Profile | Recommended Entry Point |
|---------|------------------------|
| Never played Pokémon competitively | Start at Stage 1 |
| Played Showdown casually, unfamiliar with VGC | Start at Stage 2 |
| Know VGC rules, want to improve team building | Start at Stage 3 |
| Building teams, struggling with the meta | Start at Stage 4 |
| Preparing for a specific tournament | Stage 6 |

**VGC vs Smogon Singles:** This path focuses on **VGC (doubles, official Nintendo format)**. Many mechanics are shared, but team building philosophy, speed tiers, and priority moves function differently in doubles. If you want Smogon Singles, [Smogon's tiering guides](https://www.smogon.com/forums/forums/contributions-corrections.48/) are the better starting point.

---

## Stage 1: Understand the Rules

**Goal:** Know what VGC format is before touching a team builder.

### What is VGC?
- **Format:** 4v4 doubles (you bring 6, pick 4, battle with 2 at a time)
- **Level:** All Pokémon forced to Level 50
- **Legality:** Must be obtainable in the current generation's games (no hacks)
- **Regulation:** A rotating pool that expands over the season (Reg A → F in Gen 9)

### Required Reading
- [Official Play! Pokémon Format Rules](https://www.pokemon.com/us/play-pokemon/pokemon-events/tournaments/rules-and-formats/) — the actual ruleset
- [Bulbapedia — VGC](https://bulbapedia.bulbagarden.net/wiki/Video_Game_Championships) — history and format overview
- [Smogon — VGC overview](https://www.smogon.com/vgc/) — community perspective

### Gen 9 Regulation Summary (Scarlet/Violet)

| Regulation | Pool | Status |
|-----------|------|--------|
| Reg A | Paldea Pokédex only, no Legendary | Ended |
| Reg B | + Paradox Pokémon | Ended |
| Reg C | + Pokémon HOME transfers, Paldea legends | Ended |
| Reg D | + 1 Restricted Legendary per team | Ended |
| Reg E | Expanded HOME pool | Ended |
| Reg F | Current (2025) | Active |

---

## Stage 2: Master the Core Mechanics

**Goal:** Understand EVs, IVs, natures, damage formula, and speed tiers well enough to evaluate any set you read online.

### EVs and IVs

- **IV (Individual Value):** 0–31 per stat, affects max stat ceiling. In competitive play, you always aim for 31 (or 0 for Trick Room speed manipulation).
- **EV (Effort Value):** 0–252 per stat, 510 total. Every 4 EVs = +1 stat point at Level 50.

**Key insight:** At Level 50, the difference between 0 and 252 EVs in a stat is +63 stat points. This is the entire range of customization available.

Read: [Bulbapedia — EV training](https://bulbapedia.bulbagarden.net/wiki/Effort_values)

### Damage Formula

```
Damage ≈ floor(floor(floor(2×Level/5 + 2) × Power × Atk/Def) / 50 + 2) × Modifiers
```

You don't need to memorize this. You need to understand:
1. Damage scales linearly with Attack and inversely with Defense
2. Type effectiveness multiplies the final result (2× is doubled, 0.5× is halved, 0× is immune)
3. STAB (Same-Type Attack Bonus) adds 1.5× for moves matching the attacker's type
4. The "random" factor means each hit has a 85%–100% damage range (16 possible values)

Full formula reference: [vgc-damage-calc-formulas](https://github.com/twjojo/vgc-damage-calc-formulas) (includes Python implementation)

Interactive calculator: [calc.pokemonplus.net](https://calc.pokemonplus.net/)

### Speed Tiers

In VGC doubles, speed determines turn order. Understanding speed tiers is critical because:
- Many VGC sets run exactly enough Speed EVs to outspeed a specific threat
- Tailwind doubles speed; Trick Room reverses order
- Choice Scarf ×1.5 is common on mid-speed Pokémon

For a complete sortable speed tier table: [PokeStats.cc's speed comparison](https://pokestats.cc/)

### Natures

Each nature provides +10% to one stat and −10% to another (or neutral). For competitive play, always use a nature that boosts your primary offensive or speed stat.

| Common Nature | Boosts | Reduces | Used On |
|-------------|--------|---------|---------|
| Adamant | Atk | SpAtk | Physical attackers |
| Modest | SpAtk | Atk | Special attackers |
| Jolly | Spe | SpAtk | Fast physical attackers |
| Timid | Spe | Atk | Fast special attackers |
| Impish | Def | SpAtk | Physical walls |
| Calm | SpDef | Atk | Special walls |
| Bold | Def | Atk | Physical walls (SpAtk users) |

---

## Stage 3: Build Your First Team

**Goal:** Build a functional 6-Pokémon VGC team with a coherent game plan.

### Team Structure Basics

A functional VGC team has:
- **2–3 win conditions** (Pokémon you plan to deal damage with)
- **Support for those win conditions** (redirection, screens, speed control)
- **Coverage** (your team shouldn't lose to a single common type)
- **Mode flexibility** (at least two viable lead combinations from your 6)

### The "Core + Support" Framework

Start with a **restricted Legendary** (in Reg D+) or a **strong offensive core** (2 Pokémon with complementary coverage), then build support around it.

Common structural templates:
- **Tailwind team:** Set Tailwind to win the speed game for 4 turns
- **Trick Room team:** Slow Pokémon go first; needs 2+ TR setters
- **Rain team:** Swift Swim + Drizzle for double-speed Water attackers
- **Sun team:** Chlorophyll + Drought for double-speed Fire/Grass sweepers

### Where to Find Teams

- [Pokepaste](https://pokepast.es/) — standard team sharing format; look for teams with explanations
- [Victory Road — Team Reports](https://victoryroadvgc.com/) — Top-8 tournament teams with detailed writeups
- [Limitless Tournament Archive](https://www.limitlessvgc.com/) — team sheets from official events

### Team Builder Tools

| Tool | Best For |
|------|---------|
| [Pokémon Showdown Teambuilder](https://play.pokemonshowdown.com/teambuilder) | Building and legality-checking |
| [PokeStats.cc](https://pokestats.cc/) | Stat comparison, head-to-head matchups, synergy checking |
| [Pokepaste](https://pokepast.es/) | Sharing teams in standard format |
| [Pikalytics](https://www.pikalytics.com/) | Checking what items/moves are most used on a Pokémon |

### Beginner-Friendly Team Archetypes (Reg F)

Building your own team from scratch is hard. For your first 20–30 ladder games, consider copying a top-8 team from [Limitless](https://www.limitlessvgc.com/) and learning how it plays. This is standard practice at every level of competitive play.

---

## Stage 4: Read the Meta

**Goal:** Understand what Pokémon, strategies, and cores are currently dominant, and why.

### What is the "Meta"?

The metagame (meta) is the current competitive environment — what Pokémon are most commonly used, what teams beat them, and how the dominant strategies are countered. It shifts after major tournaments and regulation changes.

### Meta Resources

| Resource | What It Tells You |
|----------|------------------|
| [Pikalytics](https://www.pikalytics.com/) | Raw usage rates from Battle Stadium and tournaments |
| [Victory Road](https://victoryroadvgc.com/) | Team reports explaining *why* players made specific decisions |
| [Trainer Tower Stats](https://www.trainertower.com/category/vgc-stats/) | Historical usage over time |
| [PokeStats.cc — Meta View](https://pokestats.cc/) | Real-time synergy and usage data for current Regulation |
| [Smogon VGC Analysis](https://www.smogon.com/dex/sv/pokemon/) | Written set analysis for common VGC Pokémon |

### Reading a Usage Stat

Usage stats show *how often* a Pokémon appears in battles. This tells you:
- What you will face on ladder (plan your team around the top 20)
- What is overrepresented vs underrepresented (good for finding counters)
- What changed after a major tournament (spike = breakout performance)

Usage does **not** tell you win rate, which is a separate signal.

---

## Stage 5: Improve Through Play

**Goal:** Convert theoretical knowledge into consistent results.

### The Ladder

[Pokémon Showdown](https://play.pokemonshowdown.com/) has a free VGC ladder requiring no game ownership. Play at least 50 games before making major team changes — variance in a small sample is very high.

**Mindset for improving:**
1. After each loss, identify the single most critical decision that changed the game
2. Check if the loss was variance (bad matchup, low roll) or a game play error
3. Focus on win condition consistency before optimizing corner cases

### Recording and Reviewing

Showdown automatically saves battle replays. Review your losses by asking:
- What did I lead, and was it correct against this team?
- Did I respect their threats, or did I play into them?
- Were my damage calculations correct?

### Content Creators Worth Watching for Improvement

| Creator | Format Focus | Style |
|---------|-------------|-------|
| [WolfeVGC](https://www.youtube.com/@WolfeVGC) | VGC | Team building deep-dives, tournament prep |
| [CybertronProductions](https://www.youtube.com/@CybertronProductions) | VGC | Beginner-friendly explanations |
| [Jake's Highlights](https://www.youtube.com/@JakesHighlightsVGC) | VGC | Tournament battle analysis |
| [Trainercard](https://www.youtube.com/@TrainerCard) | VGC | Data-driven meta analysis |

---

## Stage 6: Tournament Preparation

**Goal:** Prepare for a specific event — Regional, International, or World Championships.

### Before the Tournament

1. **Confirm the Regulation** — check the official [Play! Pokémon event page](https://www.pokemon.com/us/play-pokemon/)
2. **Build your team in-game** — Showdown is for practice; tournaments use cartridge or Pokémon HOME
3. **Test against the top 5 meta teams** — from the most recent Regional results ([Limitless](https://www.limitlessvgc.com/))
4. **Know all your damage benchmarks** — what does your attacker OHKO? What survives what?
5. **Know your leads** — have a clear lead decision against every common archetype

### During the Tournament

- **Bring a charged device** — best-of-3 games can run long
- **Track your opponent's team sheet** — in Premier Challenges and above, you see their full team before leading
- **Know when to deviate** — your "default" lead is optimal most of the time, not all the time

### Tournament Logistics

| Resource | Use |
|----------|-----|
| [Limitless VGC](https://www.limitlessvgc.com/) | Find events, register, view standings |
| [Play! Pokémon Locator](https://www.pokemon.com/us/play-pokemon/find-an-event/find-a-pokemon-tournament-or-league/) | Find local events |
| [Pokémon Showdown Practice Ladder](https://play.pokemonshowdown.com/) | Simulate any regulation format for free |

---

## Tools Reference

| Tool | Purpose | Link |
|------|---------|------|
| Pokémon Showdown | Free battle simulator + ladder | https://play.pokemonshowdown.com/ |
| smogon/damage-calc | Damage calculator | https://calc.pokemonplus.net/ |
| PokeStats.cc | Stats, matchups, meta | https://pokestats.cc/ |
| Pokepaste | Team sharing | https://pokepast.es/ |
| Pikalytics | Usage stats | https://pikalytics.com/ |
| Limitless | Tournament data | https://limitlessvgc.com/ |
| Victory Road | Team reports | https://victoryroadvgc.com/ |

---

## Glossary

| Term | Definition |
|------|-----------|
| **OHKO** | One-Hit KO — a move that knocks out the target in a single hit |
| **2HKO** | Two-Hit KO |
| **EV** | Effort Value — stat customization points earned through gameplay |
| **IV** | Individual Value — hidden stat modifier, 0–31 per stat |
| **BST** | Base Stat Total — sum of all six base stats |
| **Restricted** | Certain powerful Legendaries; only 1 allowed per team (in Reg D+) |
| **Regulation** | The current VGC format ruleset (changes monthly or seasonally) |
| **Spread move** | A move that hits all adjacent targets (reduced to 75% damage) |
| **Tailwind** | A move that doubles Speed for 4 turns for your side |
| **Trick Room** | A move that reverses Speed order (slowest first) for 5 turns |
| **Redirection** | Moves (Follow Me, Rage Powder) that draw single-target attacks to the user |
| **Speed tie** | Two Pokémon with identical final speed; turn order is randomized |
| **Tera** | Terastallization — Gen 9 mechanic that changes a Pokémon's type |
| **Support** | Pokémon whose primary role is enabling teammates rather than dealing damage |
| **Archetype** | A class of team structure (e.g., "Tailwind offense", "Trick Room") |

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
Released to the public domain under CC0.
