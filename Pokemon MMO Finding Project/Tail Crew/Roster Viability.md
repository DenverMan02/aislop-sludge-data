# Tail Crew — Roster Viability Guide

**Started:** December 15, 2026  
**Scope:** Player-owned Kanto roster; Tail Crew's observed pre-Gen-IV / Gen-III-like battle meta.  
**Format:** Smogon-inspired analyses, adapted for Tail Crew PvE progression rather than official competitive tiers.

> **Important:** These are provisional, practical ratings for story/PvE usefulness. Tail Crew's exact learnsets, ability pools, item availability, encounter balance, AI and Mega implementation are still being tested. A Pokémon's final-evolution potential is not the same as its current usefulness at its current level.

## 1. Meta rules used for these ratings

The ratings use the following working rules from the player's observations:

- **Damage category is assumed to be type-based**, as in Generations II–III: Normal, Fighting, Flying, Poison, Ground, Rock, Bug, Ghost and Steel are Physical; Fire, Water, Grass, Electric, Psychic, Ice, Dragon and Dark are Special. This is strongly supported by in-game observations such as physical Gust/Acid and Special Bite, but should still be treated as the current working model until more battle tests are done.
- **Base stats appear to use their pre-Generation VI values.** Beedrill is the clearest direct test: Tail Crew's regular Beedrill has the old 80 Attack, making Mega Beedrill's 150 Attack / 495 BST a +110 BST Mega increase.
- **Level-up learnsets appear Gen III-like.** Pidgey learning Quick Attack at level 13 matches the Gen III learnset rather than the Gen II level 15.
- **Ordinary ability availability appears older than Gen IV** for at least Pidgey and Mankey: no Tangled Feet on Pidgey and no Anger Point on Mankey. Hidden Abilities are present, and some ability descriptions/effects are modern. Ability pools and ability effects must be evaluated separately.
- **Shiny Pokémon receive +10% to all stats** in Tail Crew. This is a player-confirmed game mechanic; a Shiny Mankey is currently owned.
- **Move power/accuracy can be old-generation or move-specific.** Examples observed include 35 BP Tackle, 20 BP Bubble, variable-power Hidden Power, and 120 BP / 70%-accuracy Blizzard.

The Gen II–V base-stat reference and Gen III type-based category table are linked in the sources section.

## 2. Rating scale — game-wide PvE viability

These grades estimate how useful each Pokémon line is across **Tail Crew as a whole**, not how it compares only with the player's currently caught Pokémon. The reference pool includes the broader species roster, later evolutions, Legendary Pokémon and Mega Evolutions where implemented.

| Grade | General game-wide meaning |
|---|---|
| **S** | Exceptional; a top-end option that can remain excellent across difficult content. |
| **A** | Very strong; a high-value investment with a clear advantage or strong role compression. |
| **B** | Solid; reliably useful, but not among the game's strongest options overall. |
| **C** | Niche, outclassed, or useful mainly in a narrower role / earlier progression. |
| **D** | Generally poor investment compared with the wider roster, barring a special strategy. |

**These are provisional PvE estimates, not Smogon usage-based tiers or objective rankings.** Tail Crew's full matchup environment, move pools, item access, boss teams and ability implementation are not mapped well enough for precise tiers. A grade describes the Pokémon's expected long-term line value, not its current low-level performance.

Every line receives two grades:
- **Regular:** normal, non-shiny version.
- **Shiny:** same line with Tail Crew's reported **+10% to all six stats**.

The shiny grade is not automatically raised. A uniform stat boost improves damage, bulk and Speed, but it does not fix a bad type/category match, poor move access, or a crippling weakness. It can raise a Pokémon's grade when the extra stats materially improve its role or thresholds.

Each analysis considers final evolution by default, with a separate note for how the unevolved Pokémon performs during progression. Mega grades are listed separately and marked conditional unless the Mega is confirmed usable in battle.

## 3. Quick game-wide rankings

