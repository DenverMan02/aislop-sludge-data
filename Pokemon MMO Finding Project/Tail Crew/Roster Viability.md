# Tail Crew — Individual Pokémon Viability Guide

**Last revised:** December 22, 2026  
**Scope:** The terminal evolution(s) of the currently tracked owned lines, plus eligible Mega forms. Pre-evolutions and middle stages are deliberately excluded from the viability rankings. Newly acquired lines may be listed separately as pending until their Tail Crew move access and battle value can be assessed.  
**Data baseline:** Generation III base stats, regular abilities and movepools for Kanto species; Generation V Hidden Abilities; Generation VI stat spreads and abilities for Megas introduced in Generation VI; later Mega forms use the stat spreads from their debut game (Mega Raichu X/Y use their *Legends: Z-A* spreads); and Tail Crew's +10% shiny stat bonus. Do not normalize every Mega to a +100 BST increase: Mega Beedrill and Mega Pidgeot are each +110 against their Generation III Tail Crew base forms.
**Combat model:** Tail Crew does not use the Generation IV move-by-move physical/special split. It uses Generation III type-based categories: Normal, Fighting, Flying, Poison, Ground, Rock, Bug, Ghost and Steel moves use Attack; Fire, Water, Grass, Electric, Psychic, Ice, Dragon and Dark moves use Special Attack. Tail Crew's guide documents 1.5× STAB. Under the standard Generation III model, physical moves are checked against Defense and special moves against Special Defense, but Tail Crew's defensive-side formula still warrants in-game testing. Fairy typing is officially confirmed, and the player has confirmed that Fairy-type attacks use Special Attack in Tail Crew.

> **Rating philosophy:** Grades estimate game-wide Tail Crew PvE usefulness, not merely how a Pokémon compares with the player's current collection. The guide ranks the Pokémon a player would realistically invest in long-term: terminal evolutions and their eligible Mega forms. Branch evolutions such as Slowbro and Slowking remain separate. Each entry lists one best ability and one regular/shiny grade pair.

## Rating scale

| Grade | Meaning |
|---|---|
| **S** | Exceptional; a top-end option with an outstanding role and few meaningful drawbacks. |
| **A** | Very strong; a high-value investment with clear strengths that matter in difficult content. |
| **B** | Good; reliably useful, though not among the strongest options overall. |
| **C** | Average or situational; has a real use, but is noticeably outclassed or condition-dependent. |
| **D** | Poor; limited long-term value and usually outclassed by stronger options. |
| **E** | Very poor; major flaws leave little reason to invest beyond collection or a narrow niche. |
| **F** | Functionally unviable for meaningful PvE; no dependable role justifies using it over available alternatives. |

Plus/minus modifiers are used within each letter grade. These are not forced-distribution tiers: no Pokémon receives an F simply to fill the bottom of the scale. No currently ranked terminal form is assigned F yet; the grade is available for future candidates if testing supports it.

Grades are provisional PvE estimates, not official Smogon usage-based tiers. Tail Crew's complete boss matchups, move pools, held-item availability, battle formulas and exact ability implementations have not all been tested.

## How to read the ratings

Every entry has:
- **Best ability:** the strongest ability option currently identified for that species in Tail Crew's observed mechanics.
- **Regular:** game-wide viability with that ability.
- **Shiny:** viability with the same ability and Tail Crew's +10% to all six stats.

This deliberately avoids separate ordinary-ability and Hidden Ability rankings. The selected ability may be a Hidden Ability; naming it does not mean it is easy to obtain. Where Tail Crew's actual ability display or effect has not been confirmed, the selection is provisional and is labelled accordingly.

A shiny grade does **not** automatically rise. A flat +10% stat increase may improve a Pokémon without changing its matchup range or fixing a fundamental flaw. Butterfree remains provisionally E/E because Bug- and Flying-type moves are physical under the Generation III category rules, so its 45 Attack governs its same-type attacks; its 80 Special Attack does not rescue that STAB profile.

**Mega forms are separate entries.** A Mega's ability replaces the base species' ability while Mega Evolved, so its table shows the Mega ability's regular and shiny grades. Mega grades are conditional on the form and ability functioning as documented, and on Mega Evolution being available in that battle mode.

## Quick reference — terminal evolutions

| Pokémon | Best ability | Regular | Shiny |
|---|---|:---:|:---:|
| **Nidoqueen** | Sheer Force* | **B** | **B+** |
| **Nidoking** | Sheer Force* | **B+** | **A−** |
| **Primeape** | Defiant* | **C+** | **B−** |
| **Slowbro** | Regenerator* | **B+** | **A−** |
| **Slowking** | Regenerator* | **B+** | **A−** |
| **Tentacruel** | Clear Body* | **C+** | **B−** |
| **Raichu** | Lightning Rod | **B−** | **B** |
| **Blastoise** | Torrent | **B** | **B+** |
| **Golduck** | Swift Swim* | **C+** | **B−** |
| **Gyarados** | Intimidate* | **C** | **C+** |
| **Golem** | Rock Head* | **C+** | **B−** |
| **Fearow** | Sniper* | **C** | **C+** |
| **Dodrio** | Early Bird* | **C+** | **B−** |
| **Arcanine** | Intimidate* | **B+** | **A−** |
| **Ninetales** | Drought* | **B−** | **B** |
| **Hypno** | Insomnia* | **C+** | **B−** |
| **Mr. Mime** | Technician* | **B** | **B+** |
| **Dugtrio** | Arena Trap* | **C+** | **B−** |
| **Pidgeot** | Keen Eye* | **D+** | **D+** |
| **Raticate** | Hustle* | **C** | **C+** |
| **Persian** | Limber* | **C** | **C+** |
| **Beedrill** | Sniper* | **D** | **D+** |
| **Butterfree** | Compound Eyes* | **E** | **E** |
| **Crobat** | Infiltrator* | **B−** | **B** |
| **Parasect** | Effect Spore* | **D+** | **C−** |
| **Clefable** | Unaware* | **C+** | **B−** |
| **Sandslash** | Sand Rush* | **B−** | **B** |
| **Arbok** | Intimidate* | **C** | **C+** |
| **Vileplume** | Chlorophyll* | **C+** | **B−** |
| **Victreebel** | Chlorophyll* | **C+** | **B−** |
| **Bellossom** | Chlorophyll* | **C** | **C+** |
| **Alakazam** | Magic Guard* | **B+** | **A−** |
| **Gengar** | Levitate* | **B** | **B+** |
| **Marowak** | Lightning Rod* | **C+** | **B−** |
| **Hitmonlee** | Reckless* | **B** | **B+** |

* Best-ability choice is provisional where Tail Crew's exact ability slots, availability, or effect have not been fully verified. See each entry and the ability-confidence section.

## Quick reference — Mega forms

| Mega form | Mega ability | Regular | Shiny |
|---|---|:---:|:---:|
| **Mega Slowbro** | Shell Armor | **A−*** | **A−*** |
| **Mega Raichu X** | Electric Surge | **C+*** | **B−*** |
| **Mega Raichu Y** | No Guard | **A−*** | **A*** |
| **Mega Blastoise** | Mega Launcher | **B+*** | **A−*** |
| **Mega Pidgeot** | No Guard | **D*** | **D*** |
| **Mega Beedrill** | Adaptability | **B+*** | **A−*** |

Mega grades are conditional (*) on the Tail Crew transformation, stats and ability functioning as documented. A Mega does not separately retain the base species' ability after transformation; the Mega ability is active.

## Individual terminal-evolution analyses

Stat order is **HP / Attack / Defense / Sp. Atk / Sp. Def / Speed**. Ordinary Kanto species use Generation III stats where later generations changed them. Tail Crew uses Generation III type-based categories: Normal, Fighting, Flying, Poison, Ground, Rock, Bug, Ghost and Steel moves use Attack; Fire, Water, Grass, Electric, Psychic, Ice, Dragon and Dark moves use Special Attack. The standard Generation III defensive pairing is Defense versus physical moves and Special Defense versus special moves, but confirm Tail Crew's defensive-side formula in battle. The Tail Crew guide documents 1.5× STAB. Fairy is a later addition and its attacking moves use Special Attack in Tail Crew, as confirmed by the player. Damage and ability implementations can still require in-game testing.

### Nidoqueen

**Best ability:** Sheer Force*  
**Rating:** B regular / B+ shiny  
**Type:** Poison / Ground  
**Pre-Generation VI base stats:** 90 / 82 / 87 / 75 / 85 / 76 — **495 BST**  
**Role:** Bulky attacker / mixed utility

Nidoqueen's 90 HP, 87 Defense and 85 Special Defense give it useful mixed bulk. Poison and Ground are physical types under the Generation III category rules, so its STAB moves of those types use its 82 Attack; its 75 Special Attack supports special coverage instead. Ground typing also grants an Electric immunity.

Sheer Force is the standout candidate if it is obtainable and works normally: it boosts eligible damaging moves with secondary effects while removing those effects. The actual Tail Crew move pool and compatible moves still need testing. Nidoqueen is a useful bulky attacker, but its 76 Speed and overall stat profile keep it below the top offensive tier. The shiny boost improves its stats without making it a fast sweeper.

### Nidoking

