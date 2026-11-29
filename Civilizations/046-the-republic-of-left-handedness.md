# Daily Surprise Civ V #046 — The Republic of Left-Handedness

**Date:** 30 November 2026  
**Leader:** President Sinistra Quill  
**Capital:** Counterclockwise  
**Motto:** The other way is also a way.  
**Theme:** Absurd comedy; a republic of unconventional craftsmen  
**Victory focus:** Production / Culture  
**Complexity:** 1/5 — vanilla-style  
**Target:** BNW + Community Patch v151; human-only (Playable=1, AIPlayable=0).  
**Status:** Archived; implementation and gameplay unverified.

## Premise
A guild of left-handed artisans founded a republic after the royal scissors monopoly refused to manufacture a reversed pair. Its schools teach alternative techniques, its workshops produce mirrored tools, and its military insists that every drill can be performed from the other side. The theme is fictional and does not imply real handedness determines ability.

## UA — Contrary by Design
Every city receives **+1 Production and +1 Culture from its Palace**, if present, and **+1 Production from its Workshop**, including class replacements. These are additive flat yields, not percentages. Normally only the capital has a Palace. No free buildings, no actual handedness tracking. A six-city empire with one Palace and six Workshops receives +7 Production and +1 Culture per turn before modifiers.

## UU — Reverse Guard (Spearman replacement)
Retain all active CP v151 Spearman statistics, prerequisites, resources, abilities and upgrade path, except base production cost is **90% of baseline, rounded to nearest integer**, and the unit receives **+10% defense against melee attacks** through a unique promotion. The promotion persists through upgrades. No attack bonus, extra movement or additional anti-mounted modifier. If the installed schema does not support a melee-only defensive modifier, use the explicitly approved design fallback of **+10% general defense** (not cumulative); disclose which is used. General defense is the safer default implementation, including ranged defense, with no offensive benefit.

## UB — Mirror School (Library replacement)
Retain all active CP v151 Library stats, cost, maintenance, prerequisites, slots and yields. Add **+1 Culture per turn** and **+1 Production per turn**. No extra Science modifier or specialist slots. Bonuses are permanent while the building exists.

## Strategy and balance
Ancient: use cheaper Spearmen to defend expansion, then build Mirror Schools to improve early infrastructure and policy progress. Medieval: Workshops add a modest production advantage. Later: convert the broad but flat bonuses into wonders, infrastructure or cultural development. Six cities with Mirror Schools and Workshops and one Palace yield +13 Production and +7 Culture per turn before modifiers. No direct late-game multiplier, growth bonus or extra tourism. Wide play benefits but pays ordinary expansion costs. All flat yields and percentages unchanged on Marathon; normal engine production-cost scaling applies once.

## Implementation
Identifiers: CIVILIZATION_LEFT_HANDEDNESS, LEADER_SINISTRA_QUILL, TRAIT_CONTRARY_BY_DESIGN, UNIT_REVERSE_GUARD, PROMOTION_REVERSE_GUARD, BUILDING_MIRROR_SCHOOL.
Use civilization and leader registration, class overrides, clone active CP v151 Spearman and Library rows and associated tables. For UA use Trait_BuildingClassYieldChanges if present and functioning in installed CP v151; otherwise use owner-turn Lua with exact 0/1 hidden dummy buildings for Palace and Workshop class presence, cleaning on capture and capital relocation. For UU use Unit_FreePromotions and a verified melee-only defensive column if available; otherwise use UnitPromotions.DefenseMod if supported, for the documented general-defense fallback. Do not invent a directional combat hook. Set promotion unavailable for ordinary selection and retain on upgrade. Use Building_YieldChanges for UB. No mandatory VP or custom DLL. SQL-only is the preferred route, not a verified guarantee. No actual left/right combat direction or handedness exists in BNW.

## Acceptance tests
Palace relocation; Workshop and replacement detection; captured cities and cleanup; Library baseline yields and unique conversion; Spearman cost and anti-mounted bonus preservation; melee/ranged attack and defense tests to verify selected promotion behavior; upgrade persistence; save/load; Standard and Marathon cost scaling; no duplicate bonuses.

## Diplomacy
Greeting: “Welcome! Shake with whichever hand you like. We have finally legislated that.”
War: “We shall approach from the direction your manuals forgot.”
Attacked: “They have brought right-handed scissors. Mobilise the reserves.”
Trade: “Our tools are excellent. Your instructions may be upside down.”
Defeat: “We were right all along. Metaphorically.”

## Art
Gold-rimmed circular emblem of a mirrored quill and scissors; indigo #303B70 and copper #C58A55; leader portrait of a fictional guild president; unit flag and 1024×768 Dawn of Man workshop scene. No artwork generated.