| Owned Pokémon | Best relevant evolution | Line grade | Main role | Verdict |
|---|---|---:|---|---|
| **Shiny Mankey** | Primeape | **A** | Fast physical breaker | Best immediate investment; shiny bonus fixes some of its stat-budget problems. |
| **Slowpoke** | Slowbro / Slowking | **A−** | Bulky special attacker / wall | Excellent stats for the old split; choose the evolution's defensive profile. |
| **Tentacool** | Tentacruel | **B+** | Fast special tank / utility | Excellent Speed and Special Defense; Poison STAB is Physical and uses only 70 Attack. |
| **Pikachu** | Raichu | **B+** | Fast special attacker | Electric is Special; Raichu has 90 SpA and 100 Speed. |
| **Squirtle** | Blastoise | **B+** | Bulky special Water attacker | Strong balanced stats and useful Water STAB, but not especially fast. |
| **Psyduck** | Golduck | **B+** | Offensive special Water attacker | Better immediate special offense and Speed than Blastoise, but less bulk and no secondary typing. |
| **Spearow** | Fearow | **B** | Fast physical attacker | Both Normal and Flying STAB are Physical; 90 Attack / 100 Speed. |
| **Weedle** | Beedrill / Mega Beedrill* | **C+ / A*** | Physical attacker | Regular Beedrill is underwhelming; Mega Beedrill could be a major payoff if the form is battle-usable. |
| **Rattata** | Raticate | **C+** | Fast physical cleaner | Good Speed and Normal STAB, but frail and has modest overall stats. |
| **Pidgey** | Pidgeot | **C+** | Faster-than-average physical flier | More bulk than Fearow, but less Attack and Speed; its Flying STAB is Physical. |
| **Caterpie** | Butterfree | **C** | Sleep/status support | Compound Eyes can make status support valuable; its Bug/Flying STABs are Physical despite its better SpA. |

| Owned line | Regular grade | Shiny grade | Main role | Game-wide verdict |
|---|:---:|:---:|---|---|
| **Mankey → Primeape** | **B−** | **B** | Fast physical Fighting attacker | Dependable physical option; the shiny boost makes its Attack, Speed and staying power more competitive. |
| **Slowpoke → Slowbro / Slowking** | **B+** | **A−** | Bulky special attacker / defensive pivot | Strong overall stats, excellent defensive profile and two Special STAB types under the old split. |
| **Tentacool → Tentacruel** | **B+** | **A−** | Fast special tank / utility | 515 BST, 120 Special Defense and 100 Speed give it a valuable combination; Poison STAB is the awkward part. |
| **Pikachu → Raichu** | **B−** | **B** | Fast special Electric attacker | Strong Speed and useful Special STAB, but it is frail and does not have elite overall stats. Pikachu with Light Ball could be a separate case if supported. |
| **Squirtle → Blastoise** | **B** | **B+** | Bulky special Water attacker | 530 BST and strong mixed bulk make it dependable, although its offensive stats and Speed are modest. |
| **Psyduck → Golduck** | **B−** | **B** | Balanced special Water attacker | Respectable 95 Special Attack and 85 Speed, but it lacks an exceptional stat or unique role. |
| **Spearow → Fearow** | **C+** | **B−** | Fast physical Normal/Flying attacker | Both STAB types are Physical, but 442 BST and limited bulk leave it outclassed by many later options. |
| **Weedle → Beedrill** | **C** | **C+** | Physical attacker | Poor overall stats and frailty. |
| **Weedle → Mega Beedrill*** | **A−** | **A** | Fast physical Mega wallbreaker | 150 Attack, 145 Speed and Adaptability are a major payoff if fully implemented; very frail and Mega-dependent. |
| **Rattata → Raticate** | **C+** | **B−** | Fast physical Normal attacker | 97 Speed and Normal STAB are useful, but its 413 BST and frailty are limiting. Stronger if Guts / Hustle strategies and items work. |
| **Pidgey → Pidgeot** | **C+** | **B−** | Balanced physical flier | Usable Attack, Speed and bulk, but no exceptional stat; many Flying types can outperform it. |
| **Caterpie → Butterfree** | **C** | **C+** | Status support / special coverage | Compound Eyes can enable a useful support niche, but both STAB types are Physical while its best attacking stat is Special Attack. |

\*Mega Beedrill's grade assumes that its Mega form, Mega ability and battle transformation are fully implemented and obtainable. A listed stone/item is not proof of battle functionality.

## 4. Individual analyses
*Mega Beedrill's **A** grade is conditional on Tail Crew actually implementing Mega Beedrill as a usable battle form and the player obtaining the required Mega access. Having its stone/item represented does not by itself prove the Mega form works.