**Best ability:** Sheer Force*  
**Rating:** B+ regular / A− shiny  
**Type:** Poison / Ground  
**Pre-Generation VI base stats:** 81 / 92 / 77 / 85 / 75 / 85 — **495 BST**  
**Role:** Fast mixed attacker / coverage breaker

Nidoking is the more offensive counterpart to Nidoqueen. Its 92 Attack, 85 Special Attack and 85 Speed give it a stronger overall offensive spread. Poison- and Ground-type moves are physical under the Generation III category rules, so those STAB moves use its 92 Attack; special coverage draws on its 85 Special Attack. Its broad Generation III coverage potential is a major part of its value.

Sheer Force may turn compatible coverage moves into strong attacks, but that ceiling depends on move availability and correct ability implementation in Tail Crew. The shiny boost improves the Attack, Speed and mixed bulk that matter most. This is one of the better investments in the currently ranked roster, but its A− shiny grade remains provisional until the usable move pool is established.

### Primeape

**Best ability:** Defiant*  
**Rating:** C+ regular / B− shiny  
**Type:** Fighting  
**Base stats:** 65 / 105 / 60 / 60 / 70 / 95 — **455 BST**  
**Role:** Fast attacker

Primeape has a strong 105 Attack and 95 Speed, giving it a useful fast physical-attacker profile. Fighting is physical under the Generation III category rules, so its Fighting STAB uses Attack. The Generation III learnset offers Low Kick and Karate Chop, followed later by Cross Chop (100 BP / 80% accuracy); the exact learn level varies by Gen III game, so Tail Crew's in-game list takes precedence. The player's observed Mega Punch is a Normal-type physical coverage move, not STAB, and should not be mistaken for Primeape's main offensive option. Defiant can punish opposing stat drops, but its value depends on enemy behavior and ability implementation.

The player's Mankey is already shiny, with **20 Attack IV and 23 Speed IV**. Tail Crew's IV guide labels values from 16–25 as "Pretty good"; these are not near-perfect rolls, but they are in exactly the two stats a physical attacker wants. Its eventual Primeape also receives Tail Crew's +10% to all six stats, making this particular specimen a worthwhile progression investment: the shiny bonus improves its already strong 105 Attack / 95 Speed base profile, and its two known IVs reinforce those same roles. It is still a mid-tier option rather than a top-end long-term carry. Primeape is the currently available form being evaluated, not necessarily the long-term endpoint of this line. Annihilape is a Generation IX evolution the player expects to become relevant as Tail Crew continues adding regions; its availability and evolution requirements are not yet confirmed in-game. Do not treat Primeape's C+/B− grade as the final rating for the Mankey line once Annihilape is implemented. The player's shiny Mankey remains a particularly worthwhile investment because it may progress into that future form.

### Slowbro

**Best ability:** Regenerator*  
**Rating:** B+ regular / A− shiny  
**Type:** Water / Psychic  
**Base stats:** 95 / 75 / 110 / 100 / 80 / 30 — **490 BST**  
**Role:** Bulky pivot / defensive utility

Slowbro has 110 Defense, 80 Special Defense and 100 Special Attack. Water and Psychic are special types under the Generation III category rules, so its STAB attacks use Special Attack; assuming Tail Crew retains the standard Generation III defensive pairing, its 110 Defense is its standout protection against physical moves. Regenerator adds valuable sustain when switching is practical. The 30 Speed is a major limitation, so this is a durable pivot rather than a sweeper.

### Slowking

**Best ability:** Regenerator*  
**Rating:** B+ regular / A− shiny  
**Type:** Water / Psychic  
**Base stats:** 95 / 75 / 80 / 100 / 110 / 30 — **490 BST**  
**Role:** Bulky pivot / defensive utility

Slowking shares Slowbro's 100 Special Attack, but shifts its defensive stat spread toward 110 Special Defense rather than 110 Defense. Water and Psychic attacks are special under the Generation III category rules, so 110 Special Defense is the expected defensive matchup stat against those hits under the standard Generation III pairing; Regenerator supports repeated switching and makes it a durable pivot. Like Slowbro, its very low Speed means it should be valued for staying power and role compression, not sweeping.

### Tentacruel

**Best ability:** Clear Body*  
**Rating:** C+ regular / B− shiny  
**Type:** Water / Poison  
**Base stats:** 80 / 70 / 65 / 80 / 120 / 100 — **515 BST**  
**Role:** Fast defensive utility

Tentacruel has a useful 120 Special Defense and 100 Speed. Water is special and Poison is physical under the Generation III category rules, so its Water moves use 80 Special Attack while its Poison moves use 70 Attack. Clear Body offers consistent protection from stat reductions; Liquid Ooze may be a matchup-specific alternative, while Rain Dish depends on weather. The shiny boost helps its bulk and Speed, but its overall damage potential remains unconfirmed.

### Raichu

**Best ability:** Lightning Rod  
**Rating:** B− regular / B shiny  
**Type:** Electric  
**Base stats:** 60 / 90 / 55 / 90 / 80 / 100 — **475 BST**  
**Role:** Fast attacker / Electric utility

Raichu has 90 Attack, 90 Special Attack and 100 Speed, giving it a balanced offensive spread and useful speed. Electric is a special type under the Generation III category rules, so Electric attacks use its 90 Special Attack; Lightning Rod's observed Special Attack boost directly supports that STAB role. Raichu remains relatively frail and its overall BST is modest compared with stronger late-game options.

### Blastoise

**Best ability:** Torrent  
**Rating:** B regular / B+ shiny  
**Type:** Water  
**Base stats:** 79 / 83 / 100 / 85 / 105 / 78 — **530 BST**  
**Role:** Bulky all-rounder

Blastoise has reliable mixed bulk, 83 Attack and 85 Special Attack. Water is a special type under the Generation III category rules, so its Water STAB uses 85 Special Attack; its Attack supports physical coverage. Its 78 Speed is mediocre, but it can take hits and contribute consistent damage. Torrent can strengthen Water attacks at low HP; Rain Dish is a weather-dependent alternative, not an automatic improvement. Blastoise is a dependable all-rounder rather than a specialist that dominates difficult fights.

### Golduck

**Best ability:** Swift Swim*  
**Rating:** C+ regular / B− shiny  
**Type:** Water  
**Base stats:** 80 / 82 / 78 / 95 / 80 / 85 — **500 BST**  
**Role:** Attacker / conditional rain sweeper

Golduck has 95 Special Attack, 82 Attack and 85 Speed. Water is a special type under the Generation III category rules, so its Water STAB uses the stronger 95 Special Attack. Swift Swim can double Speed in rain, but its higher grade depends on Tail Crew offering reliable rain setup and the ability working as expected. Outside rain it is a fairly ordinary 500-BST attacker.

### Gyarados

**Best ability:** Intimidate* (Moxie is the Generation V Hidden Ability candidate)  
**Rating:** C regular / C+ shiny — provisional  
**Type:** Water / Flying  
**Generation III base stats:** 95 / 125 / 79 / 60 / 100 / 81 — **540 BST**  
**Role:** Bulky attacker / Intimidate utility

Gyarados has excellent raw stats for a Kanto evolution: 95 HP, 125 Attack, 100 Special Defense and 81 Speed, for 540 BST. Its Water/Flying typing grants a Ground immunity but creates a 4× Electric weakness and a Rock weakness. Intimidate offers useful switch-in utility; Moxie is the Generation V Hidden Ability candidate and may create a stronger snowball role if Tail Crew includes and implements it.

Its offensive movepool is the problem. The Generation III level-up reference set includes Thrash, Bite, Dragon Rage, Leer, Twister, Hydro Pump, Rain Dance, Dragon Dance and Hyper Beam. None is a damaging Flying-type attack. Under Generation III categories, Water moves are special while Flying moves are physical. Hydro Pump is Water STAB, but it uses Gyarados's poor 60 Special Attack. Thrash and Hyper Beam are physical Normal moves without STAB; Bite (Dark) and Twister (Dragon) are special non-STAB coverage, while Dragon Rage deals fixed damage. Dragon Dance boosts Attack, but the listed level-up set gives that boost no strong physical STAB attack to amplify. This leaves Gyarados with useful bulk, Intimidate and setup potential, but no strong Attack-based STAB route in the listed level-up set. The **C/C+** grades are deliberately provisional until Tail Crew's TM compatibility and in-game move access are checked.

### Fearow

**Best ability:** Sniper*  
**Rating:** C regular / C+ shiny  
**Type:** Normal / Flying  
**Base stats:** 65 / 90 / 65 / 61 / 61 / 100 — **442 BST**  
**Role:** Fast attacker

Fearow has 90 Attack, 61 Special Attack and 100 Speed. Normal and Flying are physical types under the Generation III category rules, so its same-type attacks use 90 Attack rather than 61 Special Attack. Its 100 Speed is useful, but 442 BST and mediocre defenses leave it outclassed by more complete attackers. Sniper only adds meaningful value if Tail Crew provides strong high-critical-hit moves and reliable critical-hit mechanics.

### Pidgeot

**Best ability:** Keen Eye*  
**Rating:** D+ regular / D+ shiny  
**Type:** Normal / Flying  
**Pre-Generation VI base stats:** 83 / 80 / 75 / 70 / 70 / 91 — **469 BST**  
**Role:** Modest fast attacker

