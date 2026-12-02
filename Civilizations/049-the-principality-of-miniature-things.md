# Daily Surprise Civ V #049 — The Principality of Miniature Things

**Date:** 3 December 2026  
**Leader:** Prince Pip the Magnificent (Actual Size)  
**Capital:** Littleton  
**Theme:** Fantasy / miniature craftsmanship  
**Motto:** Everything worth building is worth building smaller.  
**Complexity:** 1/5 — vanilla-style SQL/XML  
**Victory focus:** Science / Culture; compact infrastructure  
**Target:** BNW + Community Patch v151; Playable=1, AIPlayable=0  
**Status:** Archived; implementation and balance unverified.

## Premise
A nation of obsessive model makers whose royal palace fits inside a display cabinet. Their engineers specialize in ordinary buildings rather than monumental projects. Their armies are normal-sized; the models are not.

## UA — Economies of Small Scale
+10% Production towards ordinary buildings in all cities. Wonders (world and national), units, projects, processes and purchases receive no unique discount. Use the engine's native building production modifier, following its actual building eligibility; verify national wonder exclusion specifically. If native behavior includes national wonders, use the explicitly documented engine behavior rather than pretending exclusion works; do not ship until discrepancy is approved or corrected. The bonus is additive with other applicable production modifiers, not a 10% cost reduction. It remains +10% on all game speeds.

## UU — Pocket Surveyor (Scout replacement)
Retains active CP v151 Scout combat strength, movement, production cost, technology, resource requirements, normal promotions and upgrade path. Adds +1 intrinsic sight range. No combat bonus, no extra movement, no free experience. Intrinsic sight disappears on upgrade. Earlier exploration and safer reconnaissance, not a military power spike.

## UB — Cabinet of Curiosities (Library replacement)
Retains active CP v151 Library cost, maintenance, prerequisites, normal population-based Science and all other baseline effects and slots. Adds +1 flat Culture and +1 flat Science per turn. No additional specialist slots, Great Work slots or percentage modifiers. Normal capture and building-class conversion rules apply.

## Strategy and balance
Early: use surveyors to identify strong settlement sites, build Libraries early and develop infrastructure. Middle: invest the construction advantage into economic buildings, not Wonders directly. Late: the flat Library yields become less significant, but building production remains useful. No special Happiness, combat, growth or direct Wonder production bonus. Six Cabinets yield +6 Science and +6 Culture per turn before ordinary modifiers. A city with 20 eligible base Production and no other modifiers gets 22 Production toward eligible buildings; a 100-cost building takes five turns at either 20 or 22 production from zero progress, ignoring overflow, illustrating rounding. The advantage is useful over repeated construction rather than guaranteed to save a turn on each building. Balance is a design estimate, not a simulation.

## Implementation
Identifiers: CIVILIZATION_MINIATURE_THINGS, LEADER_PRINCE_PIP, TRAIT_SMALL_SCALE, UNIT_POCKET_SURVEYOR, BUILDING_CABINET_CURIOSITIES.
Use Traits.BuildingProductionModifier=10 if present in installed v151 schema (verify actual column and scope). Use Units.BaseSightRange baseline +1, Building_YieldChanges for flat Science and Culture, Civilization_UnitClassOverrides and Civilization_BuildingClassOverrides. Clone installed Scout and Library rows and all relevant dependent rows, preserve ordinary promotions and upgrades. No gameplay Lua intended. If the trait column is unavailable or its scope differs, inspect v151 before claiming exact compatibility; do not substitute a global production bonus. No mandatory Vox Populi or additional DLL. Actual unit model scale, tile size and city size are unchanged; no engine miniature-world simulation. Game speed scales normal costs only, not flat yields or percentage.

## Acceptance tests
Compare ordinary building production at equal base production, world and national wonders, units, projects, processes and gold purchases. Test Scout sight on unobstructed terrain, upgrade and ordinary promotions. Test Library yields at multiple populations, city capture and conversion, save/reload and Marathon costs; no duplicate bonuses. Verify human-only selection. Test additive modifier interaction and overflow. No runtime tests have been performed.

## Diplomacy
Greeting: “Welcome to Littleton. Please mind the palace. It is on the table.”
War: “We have prepared a scale model of your defeat.”
Attacked: “You stepped on the foreign ministry!”
Trade: “We can offer you a magnificent bridge. Assembly required.”
Defeat: “Our surrender is enclosed in this tiny envelope.”

## Art
Deep teal #214C50, ivory #F0E5C9, gold #C6A15B. Gold-rimmed circular emblem of a tiny palace under a magnifying glass; unit flag a miniature compass; leader a proud prince beside a model city; 1024×768 Dawn of Man showing a vast workshop filled with tiny monuments. City names: Littleton, Halfscale, Thimblecourt, Pocketborough, Minikin, Smallminster.

*Design archive only; no implementation or gameplay verification claimed.*