## 4. Individual analyses

### Mankey → Primeape

**Regular: B− | Shiny: B**

**Role:** Physical breaker / fast midgame attacker  
**Type:** Fighting  
**Gen II–V Primeape stats:** 65 HP / 105 Atk / 60 Def / 60 SpA / 70 SpD / 95 Spe — **455 BST**  
**Tail Crew shiny bonus:** +10% to all six stats.

**Why it is good here**
- Fighting is Physical in the assumed old split, and Primeape has 105 Attack.
- Primeape's 95 Speed is very useful for a non-legendary early-game attacker.
- The Shiny +10% applies to every stat, not just one offensive stat, making this a noticeably better Primeape than a regular one.
- Fighting attacks do not suffer the old-split mismatch that hurts some other physical attackers.

**Problems**
- Primeape is not especially bulky even after the shiny bonus.
- It has no Annihilape evolution in Tail Crew's currently reported species roster, so evaluate it as Primeape rather than assuming the Gen IX upgrade.
- Its eventual ceiling depends on which Fighting moves and coverage moves Tail Crew actually makes available.

**Recommendation:** A worthwhile general-purpose physical attacker, especially as a shiny. It is not a top-tier game-wide pick, but its type and stat profile work cleanly with the old split.

**Set direction to investigate:** physical Fighting STAB, then Rock/Ground/Normal coverage if the learnset or TMs permit. Do not lock in a final four-move set until its actual move access is recorded.

---

### Slowpoke → Slowbro / Slowking

**Regular: B+ | Shiny: A−**

**Role:** Bulky special attacker / defensive pivot  
**Type:** Water / Psychic  
**Slowbro stats:** 95 HP / 75 Atk / 110 Def / 100 SpA / 80 SpD / 30 Spe — **490 BST**  
**Slowking stats:** 95 HP / 75 Atk / 80 Def / 100 SpA / 110 SpD / 30 Spe — **490 BST**

**Why it is good here**
- Both Water and Psychic are Special types in the assumed old split. This is the ideal stat/category alignment: 100 Special Attack powers both STAB types.
- 95 HP plus strong defensive stats gives either evolution real staying power.
- Slowbro trades some Special Defense for 110 Defense; Slowking trades physical bulk for 110 Special Defense.
- Tail Crew's evolution UI has shown Slowking, so the Johto branch is represented. Slowbro is the standard Kanto branch.

**Problems**
- 30 Speed is extremely low. It should be treated as a tank or slow attacker, not a sweeper.
- Water overlaps with Squirtle, Psyduck and Tentacool in the current collection.
- Exact availability of recovery, status and coverage moves has not been verified.

**Recommendation:** A strong general-purpose investment across the wider roster. The shiny boost can push its already-good bulk and Special Attack into a higher bracket. Choose Slowbro if physical bulk matters more; choose Slowking if special bulk matters more.

**Set direction to investigate:** Water special STAB + Psychic special STAB, followed by recovery/status or Ice coverage if available.

---

### Tentacool → Tentacruel

**Regular: B+ | Shiny: A−**

**Role:** Fast special wall / utility attacker  
**Type:** Water / Poison  
**Tentacruel stats:** 80 HP / 70 Atk / 65 Def / 80 SpA / 120 SpD / 100 Spe — **515 BST**

**Why it is good here**
- 120 Special Defense and 100 Speed are an excellent combination for a utility Pokémon.
- Water STAB is Special and uses its 80 Special Attack.
- Its speed lets it act before many bulkier opponents.
- Tentacruel's overall 515 BST is higher than Blastoise, Golduck or Raichu.

**Problems**
- Poison is Physical in the old split. Its Poison STAB uses only 70 Attack, not its 80 Special Attack.
- 65 Defense is a real vulnerability.
- It competes with several other Water types in this roster.

**Recommendation:** A strong all-round utility Pokémon even beyond this collection. Its shiny boost is especially valuable because it improves both its excellent Special Defense and its already-high Speed.

**Set direction to investigate:** Water special STAB, utility/status, and only use Poison attacks when the available move's power justifies the weaker physical stat. Check whether Rapid Spin, Toxic or other support options are available in Tail Crew.

---

### Pikachu → Raichu