Pidgeot has 80 Attack, 70 Special Attack and 91 Speed. Normal and Flying are physical types under the Generation III category rules, so its STAB attacks use 80 Attack; its 70 Special Attack does not strengthen those same-type moves. Its offenses and bulk are unremarkable for a fully evolved Pokémon. Keen Eye prevents accuracy loss but does not give it a meaningful offensive edge.

### Raticate

**Best ability:** Hustle*  
**Rating:** C regular / C+ shiny  
**Type:** Normal  
**Base stats:** 55 / 81 / 60 / 50 / 70 / 97 — **413 BST**  
**Role:** Fast attacker

Raticate has 81 Attack, 50 Special Attack and 97 Speed. Normal is a physical type under the Generation III category rules, so its Normal STAB uses Attack. Hustle may substantially improve its damage if Tail Crew applies the expected Attack boost; that interaction should be confirmed in-game. Raticate is frail and has low overall stats for a terminal evolution; Guts may be more consistent if Tail Crew supports reliable status-orb strategies.

### Beedrill

**Best ability:** Sniper*  
**Rating:** D regular / D+ shiny  
**Type:** Bug / Poison  
**Generation III base stats:** 65 / 80 / 40 / 45 / 80 / 75 — **385 BST**  
**Role:** Frail attacker

Beedrill has 80 Attack, 45 Special Attack, 40 Defense, 75 Speed and only 385 BST. Bug and Poison are physical types under the Generation III category rules, so its STAB moves use Attack; 80 Attack is still modest, and its 40 Defense and 385 BST leave it fragile and underpowered next to stronger terminal evolutions. Sniper is only a major benefit when high-critical-hit moves are available and reliable. Mega Beedrill is a separate and much stronger case.

### Butterfree

**Best ability:** Compound Eyes*  
**Rating:** E regular / E shiny  
**Type:** Bug / Flying  
**Generation III base stats:** 60 / 45 / 50 / 80 / 80 / 70 — **385 BST**  
**Role:** Limited accuracy-sensitive support

Butterfree has 45 Attack, 80 Special Attack, 385 BST and mediocre Speed. Bug and Flying are physical types under the Generation III category rules, so its STAB attacks use only 45 Attack; the 80 Special Attack does not strengthen those moves. Compound Eyes may help accuracy-sensitive support moves, but its low overall stats leave it with little long-term value. Its E grade remains provisional pending Tail Crew-specific damage testing.

### Crobat

**Best ability:** Infiltrator*  
**Rating:** B− regular / B shiny  
**Type:** Poison / Flying  
**Generation III base stats:** 85 / 90 / 80 / 70 / 80 / 130 — **535 BST**  
**Role:** Extremely fast attacker / utility

Crobat has 90 Attack, 70 Special Attack and 130 Speed, supported by solid 85 HP and 80 / 80 defenses. Poison and Flying are physical types under the Generation III category rules, so its same-type attacks use 90 Attack. Its standout is its speed and well-rounded bulk; actual move access and damage still need in-game confirmation.

Infiltrator is the Generation V Hidden Ability candidate and can bypass opposing screens and substitutes; its value depends on how often Tail Crew PvE opponents actually use those effects. Inner Focus is the Generation III regular ability and offers a more straightforward anti-flinch benefit. The best-ability choice and actual Tail Crew access remain provisional. The shiny boost strengthens Crobat's Attack, Speed and bulk, making an already well-rounded line more dependable.

### Golem

**Best ability:** Rock Head*  
**Rating:** C+ regular / B− shiny  
**Type:** Rock / Ground  
**Generation III base stats:** 80 / 110 / 130 / 55 / 65 / 45 — **485 BST**  
**Role:** Bulky attacker / high-Defense profile

Golem has 110 Attack, 130 Defense and 65 Special Defense, alongside only 45 Speed. Rock and Ground are physical types under the Generation III category rules, so its STAB attacks use 110 Attack; under the standard Generation III defensive pairing, 130 Defense helps it take physical hits while 65 Special Defense leaves it vulnerable to special attacks. Ground typing provides an Electric immunity, but it also has severe 4× weaknesses to Water and Grass.

Rock Head is the strongest candidate if Tail Crew retains Golem's Generation III access to Double-Edge: it removes that move's recoil. The move/ability interaction has not yet been confirmed in Tail Crew. Sturdy is the other Generation III regular ability, while Sand Veil is the Generation V Hidden Ability; their actual availability and effects should be checked in the in-game Summary. The shiny bonus improves Golem's stats, but does not fix its low Speed or 4× weaknesses.

### Parasect

**Best ability:** Effect Spore*  
**Rating:** D+ regular / C− shiny  
**Type:** Bug / Grass  
**Generation III base stats:** 60 / 95 / 80 / 60 / 80 / 30 — **405 BST**  
**Role:** Slow attacker / sleep support

Parasect has 95 Attack, 60 Special Attack, only 30 Speed and 405 BST. Bug is physical and Grass is special under the Generation III category rules: Bug STAB uses its strong 95 Attack, while Grass STAB uses its weaker 60 Special Attack. Its main potential saving grace is utility: the Generation III learnset gives Parasect Spore, a 100%-accurate sleep move, as well as Aromatherapy. If Tail Crew retains Spore and allows it to affect the relevant PvE targets, Parasect can contribute useful control.

Effect Spore is its Generation III regular ability candidate and can punish contact attacks with status, although that effect is inherently chance-based. Damp is its Generation V Hidden Ability alternative and may be more useful in encounters where Explosion or Self-Destruct is a threat. Tail Crew's actual ability availability, status rules and Parasect learnset should be verified before treating either choice as settled. The shiny bonus improves its Attack and bulk, but 30 Speed remains a major problem.

## Newly acquired lines — initial ratings (provisional)

### Ditto — pending Transform / ability testing

**Best ability:** Limber (Generation III regular ability); Imposter is the Generation V Hidden Ability candidate  
**Rating:** Pending — no grade until Tail Crew's Transform behavior is tested  
**Type:** Normal  
**Generation III base stats:** 48 / 48 / 48 / 48 / 48 / 48 — **288 BST**  
**Role:** Matchup-dependent Transform utility

Ditto is not a conventional 288-BST attacker. Its Generation III movepool consists solely of Transform, which lets it take on the target's species, types, moves and most battle stats while retaining its own HP. That makes its value depend on the opponent it can copy and the rules Tail Crew uses for transformations. Limber is its Generation III regular ability; Imposter is the Generation V Hidden Ability and can provide automatic Transform on entering battle in the main-series baseline. Do not assume Imposter is implemented or accessible in Tail Crew without checking the Summary and observing a battle. Test both real-time wild fights and turn-based trainer fights before assigning a game-wide grade.

### Venonat line → Venomoth — pending evaluation

**Rating:** Pending Tail Crew move/ability verification  
**Type:** Bug / Poison  
**Terminal form Generation III base stats:** 70 / 65 / 60 / 90 / 75 / 90 — **450 BST**  
**Role candidate:** Fast status utility / special coverage

Venomoth's 90 Special Attack and 90 Speed look useful, but Bug and Poison are physical types in Tail Crew's Generation III category system. Its STAB attacks therefore use only 65 Attack. Its Special Attack is better suited to non-STAB special coverage such as Psychic. Sleep Powder, Stun Spore and other status options may define its value more than its direct STAB damage. Verify the actual Tail Crew learnset, ability access and whether pre-evolution moves need to be retained before assigning a grade.

### Rhyhorn line → Rhydon — pending evaluation

**Rating:** Pending Tail Crew move/ability verification  
**Type:** Ground / Rock  
**Terminal form Generation III base stats:** 105 / 130 / 120 / 45 / 45 / 40 — **485 BST**  
**Role candidate:** Slow physical wallbreaker

Rhydon's 130 Attack, 120 Defense and 105 HP make it a formidable physical attacker under the Generation III categories: both Ground and Rock STAB use Attack. The drawbacks are severe as well: 40 Speed, 45 Special Defense, and 4× weaknesses to Water and Grass. Generation III TM/HM compatibility includes Surf, but Water is special in Tail Crew and Rhydon's 45 Special Attack makes that a poor offensive option. Rhyperior is not included; its evolution was introduced after Generation III. Check actual Tail Crew evolution, ability, and move availability before assigning a grade.

### Exeggcute line → Exeggutor — pending evaluation

**Rating:** Pending Tail Crew move/ability verification  
**Type:** Grass / Psychic  
**Terminal form Generation III base stats:** 95 / 95 / 85 / 125 / 65 / 55 — **520 BST**  
**Role candidate:** Bulky special attacker / status support

Exeggutor has an excellent 125 Special Attack, and both Grass and Psychic are special types under Tail Crew's Generation III category rules, so both STAB types use its strongest offensive stat. Its 95 HP and 85 Defense provide some bulk, but 55 Speed, 65 Special Defense and a 4× Bug weakness are meaningful limitations. Chlorophyll is its Generation III regular ability; Harvest is the Generation V Hidden Ability candidate. Its level-up and pre-evolution status options may be important, so confirm what Tail Crew actually lets it retain after using a Leaf Stone.

### Pinsir — pending evaluation

**Rating:** Pending Tail Crew move/ability verification  
**Type:** Bug  
**Generation III base stats:** 65 / 125 / 100 / 55 / 70 / 85 — **500 BST**  
**Role candidate:** Physical attacker

Pinsir's 125 Attack powers its Bug STAB under the Generation III category rules, while 100 Defense and 85 Speed give it a solid physical profile. Generation III level-up options include Brick Break, Revenge, Submission, Guillotine and Swords Dance; Earthquake is a TM option and Rock Slide is a tutor option where available. Its movepool has useful physical coverage, but its STAB is limited to Bug and it has no evolution in this baseline. Hyper Cutter is the Generation III regular ability; Moxie is the Generation V Hidden Ability candidate. Confirm Tail Crew's actual move and ability availability before assigning a grade.

### Voltorb line → Electrode

**Best ability:** Static* (Soundproof is the other Generation III regular ability; Aftermath is the Generation V Hidden Ability)  
**Rating:** C+ regular / B− shiny — provisional  
**Type:** Electric  
**Terminal form Generation III base stats:** 60 / 50 / 70 / 80 / 80 / 140 — **480 BST**  
**Role:** Very fast special attacker / utility support

Electrode's 140 Speed is exceptional, but its 80 Special Attack is only moderate. Under Tail Crew's Generation III type-based categories, Electric is special, so its Electric STAB uses that 80 Special Attack; it does not benefit from the later move-by-move physical/special split. Generation III level-up access includes Spark (65 BP) at level 21, followed by Self-Destruct, Rollout, Light Screen, Swift, Explosion and Mirror Coat at their listed levels. More importantly, its Generation III TM compatibility includes Thunderbolt (95 BP), Thunder (120 BP) and Shock Wave (60 BP, never misses). Thunderbolt is the most dependable main attack if Tail Crew preserves the reference TM access; Thunder offers more power at lower accuracy, while Shock Wave is a reliable lower-power option.

Electrode's Normal-type attacks are physical and use its 50 Attack, so Self-Destruct and Explosion do not exploit its stronger offensive stat or receive STAB. Explosion's 250-BP reference value still gives it a high-risk emergency burst option, but Tail Crew's exact damage handling needs in-game testing. Its best contribution is likely a very fast Electric attacker that can also provide Light Screen, Thunder Wave (Generation III tutor option), Taunt or Toxic if those options are available in Tail Crew. Dark-type Thief is special under the type-based rules but has only 40 BP and no STAB, so its coverage is limited.

Static is the leading ability choice because its contact-triggered paralysis provides recurring utility, and the player has directly observed Static paralyzing Electric-types in Tail Crew. Soundproof is matchup-specific; Aftermath is a more conditional Hidden Ability because it only punishes a contact move that knocks Electrode out. Ability access and exact in-game move availability still need confirmation. The C+ / B− grades are deliberately provisional: exceptional Speed and useful support give Electrode a defined niche, but moderate Special Attack, narrow offensive coverage and only average bulk keep it below stronger Electric attackers such as Raichu. The player's Voltorb level, nature, IVs and Pokédex shiny odds remain unrecorded.

These three evolutionary lines now have first-pass game-wide grades. The grades use Generation III Kanto stats and move compatibility as the reference baseline, but Tail Crew's own TM availability, displayed abilities and battle performance still need in-game confirmation. The grades should be revisited if Tail Crew's actual move lists differ.

### Clefairy line → Clefable

**Best ability:** Unaware* (Cute Charm is the Generation III regular-ability option)  
**Rating:** C+ regular / B− shiny — provisional  
**Type:** Fairy (official Tail Crew update confirms Clefairy/Clefable use their official-game typing)  
**Terminal form Generation III base stats:** 95 / 70 / 73 / 85 / 90 / 60 — **473 BST**  
**Role:** Bulky special coverage / setup control

Clefable is confirmed as pure Fairy by Tail Crew's official announcement, so its defensive profile now follows Fairy's official matchups: it resists Fighting, Bug and Dark, is immune to Dragon, and is weak to Poison and Steel. Its 95 HP, 90 Special Defense and 73 Defense give it useful mixed bulk, while 85 Special Attack is respectable rather than exceptional. Its Generation III TM compatibility is the real attraction: it includes Calm Mind and broad special coverage such as Ice Beam, Thunderbolt, Psychic, Flamethrower and SolarBeam. If Tail Crew preserves those TM options, Clefable can threaten a wide range of targets and use Calm Mind to improve its special offense and special bulk. Its 60 Speed remains a limitation. Fairy-type attacks use Special Attack in Tail Crew, and the Fairy Feather boosts Fairy moves. Clefable's defensive Fairy typing is confirmed, but an accessible damaging Fairy move for this line has not yet been established.

Moonlight is useful recovery, and the player has directly observed it as a Fairy-type status move in Tail Crew. The official update now confirms Clefable itself is Fairy-type, not merely that Moonlight has Fairy typing. Meteor Mash is a Generation III Clefairy level-up move (100 BP / 85% accuracy); if learned before evolving, it provides a strong physical Steel attack, but it uses Clefable's modest 70 Attack and is not Fairy STAB. Unaware is the strongest ability candidate when opponents use stat boosts, but its Hidden Ability availability and effect need confirmation. Do not assume Magic Guard is available: it is a later-added ordinary ability outside the established Generation III regular-ability baseline.

### Sandshrew line → Sandslash

**Best ability:** Sand Rush* (conditional on reliable Sandstorm access; Sand Veil is the Generation III regular ability)  
**Rating:** B− regular / B shiny — provisional  
**Type:** Ground  
**Terminal form Generation III base stats:** 75 / 100 / 110 / 45 / 55 / 65 — **450 BST**  
**Role:** Physical Ground attacker / physical wall

Sandslash has 100 Attack and 110 Defense, giving it a strong physical profile, but its 65 Speed and 55 Special Defense are real limitations. Ground is physical under the Generation III category rules, so Earthquake uses its 100 Attack and receives STAB. Generation III TM compatibility also includes Sandstorm, Brick Break, Iron Tail and Rock Tomb. The important synergy is that Sandslash can set its own Sandstorm and then exploit Sand Rush: its 65 base Speed effectively becomes 130 while the weather is active. That gives it a credible self-contained setup-and-sweep role instead of relying entirely on team support.

This is why Sandslash rises above the other two new catches: it combines a strong 100-BP STAB attack, high Defense, and a weather ability that can patch its biggest weakness. It still has only 55 Special Defense, and spending a turn to establish Sandstorm can be costly; the **B− regular / B shiny** grades are conditional on Tail Crew preserving Sand Rush, Sandstorm access and their expected effects. If Sand Rush is unavailable or fails to work as expected, its practical grade should fall back toward C+.

### Ekans line → Arbok

**Best ability:** Intimidate*  
**Rating:** C regular / C+ shiny — provisional  
**Type:** Poison  
**Terminal form Generation III base stats:** 60 / 85 / 69 / 65 / 79 / 80 — **438 BST**  
**Role:** Intimidate utility / physical coverage attacker

Arbok's Generation III TM compatibility gives it a functional attack set: Sludge Bomb is a 90-BP Poison attack that uses Attack and receives STAB, while Earthquake provides 100-BP physical coverage. Its level-up utility also includes Glare and Haze, and Intimidate can weaken an opponent on entry. Those are legitimate tools, but 85 Attack, 80 Speed, 60 HP and 438 BST leave it with limited raw power and bulk compared with more complete attackers.

Arbok is therefore a utility pick rather than a standout sweeper. It can contribute with Poison STAB, coverage and Attack reduction, but its overall stat ceiling is modest. Intimidate is the preferred Generation III regular-ability candidate; Shed Skin is a useful alternative, while Unnerve is the Generation V Hidden Ability candidate. The **C regular / C+ shiny** grades assume Tail Crew preserves Sludge Bomb and Earthquake compatibility and the expected Intimidate effect; those details still need in-game confirmation.

## Newly acquired lines — initial ratings (provisional)

The newly acquired Oddish, Abra, Bellsprout, Meowth, Doduo, Gastly and Cubone lines now have separate terminal-form grades. The Oddish line branches into two distinct final forms, so Vileplume and Bellossom are rated separately. Ratings use Generation III Kanto stats, Generation III move categories and the established Generation V Hidden Ability baseline. Tail Crew's exact TM compatibility, ability access and battle effects still require in-game confirmation.

### Vileplume

**Best ability:** Chlorophyll* (Effect Spore is the Generation V Hidden Ability candidate)  
**Rating:** C+ regular / B− shiny — provisional  
**Type:** Grass / Poison  
**Generation III base stats:** 75 / 80 / 85 / 100 / 90 / 50 — **480 BST**  
**Role:** Bulky Grass special attacker / status utility

Vileplume is the more offensive Oddish evolution. Its 100 Special Attack powers Grass STAB, while 85 Defense, 90 Special Defense and 75 HP give it respectable bulk. Grass moves are special under Generation III categories, but Poison moves are physical: Sludge Bomb receives STAB yet uses Vileplume's 80 Attack, not its 100 Special Attack. The Generation III reference movepool includes Petal Dance, Giga Drain, SolarBeam, Stun Spore and Aromatherapy; it can also retain pre-evolution utility such as Sleep Powder if learned before evolving. Sunny Day plus Chlorophyll is a potentially useful pairing: Chlorophyll doubles Speed in sunlight, allowing Vileplume to overcome its poor 50 base Speed while sun is active. Tail Crew's actual move compatibility and Chlorophyll effect should be checked before relying on a self-set Sunny Day strategy.