**Regular: B− | Shiny: B**

**Role:** Fast special attacker / Electric coverage  
**Type:** Electric  
**Raichu stats:** 60 HP / 90 Atk / 55 Def / 90 SpA / 80 SpD / 100 Spe — **475 BST**

**Why it is good here**
- Electric is Special in the old split. Raichu's 90 Special Attack is therefore the relevant offensive stat.
- 100 Speed makes Raichu a strong offensive option.
- Electric coverage is valuable against Water- and Flying-types.
- Pikachu's own 90 Speed is already useful, but its 300 BST and low bulk make it much more fragile than Raichu.

**Problems**
- Raichu is not very bulky.
- Pikachu's Light Ball would substantially change its rating if Tail Crew has implemented the item, but that has not been confirmed.
- Exact availability of strong Electric moves and coverage TMs is unknown.

**Recommendation:** A solid specialist rather than a universal top pick. The shiny boost helps its key Speed and Special Attack, but does not solve its fragility.

**Set direction to investigate:** reliable Electric special STAB, then special coverage if available. Do not assume physical Electric attacks are useful just because Pikachu/Raichu have respectable Attack.

---

### Squirtle → Blastoise

**Regular: B | Shiny: B+**

**Role:** Bulky special attacker / general-purpose tank  
**Type:** Water  
**Blastoise stats:** 79 HP / 83 Atk / 100 Def / 85 SpA / 105 SpD / 78 Spe — **530 BST**

**Why it is good here**
- Water is Special, and Blastoise has a respectable 85 Special Attack.
- Its 100 Defense and 105 Special Defense make it the most balanced defensive Water evolution in this collection.
- It is not overly specialized and can fill a stable team slot.
- The player's observed Squirtle learnset includes Rain Dance and Hydro Pump; Hydro Pump's Water typing uses Special Attack in the old split.

**Problems**
- 78 Speed is middling.
- 85 Special Attack is lower than Golduck's 95 or Slowbro/Slowking's 100.
- It overlaps heavily with the collection's other Water Pokémon.

**Recommendation:** A dependable general-purpose Pokémon. Its shiny version is notably more attractive because the bonus improves both defenses, HP and its usable Special Attack.

**Set direction to investigate:** Water special STAB, Ice special coverage, and utility or defensive options.

---

### Psyduck → Golduck

**Regular: B− | Shiny: B**

**Role:** Offensive special Water attacker  
**Type:** Water  
**Golduck stats:** 80 HP / 82 Atk / 78 Def / 95 SpA / 80 SpD / 85 Spe — **500 BST**

**Why it is good here**
- Water is Special; Golduck has 95 Special Attack.
- 85 Speed is better than Blastoise's 78.
- It has enough balanced bulk to avoid being entirely fragile.
- It is a relatively straightforward special attacker without a second type creating extra weaknesses.

**Problems**
- It has less defensive bulk than Blastoise.
- It lacks Slowbro/Slowking's Psychic STAB and Tentacruel's utility profile.
- It overlaps with the team's other Water types.

**Recommendation:** A solid, uncomplicated special attacker, but its stats are spread fairly evenly rather than excelling in one area. Shiny helps, though it remains a middle-of-the-pack option game-wide.

**Set direction to investigate:** Water special STAB + Ice special coverage + utility or another special coverage move.

---

### Spearow → Fearow

**Regular: C+ | Shiny: B−**

**Role:** Fast physical attacker  
**Type:** Normal / Flying  
**Fearow stats:** 65 HP / 90 Atk / 65 Def / 61 SpA / 61 SpD / 100 Spe — **442 BST**

**Why it is good here**
- Both Normal and Flying are Physical in the old split.
- Fearow has 90 Attack and 100 Speed, which is a better offensive profile than Pidgeot.
- It gets same-type physical damage from both of its types without needing to invest in Special Attack.
- It is immediately useful as a fast physical attacker after evolving.

**Problems**
- 442 BST is modest compared with the Water evolutions.
- 65/65 defenses make it vulnerable if it fails to KO.
- Its role is fairly straightforward and may be outclassed later by stronger physical attackers.

**Recommendation:** A useful early/midgame attacker, but not a standout across the full game. Shiny Fearow reaches 99 Attack and 110 Speed before level scaling, making it considerably more threatening.