Grass / Poison gives Vileplume useful resistances, including Fairy, Fighting, Water and Electric, but it is weak to Fire, Flying, Ice and Psychic. Its Grass STAB is its strongest consistent offensive route; Poison STAB is much less impressive offensively under the old type-based categories because its Attack is only 80. This is a useful specialist with status and sun utility, not a top-tier sweeper. The shiny +10% helps its stats but does not remove the Speed and coverage limitations.

### Bellossom

**Best ability:** Chlorophyll* (Healer is the Generation V Hidden Ability candidate)  
**Rating:** C regular / C+ shiny — provisional  
**Type:** Grass  
**Generation III base stats:** 75 / 80 / 85 / 90 / 100 / 50 — **480 BST**  
**Role:** Specially bulky Grass attacker / sun utility

Bellossom has the same 480 BST as Vileplume, but shifts 10 points from Special Attack into Special Defense: 90 Special Attack and 100 Special Defense. Grass is special under Generation III categories, so its Grass STAB uses 90 Special Attack. Its Generation III move references include Magical Leaf (60 BP, never misses), Petal Dance, SolarBeam, Giga Drain and Stun Spore; Sleep Powder is a pre-evolution move to preserve if learned before evolving. It can use Sunny Day with Chlorophyll as a potential self-contained Speed strategy, although the setup turn and Tail Crew's implementation need testing.

Pure Grass typing avoids Vileplume's Psychic weakness and resists Ground, but it loses the Poison typing's resistance to Fairy and gains weaknesses to Bug and Poison. Bellossom also lacks Poison STAB; Sludge Bomb, if Tail Crew retains the TM compatibility, is physical and uses its 80 Attack without STAB. Compared with Vileplume, Bellossom is the more specially bulky but less offensively powerful branch. Its role is niche and its 50 base Speed remains poor outside sun, which keeps it below Vileplume in the provisional rankings.

### Alakazam

**Best ability:** Magic Guard* (Generation V Hidden Ability candidate; Synchronize and Inner Focus are the Generation III regular-ability options)  
**Rating:** B+ regular / A− shiny — provisional  
**Type:** Psychic  
**Generation III base stats:** 55 / 50 / 45 / 135 / 85 / 120 — **490 BST**  
**Role:** Extremely fast special attacker / setup sweeper

Alakazam is the clear strongest long-term investment among these new lines offensively. Its 135 Special Attack and 120 Speed are exceptional, and Psychic is special under the Generation III type-category system, so its Psychic STAB attacks use its strongest stat. The Generation III level-up set includes Psybeam, Future Sight, Calm Mind and Psychic, while Recover and Reflect add useful sustain and team support. Its TM list includes Psychic and Shock Wave, giving it at least one special Electric coverage option if Tail Crew preserves the compatibility. Do not count Shadow Ball as strong coverage: Ghost is physical under Generation III categories, so Shadow Ball uses Alakazam's poor 50 Attack. Focus Punch is also physical and similarly mismatched. Elemental punches appear in some Generation III breeding/tutor references, but they should not be assumed available in Tail Crew unless they appear on its in-game move list.

The downside is extreme frailty: 55 HP and 45 Defense mean many physical hits can threaten it, and its Psychic typing is weak to Bug, Ghost and Dark. Magic Guard is the strongest ability candidate if Tail Crew includes and implements the Generation V Hidden Ability; otherwise Synchronize or Inner Focus are the established Generation III regular-ability options. Alakazam's impressive Speed and Special Attack give it a real top-tier offensive role, but its fragility and uncertainty around evolution access and coverage keep the initial grade at B+ / A− rather than assuming it dominates every matchup. Confirm how Tail Crew handles Kadabra's trade evolution (for example, whether a Link Stone or another item is required) before planning around the final form.


### Doduo line → Dodrio

**Best ability:** Early Bird* (Run Away is the alternate Generation III ability)  
**Rating:** C+ regular / B− shiny — provisional  
**Type:** Normal / Flying  
**Base stats:** 60 / 110 / 70 / 60 / 60 / 100 — **460 BST**  
**Role:** Fast physical attacker

Dodrio has a strong **110 Attack and 100 Speed**, making it a more powerful long-term bird than Fearow's 90 Attack while keeping the same base Speed. Both Normal and Flying are physical under Tail Crew's Generation III category rules, so both STAB types use Dodrio's 110 Attack. The Generation III learnset includes **Tri Attack** and **Drill Peck** as its main same-type attacks; Drill Peck is a later level-up option in the reference learnsets, so confirm Tail Crew's displayed level and availability before planning around it.

The drawback is its modest bulk: 60 HP, 70 Defense and 60 Special Defense leave it vulnerable when it cannot move first. Run Away is helpful for escaping wild encounters, while Early Bird reduces sleep duration; neither provides a direct offensive multiplier. Dodrio is a straightforward fast attacker and a sensible upgrade over an unevolved Spearow, but its frailty and limited defensive utility keep it in C rather than B overall. The shiny +10% stat bonus improves its offense and survivability enough for a provisional **B− shiny** grade.

### Bellsprout line → Victreebel

**Best ability:** Chlorophyll* (Gluttony is the Generation V Hidden Ability candidate)  
**Rating:** C+ regular / B− shiny — provisional  
**Type:** Grass / Poison  
**Base stats:** 80 / 105 / 65 / 100 / 60 / 70 — **480 BST**  
**Role:** Mixed Grass/Poison attacker and conditional sun sweeper

Victreebel has a useful mixed offensive spread: **105 Attack and 100 Special Attack**. Under Tail Crew's Generation III type categories, Poison attacks are physical and use its 105 Attack, while Grass attacks are special and use its 100 Special Attack. That lets it make meaningful use of both STAB types rather than relying on one attacking stat. Its Generation III level-up references include Razor Leaf and Sleep Powder; Sludge Bomb would be an appealing physical Poison STAB option if Tail Crew preserves its TM compatibility.

Victreebel trades some of Vileplume's defensive comfort for more Attack and Speed: it has 70 Speed against Vileplume's 50, but only 65 Defense and 60 Special Defense. Chlorophyll can help patch its Speed under sun, although reliable sun setup and the ability's Tail Crew implementation still need testing. It is the more offensively flexible branch, while Vileplume is the safer bulky choice. The combination of dual attacking stats, useful status access and a conditional Speed tool supports **C+ / B− shiny**, pending in-game move and ability verification.

### Meowth line → Persian

**Best ability:** Limber* (Generation III regular ability; do not assume later Technician access)  
**Rating:** C regular / C+ shiny — provisional  
**Type:** Normal  
**Base stats:** 65 / 70 / 60 / 65 / 65 / 115 — **440 BST**  
**Role:** Very fast utility attacker

Persian's **115 Speed** is its defining asset. It can act before many opponents and use its speed for utility, but its 70 Attack is only moderate and its 60/65 defensive stats make it fragile. Normal is physical under the Generation III category rules, so Normal STAB uses Attack; its 65 Special Attack does not improve those moves. Dark coverage such as Bite or Faint Attack is special in this ruleset, but it is non-STAB and uses the lower 65 Special Attack.

Limber's paralysis immunity is useful, particularly on a fast Pokémon that wants to preserve its turn advantage, but it does not improve damage. Technician was added to Persian after Generation III, so it should not be treated as part of Tail Crew's ordinary ability baseline unless the in-game Summary explicitly confirms it. Persian is a fast utility option rather than a high-damage carry. Its speed gives it a niche, but low Attack and frailty keep the grade at **C / C+ shiny**.

### Growlithe line → Arcanine

**Best ability:** Intimidate* (Flash Fire is the alternate Generation III ability; Justified is the Generation V Hidden Ability candidate)  
**Rating:** B+ regular / A− shiny — provisional  
**Type:** Fire  
**Base stats:** 90 / 110 / 80 / 100 / 80 / 95 — **555 BST**  
**Role:** Bulky mixed attacker with strong utility

Arcanine is one of the better-rounded Kanto final evolutions, with **110 Attack, 100 Special Attack, 95 Speed and 90 HP**. Fire is special under Tail Crew's Generation III type-category rules, so its Fire STAB uses 100 Special Attack rather than 110 Attack. It can still exploit its strong Attack for physical coverage: **Extreme Speed** is a notable Generation III level-up move, although it is Normal-type and therefore non-STAB. This mixed profile makes Arcanine more flexible than a one-stat attacker.

Intimidate is the preferred general-purpose ability because it reduces the opposing side's Attack on entry; Flash Fire can instead create a Fire immunity and boost Arcanine's Fire moves after absorbing one. Which is better depends on the encounter, but Intimidate is the more broadly useful default. Arcanine's combination of strong stats, useful bulk, speed and ability utility supports **B+ regular / A− shiny**. The exact Tail Crew move access, ability availability and ability effects still need in-game confirmation.

### Vulpix line → Ninetales

**Best ability:** Drought* (Generation V Hidden Ability candidate; Flash Fire is the Generation III regular ability)  
**Rating:** B− regular / B shiny — provisional  
**Type:** Fire  
**Base stats:** 73 / 76 / 75 / 81 / 100 / 100 — **505 BST**  
**Role:** Fast special utility / conditional sun setter