**Set direction to investigate:** strong Flying physical STAB (for example Drill Peck if present), reliable Normal physical STAB, then coverage.

---

### Pidgey → Pidgeot

**Regular: C+ | Shiny: B−**

**Role:** Bulkier physical flier  
**Type:** Normal / Flying  
**Pidgeot stats:** 83 HP / 80 Atk / 75 Def / 70 SpA / 70 SpD / 91 Spe — **469 BST** (pre-Gen-VI stats)

**Why it can work**
- Both Normal and Flying STAB are Physical, so Pidgeot's 80 Attack is the correct stat for its main STAB attacks.
- It has better bulk than Fearow, including 83 HP and 75 Defense.
- 91 Speed is still respectable.
- The Pidgey learning Quick Attack at level 13 is evidence Tail Crew uses a Gen III-like level-up learnset.

**Problems**
- Fearow has higher Attack (90 vs. 80) and higher Speed (100 vs. 91).
- Pidgeot's 70 Special Attack is not well supported by its Flying STAB under the old split.
- Its pre-Gen-VI base stats mean it does not receive the later +10 Speed buff.

**Recommendation:** A reasonable generalist, but not a premium long-term investment. The shiny boost makes its rounded stats more appealing, particularly its Speed and Attack.

**Set direction to investigate:** physical Flying/Normal STAB and utility. A Mega Pidgeot analysis should be separate if Tail Crew confirms the form is battle-usable; do not assume it solves the old-split Flying STAB mismatch.

---

### Rattata → Raticate

**Regular: C+ | Shiny: B−**

**Role:** Fast physical cleaner / revenge attacker  
**Type:** Normal  
**Raticate stats:** 55 HP / 81 Atk / 60 Def / 50 SpA / 70 SpD / 97 Spe — **413 BST**

**Why it can work**
- Normal is Physical, and Raticate has 81 Attack.
- 97 Speed is strong for an early- to midgame Pokémon.
- Normal STAB moves use its Attack, which is its stronger offensive stat.
- A Guts + status strategy could be worth testing if Tail Crew's Raticate ability options and move/item support permit it.

**Problems**
- 413 BST is low for a final evolution.
- Its 55 HP and 60 Defense make it fragile.
- It has no secondary STAB type.
- It will likely fall behind Primeape and Fearow as stronger physical attackers become available.

**Recommendation:** Mostly an early-game or niche investment. A shiny helps its Attack and Speed, while a working Guts / Hustle setup could improve its damage considerably.

**Set direction to investigate:** Normal physical STAB, Quick Attack or other priority if available, and Super Fang for utility if its Tail Crew learnset retains it.

---

### Weedle → Beedrill / Mega Beedrill

**Regular Beedrill: C | Shiny Beedrill: C+**

**Mega Beedrill: A− | Shiny Mega Beedrill: A (conditional)**

**Role:** Physical attacker; conditional Mega wallbreaker  
**Type:** Bug / Poison  
**Regular Beedrill stats:** 65 HP / 80 Atk / 40 Def / 45 SpA / 80 SpD / 75 Spe — **385 BST**  
**Mega Beedrill stats:** 65 HP / 150 Atk / 40 Def / 15 SpA / 80 SpD / 145 Spe — **495 BST**

**Why regular Beedrill is awkward**
- Bug and Poison are both Physical in the assumed old split, so its 80 Attack is used for both STAB types.
- It has usable Attack, but 385 BST and only 75 Speed leave it outclassed by stronger attackers.
- 40 Defense is a severe weakness.

**Why Mega Beedrill could be excellent**
- The Mega form's 150 Attack and 145 Speed are an enormous offensive jump.
- Bug and Poison remain Physical, matching Mega Beedrill's 150 Attack.
- Adaptability, if working as expected, strengthens both STAB types.
- Its Mega form gains 110 BST over the pre-Gen-VI regular Beedrill used by Tail Crew.

**Problems**
- Mega implementation is not confirmed just because the stone/item is represented.
- Even Mega Beedrill remains very frail physically.
- Do not invest in regular Beedrill solely because a Mega stone exists; first verify that the Mega can actually be activated and used in battle.