Ninetales has a useful **100 Speed and 100 Special Defense**, but only **81 Special Attack**. Fire is a special type under Tail Crew's Generation III categories, so its Fire STAB relies on that comparatively modest Special Attack. The major reason to consider Ninetales is **Drought**: as a Generation V Hidden Ability candidate, it can provide automatic sun, strengthening Fire attacks and supporting compatible teammates if Tail Crew implements the weather effect normally. Flash Fire is the ordinary Generation III alternative and provides a Fire immunity plus a conditional boost to Fire moves.

Ninetales is not a raw offensive upgrade over Arcanine: it has lower overall stats and much weaker direct damage potential without sun. Its Speed, special bulk and possible team-wide weather role give it a distinct niche, though. The **B− / B shiny** grade assumes Drought is obtainable and works as expected in Tail Crew; without that ability or reliable sun value, its grade would be closer to C range. Check its displayed ability before committing a Fire Stone or major resources.

### Drowzee line → Hypno

**Best ability:** Insomnia* (Generation III regular ability; Inner Focus is the Generation V Hidden Ability candidate)  
**Rating:** C+ regular / B− shiny — provisional  
**Type:** Psychic  
**Base stats:** 85 / 73 / 70 / 73 / 115 / 67 — **483 BST**  
**Role:** Specially bulky Psychic utility / status support

Hypno's standout stat is **115 Special Defense**, backed by 85 HP. That gives it a genuine special-wall profile, especially against special attackers that cannot exploit its Bug, Ghost or Dark weaknesses. Its offensive stats are much less impressive: only **73 Special Attack and 67 Speed**. Psychic is special under Tail Crew's Generation III category rules, so its Psychic STAB uses that modest 73 Special Attack. It is not a second Alakazam; it is a slower, bulkier utility option.

Hypno's Generation III level-up reference includes **Hypnosis**, **Confusion**, **Headbutt**, **Poison Gas**, and eventually **Psychic** at level 35 in the FireRed/LeafGreen learnset. It can also learn **Calm Mind** by TM, which could improve its Special Attack and Special Defense together if Tail Crew preserves the compatibility and stat-boost effect. Most interestingly, the Generation III TM list includes **TM46 Thief** for Hypno. Dark is a special type under Tail Crew's system, so Thief would use Hypno's 73 Special Attack and hit Psychic-types super effectively; its 40 BP is modest, but it supplies a type of coverage Alakazam lacks in the player's observed move options. Verify that Tail Crew actually offers Thief to Drowzee/Hypno before planning around it.

Insomnia prevents sleep and is the established Generation III regular ability. Inner Focus is the Generation V Hidden Ability candidate and prevents flinching, but its exact availability and Tail Crew implementation are unconfirmed. Hypno's excellent special bulk, Hypnosis utility, Calm Mind potential and possible Thief coverage make it a useful specialist, but its slow pace and limited damage keep it at **C+ regular / B− shiny** rather than a stronger general-purpose attacker. The shiny +10% stat bonus helps its bulk and modest offense, but does not remove the Speed limitation.

### Diglett line → Dugtrio

**Best ability:** Arena Trap* (Sand Veil is the alternate Generation III ability; Sand Force is the Generation V Hidden Ability candidate)  
**Rating:** C+ regular / B− shiny — provisional  
**Type:** Ground  
**Base stats:** 35 / 80 / 50 / 50 / 70 / 120 — **405 BST**  
**Role:** Extremely fast Ground attacker / potential trapper

Dugtrio's identity is **120 Speed**. It outspeeds a huge share of the roster and can get its physical Ground STAB in before an opponent has a chance to retaliate. Ground is physical under Tail Crew's Generation III type categories, so its STAB attacks use 80 Attack. Its low 35 HP and 50 Defense are serious drawbacks, however; Dugtrio is not built to absorb hits, and its 70 Special Defense only provides modest protection against special attacks. It should be treated as a fast attacker or revenge killer, not a durable Ground-type replacement for Nidoking.

The Generation III learnset includes **Dig** and eventually **Earthquake** (level 41 in the reference learnset), with **Magnitude** available earlier on Diglett. Dugtrio can also use useful coverage such as Rock Slide by tutor and Rock Tomb / Aerial Ace by TM if Tail Crew preserves those compatibilities. Return is a physical Normal option, but it does not receive STAB. The exact Tail Crew learnset and TM/tutor access still need in-game confirmation.

**Arena Trap** is the preferred ability candidate because it can prevent grounded opponents from fleeing or switching, potentially giving Dugtrio a useful control niche. That value depends on how Tail Crew handles trapping in wild and trainer encounters. Sand Veil is more conditional on sandstorm, while Sand Force is the Generation V Hidden Ability candidate and would improve Ground, Rock and Steel attacks during sand if available. Without verified ability access or a reliable sand team, Dugtrio's strongest consistent asset is its Speed rather than a special ability combination.

Dugtrio's 405 BST and very poor bulk keep it below bulkier Ground attackers such as Nidoking and Sandslash, but its exceptional Speed and useful Ground STAB justify **C+ regular / B− shiny** as a provisional grade. Tail Crew's +10% shiny stat bonus helps its fragile HP and Defense as well as its Speed and Attack, but it does not transform Dugtrio into a Pokémon that can safely take hits.

### Mr. Mime

**Best ability:** Technician* (Generation V Hidden Ability candidate; Soundproof is the Generation III regular ability)  
**Rating:** B regular / B+ shiny — provisional  
**Type:** Psychic / Fairy  
**Base stats:** 40 / 45 / 65 / 100 / 120 / 90 — **460 BST**  
**Role:** Fast special utility / specially bulky support attacker

Mr. Mime has a useful combination of **100 Special Attack, 120 Special Defense and 90 Speed**. Its 40 HP and 65 Defense make its physical bulk poor, but it is much more comfortable against special attackers. Psychic is special under Tail Crew's Generation III type categories, and Fairy attacks are also confirmed to use Special Attack in Tail Crew. This gives Mr. Mime a strong attacking-stat fit for either type if it can access damaging Fairy moves. However, the Generation III baseline learnset is primarily Psychic and Normal utility; do not assume modern Fairy attacks such as Dazzling Gleam or Moonblast are available just because Tail Crew updated its typing. Its confirmed baseline Psychic options include Confusion, Psybeam and Psychic.

The new Psychic/Fairy defensive typing is a meaningful upgrade over the original pure-Psychic reference. It resists Fighting by **4×** and is immune to Dragon. Bug and Dark are **neutral overall**, because Psychic's weakness to those types cancels Fairy's resistance. It is weak to Poison, Ghost and Steel, while Psychic attacks are resisted by Psychic. The Dragon immunity and exceptional Fighting matchup give Mr. Mime a distinct defensive niche, although 40 HP and 65 Defense mean it should still avoid physical attacks.

Its Generation III learnset is unusually useful for support: **Light Screen, Reflect, Encore, Substitute, Barrier, Trick and Baton Pass** are all part of the reference level-up pool. This gives it tools beyond simply attacking, including dual screens and disruption. Technician is the Generation V Hidden Ability candidate and could boost low-base-power moves such as Confusion (50 BP) and DoubleSlap (15 BP per hit), but it does not boost stronger attacks such as Psybeam (65 BP) or Psychic (90 BP). Soundproof is the established Generation III regular ability; Filter is a later-added ordinary ability and is not assumed under Tail Crew's older ordinary-ability data baseline.

Mr. Mime is not as immediately threatening as Alakazam: Alakazam has 135 Special Attack and 120 Speed, while Mr. Mime trades that offensive ceiling for 120 Special Defense, useful support moves and much better defensive typing. Its limited HP and physical Defense prevent it from being a true wall, but its mixed utility and strong special profile support **B regular / B+ shiny**. The shiny bonus improves its offense and both defensive sides, though its HP stat remains low in absolute terms. These grades remain provisional until Tail Crew's exact Fairy move access and displayed abilities are checked.


### Gastly line → Gengar

**Best ability:** Levitate* (the Generation III regular ability and the ability named in Tail Crew's own documentation as a Gengar example; Cursed Body is the Generation V Hidden Ability candidate)  
**Rating:** B regular / B+ shiny — provisional  
**Type:** Ghost / Poison  
**Generation III base stats:** 60 / 65 / 60 / 130 / 75 / 110 — **500 BST**  
**Role:** Fast special coverage attacker / status utility

Gengar has an excellent **130 Special Attack, 110 Speed and 500 BST**, but its offensive typing needs to be judged through Tail Crew's Generation III category system. Both Ghost and Poison are physical types, so its Ghost- and Poison-type STAB moves—including Shadow Punch, Shadow Ball and Sludge Bomb—use only **65 Attack**, not its 130 Special Attack. This is a major mismatch: do not evaluate Gengar as though it were a modern special Ghost attacker with powerful special Ghost STAB.

Its strength instead comes from special coverage and utility. Generation III compatibility includes **Psychic, Thunderbolt and Giga Drain**, all of which use Gengar's 130 Special Attack under Tail Crew's categories, although none receives STAB. The level-up reference also provides **Hypnosis, Confuse Ray, Dream Eater and Destiny Bond**; Dream Eater is a strong special option when the target is asleep. These give Gengar useful coverage and disruption, but actual Tail Crew TM access and learnset details should be checked before committing resources.

Ghost / Poison provides valuable defensive immunities to **Normal and Fighting**. Levitate adds a **Ground immunity**, making it an unusually useful switch-in profile; the combined typing is still vulnerable to Psychic, Ghost and Dark. Its 60 HP, 60 Defense and 75 Special Defense are only moderate, so the immunities matter more than raw bulk. Levitate is the preferred general-purpose ability candidate; Cursed Body is the Generation V Hidden Ability candidate, but its Tail Crew availability and effect are unconfirmed.

The **B regular / B+ shiny** grades recognize Gengar's exceptional special offense, Speed, coverage and three potential immunities, while keeping it below Alakazam because its STAB attacks are mismatched to its strongest attacking stat and its bulk is limited. The shiny +10% bonus improves its Special Attack, Speed and survivability, but does not fix the STAB mismatch. Gastly evolves into Haunter at level 25 in the Generation III reference; Haunter's usual trade evolution into Gengar should be checked in Tail Crew rather than assuming the Link Stone or another trade-style method applies.



### Cubone line → Marowak

**Best ability:** Lightning Rod* (Rock Head is the alternate Generation III regular ability; Battle Armor is the Generation V Hidden Ability candidate)  
**Rating:** C+ regular / B− shiny — provisional, **not assuming Thick Club**  
**Type:** Ground  
**Generation III base stats:** 60 / 80 / 110 / 50 / 80 / 45 — **425 BST**  
**Role:** Slow physical Ground attacker / physical wall / Electric immunity

Marowak has a useful **110 Defense** and a solid Ground typing, but its offensive ceiling depends heavily on its held item. Ground is physical under Tail Crew's Generation III categories, so Earthquake and other Ground STAB use its **80 Attack**. That is serviceable rather than exceptional, while 45 Speed makes Marowak slow and 60 HP limits how much its Defense can accomplish. Its 80 Special Defense is respectable, but its 50 Special Attack should not be treated as a meaningful secondary attacking stat.

The major question is **Thick Club**. In the standard games, this species-specific item doubles Cubone's and Marowak's Attack. If Tail Crew makes Thick Club obtainable and preserves that effect, Marowak's effective offensive profile changes dramatically; its 80 base Attack would function like 160 before other modifiers. That could justify a substantially higher grade, potentially around B+/A− depending on the actual damage implementation and move access. Thick Club is **not confirmed** in the player's current Tail Crew discoveries, so the baseline C+ / B− grades deliberately do not assume it.

The Generation III reference movepool gives Marowak useful physical options such as **Bonemerang** and **Earthquake**, with Rock coverage such as Rock Slide available through the appropriate tutor reference. Tail Crew's actual level-up list, tutor access and TM compatibility should be checked in-game before planning its moveset. Lightning Rod is the preferred ability candidate because an Electric immunity is useful defensively; Tail Crew has shown a Special Attack boost when Lightning Rod activates on Pikachu, but Marowak's 50 Special Attack makes that offensive boost less valuable. Rock Head is an alternative if Tail Crew offers Marowak a worthwhile recoil move; Battle Armor is the Generation V Hidden Ability candidate and its availability/effect remain unconfirmed.

Marowak's high Defense and Ground STAB give it a real role, but low Speed, middling Attack without Thick Club and limited special offense keep it in the **C+ regular / B− shiny** range for now. Revisit this immediately if Thick Club is found or its effect is confirmed.


### Hitmonlee

**Best ability:** Reckless* (Limber is a reliable alternative)  
**Rating:** B regular / B+ shiny — provisional  
**Type:** Fighting  
**Base stats:** 50 / 120 / 53 / 35 / 110 / 87 — **455 BST**  
**Role:** Physical Fighting attacker

Hitmonlee benefits from physical Fighting STAB, high Attack and decent Speed. Its Gen III reference movepool includes High Jump Kick and Brick Break; Reckless may boost eligible recoil/crash moves if implemented normally. Limber prevents paralysis. Low HP and Defense limit its durability despite strong Special Defense. Unlike Hitmonchan, it does not depend on special elemental punches for its offensive identity. The player obtained Hitmonlee from the Fighting Dojo. Ability and move implementation remain provisional.

## Individual Mega analyses

Mega stats are listed in HP / Attack / Defense / Sp. Atk / Sp. Def / Speed order. The original Generation VI Mega forms below use their Generation VI stat spreads. Mega Raichu X/Y are later *Legends: Z-A* forms and use their Generation IX-era spreads instead; Tail Crew's guide confirms the forms are available but does not publish the numerical stats, so check the in-game comparison if it differs.

### Mega Slowbro

**Mega ability:** Shell Armor  
**Rating:** A−* regular / A−* shiny  
**Type:** Water / Psychic  
**Base stats:** 95 / 75 / 180 / 130 / 80 / 30 — **590 BST**  
**Role:** Exceptional high-Defense Mega / bulky attacker

Mega Slowbro's 180 Defense and 130 Special Attack give it an impressive raw stat profile. Water and Psychic are special types under the Generation III category rules, so its STAB attacks use 130 Special Attack; 180 Defense is an outstanding raw defensive stat and, under the standard Generation III pairing, protects it against physical moves. Shell Armor prevents critical hits, complementing its defensive profile. Its 30 Speed and restricted Mega access keep it from being a universal top-tier choice, but it is one of the strongest stat spreads in this guide.

### Mega Raichu X

**Mega ability:** Electric Surge  
**Rating:** C+* regular / B−* shiny  
**Type:** Electric  
**Base stats:** 60 / 135 / 95 / 90 / 95 / 110 — **585 BST**
**Role:** Fast Mega with a high-Attack stat profile

Mega Raichu X has 135 Attack and 110 Speed, but only 90 Special Attack. Electric is a special type under the Generation III category rules, so its Electric STAB uses 90 Special Attack; the 135 Attack only helps physical coverage. Electric Surge may strengthen its Electric attacks, but its main STAB stat is still much lower than Mega Raichu Y's. These stats use the *Legends: Z-A* Mega Raichu X spread, not a Generation VI Mega spread.

### Mega Raichu Y

**Mega ability:** No Guard  
**Rating:** A−* regular / A* shiny  
**Type:** Electric  
**Base stats:** 60 / 100 / 55 / 160 / 80 / 130 — **585 BST**
**Role:** Fast Mega with a high-Special-Attack stat profile

Mega Raichu Y has 160 Special Attack and 130 Speed. Electric is a special type under the Generation III category rules, so its same-type Electric moves use its high 160 Special Attack. No Guard improves the reliability of moves that would otherwise risk missing. Its 55 Defense is a major physical vulnerability, while Mega Evolution access remains restricted to supported battle modes. These stats use the *Legends: Z-A* Mega Raichu Y spread, not a Generation VI Mega spread.

### Mega Blastoise

**Mega ability:** Mega Launcher  
**Rating:** B+* regular / A−* shiny  
**Type:** Water  
**Base stats:** 79 / 103 / 120 / 135 / 115 / 78 — **630 BST**  
**Role:** Bulky attacker / pulse specialist

Mega Blastoise has 135 Special Attack and strong mixed defenses. Water is a special type under the Generation III category rules, so its Water STAB uses 135 Special Attack. Mega Launcher boosts qualifying pulse moves, adding a move-specific offensive benefit. Its 78 Speed keeps it from sweeping naturally, but it can be a strong bulky attacker when its compatible moves are available. Mega access restrictions prevent treating it as an answer to every PvE mode.

### Mega Pidgeot

**Mega ability:** No Guard  
**Rating:** D* regular / D* shiny  
**Type:** Normal / Flying  
**Base stats:** 83 / 80 / 80 / 135 / 80 / 121 — **579 BST**  
**Role:** Fast Mega with uneven offensive stats

Mega Pidgeot has 135 Special Attack, 121 Speed and only 80 Attack. Normal and Flying are physical types under the Generation III category rules, so its same-type attacks use 80 Attack—not its impressive 135 Special Attack. No Guard can still make inaccurate moves reliable, but it does not fix the mismatch between Mega Pidgeot's largest offensive stat and its Normal/Flying STAB. Its 579 BST is the Generation VI Mega spread, 110 points above Tail Crew's Generation III Pidgeot baseline of 469.

### Mega Beedrill

**Mega ability:** Adaptability  
**Rating:** B+* regular / A−* shiny  
**Type:** Bug / Poison  
**Base stats:** 65 / 150 / 40 / 15 / 80 / 145 — **495 BST**  
**Role:** Very fast Mega attacker

Mega Beedrill has 150 Attack and 145 Speed. Bug and Poison are physical types under the Generation III category rules, so its STAB attacks use its exceptional 150 Attack; Adaptability can further strengthen those same-type attacks if Tail Crew retains its expected effect. The 40 Defense is a severe liability, and Mega Evolution is unavailable in open-world real-time fights and server-run boss battles. Within supported turn-based battles and PvP, it has a promising offensive profile. Its 495 BST is the Generation VI Mega spread, 110 points above Tail Crew's Generation III Beedrill baseline of 385.

## Mega forms included

The currently documented Mega forms for these tracked lines are Mega Slowbro (Shell Armor), Mega Raichu X (Electric Surge), Mega Raichu Y (No Guard), Mega Blastoise (Mega Launcher), Mega Pidgeot (No Guard), and Mega Beedrill (Adaptability). They are rated separately above. Do not merge alternate forms such as Raichu X and Raichu Y.

## Ability confidence and next verification

- Best-ability selections marked with an asterisk are provisional where Tail Crew's exact displayed ability slots, access conditions or effects have not been confirmed. The in-game Summary must override conventional main-series references.
- Tail Crew has been observed to omit some later-added ordinary ability slots (for example, Tangled Feet on Pidgey and Anger Point on Mankey) while providing Hidden Abilities.
- Pikachu's Hidden Ability Lightning Rod was directly observed with an effect description: Electric moves are drawn to the Pokémon, deal no damage, and boost its Special Attack. This observed stat boost does not establish how other move damage is calculated.
- Other Hidden Ability effects and exact roll/access rules should be confirmed in Tail Crew before treating their grades as final.
- Some ratings depend on unverified move access or battle implementation, especially Sheer Force, Swift Swim, Sniper, Mega Launcher and Mega abilities.

## Mega access and battle-mode limitation

Tail Crew's Mega guide says Mega Evolution unlocks after all eight Kanto Gym Badges. A Key Stone costs 50,000 coins and each species' Mega Stone costs 300,000 coins at a Poké Mart. Mega Evolution works once per battle in turn-based wild, trainer/story and ranked PvP battles, but not in open-world real-time fights or server-run boss battles. Check the current official guide before relying on these details after updates.

## Team-building note

These grades describe game-wide individual viability. For team building, combine roles, resistances, and coverage rather than selecting only the highest letter grade. A Pokémon with a D or E grade may still be useful during progression, for collection goals, or in a narrow matchup; those uses do not make it a strong long-term investment.

## Sources and assumptions

- [Tail Crew type matchups](https://tailcrew.com/articles/type-matchups) — documents Generation III type-based attacking-stat categories and 1.5× STAB for legacy types; its listed type set predates Tail Crew's later Fairy addition, so Fairy's attacking category remains unconfirmed.
- [Tail Crew held items explained](https://tailcrew.com/articles/held-items-explained) — confirms Light Ball doubles both Pikachu's Attack and Special Attack.
- [Tail Crew Mega Evolution guide](https://tailcrew.com/articles/mega-evolution-guide) — lists Mega forms and Mega rules.
- [Pokémon Champions Mega abilities](https://www.serebii.net/pokemonchampions/megaabilities.shtml) — reference for Mega ability assignments.
- [Generation VI Mega stats](https://pokemondb.net/pokedex/stats/gen6) — reference for original Mega spreads, including Mega Beedrill, Mega Pidgeot, Mega Blastoise and Mega Slowbro.
- [Legends: Z-A Mega Dimension stats](https://www.serebii.net/legendsz-a/dlc-megaevolutions.shtml) — reference for later Mega Raichu X/Y spreads.
- [Pokémon base stats, Generations II–V]
- [Clefable Generation III stats and moves](https://www.serebii.net/pokedex-rs/036.shtml) — Clefable's 473 BST and historical Gen III data.
- [Sandslash Generation III stats](https://marriland.com/pokedex/sandslash/gen-3/) — Generation III base spread and evolution information.
- [Arbok Generation III stats and abilities](https://pokemechanics.app/ruby-sapphire/arbok/) — Generation III base spread and regular abilities.
- [Vileplume Generation III learnset](https://pokemondb.net/pokedex/vileplume/moves/3) — Generation III level-up moves and TM compatibility.
- [Bellossom Generation III learnset](https://pokemondb.net/pokedex/bellossom/moves/3) — Generation III level-up moves, pre-evolution moves and TM compatibility.
- [Alakazam Generation III learnset](https://pokemondb.net/pokedex/alakazam/moves/3) — Generation III level-up moves, TM compatibility and category examples.
- [Generation V Hidden Abilities list](https://bulbapedia.bulbagarden.net/wiki/List_of_Pok%C3%A9mon_with_released_Hidden_Abilities_%28Gen_V%29) — Vileplume's Effect Spore, Bellossom's Healer and Alakazam's Magic Guard candidates.
- [Golem Generation III learnset](https://bulbapedia.bulbagarden.net/wiki/Golem_%28Pok%C3%A9mon%29/Generation_III_learnset) — reference for Double-Edge access and Rock Head synergy.
- [Gyarados Generation III learnset](https://bulbapedia.bulbagarden.net/wiki/Gyarados_%28Pok%C3%A9mon%29/Generation_III_learnset) — reference for its Kanto-era level-up moves.
- [Dodrio Generation III stats and abilities](https://www.serebii.net/pokedex-rs/085.shtml) and [Dodrio Generation III learnset](https://bulbapedia.bulbagarden.net/wiki/Dodrio_%28Pok%C3%A9mon%29/Generation_III_learnset) — reference for its 460 BST, Run Away/Early Bird and Tri Attack/Drill Peck access.
- [Victreebel Generation III stats and abilities](https://www.serebii.net/pokedex-rs/071.shtml) and [Victreebel Generation III learnset](https://pokemondb.net/pokedex/victreebel/moves/3) — reference for its mixed attacking stats, Chlorophyll and level-up moves.
- [Persian Generation III stats and ability](https://www.smogon.com/dex/rs/pokemon/persian/) and [Persian Generation III learnset](https://pokemondb.net/pokedex/persian/moves/3) — reference for its 440 BST, Limber and learnset.
- [Arcanine Generation III stats and abilities](https://www.smogon.com/dex/rs/pokemon/arcanine/) and [Arcanine Generation III learnset](https://bulbapedia.bulbagarden.net/wiki/Arcanine_%28Pok%C3%A9mon%29/Generation_III_learnset) — reference for its 555 BST, Intimidate / Flash Fire and Extreme Speed.
- [Ninetales Generation III stats](https://www.serebii.net/pokedex-rs/038.shtml) and [Ninetales ability data](https://pokemondb.net/pokedex/ninetales) — reference for its 505 BST, Flash Fire and Drought Hidden Ability candidate.
- [Hypno Generation III stats, abilities and learnset](https://poketrainervault.com/ruby-sapphire-emerald/pokedex/97/) and [Hypno Generation III learnset](https://bulbapedia.bulbagarden.net/wiki/Hypno_%28Pok%C3%A9mon%29/Generation_III_learnset) — reference for its 483 BST, Insomnia, Psychic moves, Calm Mind and Thief TM compatibility.
- [Dugtrio Generation III stats and abilities](https://rotomlabs.net/dex/ruby-sapphire/dugtrio), [Diglett Generation III learnset](https://bulbapedia.bulbagarden.net/wiki/Diglett_%28Pok%C3%A9mon%29/Generation_III_learnset) and [Dugtrio Generation III learnset](https://bulbapedia.bulbagarden.net/wiki/Dugtrio_%28Pok%C3%A9mon%29/Generation_III_learnset) — reference for its 405 BST, 120 Speed, Arena Trap / Sand Veil and Ground moves.
- [Mr. Mime FireRed/LeafGreen stats, ability and trade details](https://rotomlabs.net/dex/firered-leafgreen/mr-mime) — reference for its 460 BST, Soundproof and Route 2 trade. [Generation III learnset](https://pokemondb.net/pokedex/mr-mime/moves/3) — reference for Confusion, Psybeam, Psychic, screens, Encore and other utility moves.
- [Official Pokémon Mr. Mime Pokédex](https://www.pokemon.com/us/pokedex/122) — current Psychic/Fairy typing and present-day ability list. Tail Crew's ordinary ability pool remains based on Generation III, so Filter is not assumed as an ordinary ability; Technician is the Generation V Hidden Ability candidate.
- [Gengar Generation III learnset and TM compatibility](https://pokemondb.net/pokedex/gengar/moves/3) — reference for its level-up moves and access to Psychic, Thunderbolt, Giga Drain, Shadow Ball and Sludge Bomb.
- [Gengar Pokédex data](https://pokemondb.net/pokedex/gengar) — reference for its Ghost/Poison typing, 500 BST, Levitate and evolution line.
- [Marowak Generation III stats and abilities](https://www.serebii.net/pokedex-rs/105.shtml) and [Marowak Generation III learnset](https://bulbapedia.bulbagarden.net/wiki/Marowak_(Pok%C3%A9mon)/Generation_III_learnset) — reference for its 425 BST, abilities and physical Ground moves.
- [Thick Club](https://bulbapedia.bulbagarden.net/wiki/Thick_Club) — reference for the item doubling Cubone/Marowak's Attack in the standard games; Tail Crew availability and implementation remain unverified.
- [Parasect Generation III learnset](https://bulbapedia.bulbagarden.net/wiki/Parasect_%28Pok%C3%A9mon%29/Generation_III_learnset) — reference for Spore and support moves.
- [Tail Crew friendship guide](https://tailcrew.com/articles/friendship-guide) and [evolution guide](https://tailcrew.com/articles/how-evolution-works) — Crobat's friendship evolution and Graveler's Link Stone evolution.
- Hidden Ability names are listed as conventional reference data and are not all verified in Tail Crew's own UI.
- Tail Crew-specific player observations and unresolved hypotheses are recorded in [README.md](README.md).

## Shiny hunting rankings

For line-by-line shiny hunt priorities, see [Shiny Hunting Rankings.md](Shiny%20Hunting%20Rankings.md). That file ranks evolutionary lines by their base odds and the practical value of their terminal shiny form; it is not a second per-stage viability list.