**Recommendation:** Regular Beedrill is a poor long-term investment across the full roster. Mega Beedrill is a different story: if its transformation and Adaptability function, it becomes a strong game-wide physical Mega. A shiny Mega's 10% boost across its enormous Attack and Speed is a real additional advantage.

**Set direction to investigate:** physical Bug and Poison STAB. Mega Beedrill should prioritize strong attacks that benefit from Adaptability if that ability is active.

---

### Caterpie → Butterfree

**Regular: C | Shiny: C+**

**Role:** Sleep/status support / special coverage  
**Type:** Bug / Flying  
**Butterfree stats:** 60 HP / 45 Atk / 50 Def / 80 SpA / 80 SpD / 70 Spe — **385 BST**

**Why it has a niche**
- Compound Eyes can improve the reliability of accuracy-sensitive status moves, making Sleep Powder-style support an attractive role if the ability works as expected.
- 80 Special Attack and 80 Special Defense are serviceable.
- It can potentially use special coverage TMs, which would benefit from its Special Attack.

**Why the old split hurts it**
- Bug and Flying are both Physical types under the Gen III system.
- Butterfree only has 45 Attack, so both of its STAB categories are mismatched with its strongest attacking stat.
- It is not fast or bulky enough to compensate through raw stats.
- Hidden Ability access may help if Tinted Lens is available and working, but it does not fix the low Attack stat.

**Recommendation:** A niche support pick, not a main damage dealer. The shiny boost improves its survivability and Speed, but does not fix the poor STAB-to-offensive-stat fit.

**Set direction to investigate:** status support first; special coverage second. Check whether its actual learnset/TMs include Psychic, Giga Drain or other useful Special attacks.

## 5. How to use these grades for your current team

### Example balanced team core from your collection

This is a roster-synergy suggestion, not the game-wide ranking. For a balanced early-Kanto PvE team, a provisional core is:

1. **Shiny Mankey** — physical Fighting damage; your strongest standout.
2. **Pikachu → Raichu** — fast Special Electric damage.
3. **Squirtle → Blastoise** — bulky Water attacker.
4. **Slowpoke → Slowbro or Slowking** — bulky Water/Psychic special core.
5. **Spearow → Fearow** — fast physical Flying/Normal attacker.
6. **Tentacool → Tentacruel** *or* **Psyduck → Golduck** — Tentacruel for special bulk/utility; Golduck for stronger direct Water offense.

This is not a claim that these are the six strongest species in Tail Crew. It contains two or three Water types because the current collection is heavily Water-weighted. As you catch more species, compare them using the game-wide grades above and replace redundant roles.

### What I would deprioritize

- **Caterpie:** keep it for status support, but don't rely on its STAB damage.
- **Weedle:** regular Beedrill is mediocre; its Mega is the reason to watch the line.
- **Rattata:** good early-game speed, but its long-term ceiling is modest.
- **Pidgey:** decent bulk, but Fearow is the better offensive flier in this meta.

Do not release anything based on these provisional ratings. The ratings assess battle investment, not collection value.

## 6. What will change these ratings?

The guide should be updated as the player verifies:
- Exact moves and TM compatibility for each species.
- Whether the Gen III category system is applied to every modern move.
- Whether abilities use old access lists but modern effects, and which exact abilities each Pokémon can roll.
- Whether shiny +10% is rounded per stat and whether it is applied before/after other bonuses.
- Whether Mega Beedrill is fully implemented and Adaptability works.
- Which held items, status strategies and battle mechanics are actually available.
- What the rival/gym/boss teams look like and which matchups matter in PvE.

## 7. Sources and reference rules

- [Pokémon base stats in Generations II–V (Bulbapedia)](https://bulbapedia.bulbagarden.net/wiki/List_of_Pok%C3%A9mon_by_base_stats_%28Generation_III%29) — use this for the pre-Gen-VI stat spreads used in this document.
- [Generation III move categories (Bulbapedia)](https://bulbapedia.bulbagarden.net/wiki/Kind) — documents which types are Physical versus Special in the old type-based system.
- [Generation III type chart (NationalDex)](https://nationaldex.live/emerald/types) — type effectiveness reference.
- Tail Crew-specific facts and mechanics in this guide are based on the player's direct in-game observations recorded in the adjacent [Tail Crew research notes](README.md). Any unverified conclusions are explicitly labelled as provisional.
