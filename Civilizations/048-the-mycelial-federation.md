# Daily Surprise Civ V #048 — The Mycelial Federation

**Date:** 2 December 2026
**Leader:** The First Hypha
**Capital:** Deepweave
**Motto:** Everything is connected. Especially lunch.
**Theme:** Sentient underground fungal networks
**Victory focus:** Growth / Science
**Complexity:** 2/5
**Target:** BNW + Community Patch v151, human-only (Playable=1, AIPlayable=0).
**Status:** Archived; implementation and gameplay unverified.

## Premise
A network of sentient fungi discovered that humans had invented roads and regarded this as an impressive, if primitive, imitation of mycelium. The Federation rewards connected settlements, not conquest or forest ownership.

## UA — Common Mycelium
Each owned non-capital city connected to the current capital by the engine's city-connection system receives +2 Food and +1 Science per turn. Maximum one bonus per city. Roads, railroads and harbor connections qualify whenever the engine recognizes them; international trade routes alone do not. Capital excluded. No free roads or maintenance discounts. Evaluate at owner-turn reconciliation; changes may lag until next check.

## UU — Spore Vanguard (Scout replacement)
Clone installed CP v151 Scout, including all promotions, terrain movement behavior, prerequisites, combat restrictions and upgrade path. Base cost and strength unchanged; base sight +1; base movement unchanged. Add a unique free promotion with +10% general defense (DefenseMod), no attack bonus; promotion retained on eligible upgrades, intrinsic sight bonus lost. No extra healing or spawning.

## UB — Nutrient Exchange (Granary replacement)
Retain installed CP v151 Granary cost, maintenance, prerequisites, food and resource effects, specialist slots and other properties. Add +1 Science and +1 Production per turn permanently. No connection requirement for UB. No extra food storage or growth percentage.

## Strategy and balance
Ancient: explore with Vanguards, settle compactly and build Nutrient Exchanges. Classical: connect settlements when road maintenance is affordable. Medieval onward: maintain network redundancy, use population for science; coastal connections are valid. Weaknesses: road upkeep, vulnerable connections, no happiness or offensive bonus. A six-city empire with all six UBs and five connected satellites receives +10 Food, +11 Science and +6 Production per turn before ordinary modifiers. Capital alone with UB receives +1 Science/+1 Production. All flat yields and modifiers unchanged on Marathon; normal engine construction scaling. Estimated strengths: growth 4/5, science 4/5, domination 2/5; not simulated.

## Implementation
Identifiers: CIVILIZATION_MYCELIAL_FEDERATION, LEADER_FIRST_HYPHA, TRAIT_COMMON_MYCELIUM, UNIT_SPORE_VANGUARD, PROMOTION_SPORE_DEFENSE, BUILDING_NUTRIENT_EXCHANGE, BUILDING_DUMMY_MYCELIAL_CONNECTION.
SQL/XML: register civ/leader and class overrides, clone active Scout and Granary plus associated tables, Units.BaseSightRange +1, Unit_FreePromotions and UnitPromotions.DefenseMod=10 (verify installed schema), Building_YieldChanges for UB. Lua: GameEvents.PlayerDoTurn, enumerate owned cities, exclude current capital, use Player:IsCapitalConnectedToCity(city) after confirming signature and harbor semantics in installed CP v151. Set one hidden nonconstructible dummy building with +2 Food/+1 Science when eligible, zero otherwise; reconcile all cities on ownership changes or at recipient turn, including non-civ owners for cleanup. No persistent ledger needed. Do not use straight-line distance or trade-route count as a proxy. If the connection API is unavailable, exact UA is blocked until an equivalent engine query is verified. No custom DLL or mandatory Vox Populi. Fungal network is thematic; no actual underground map layer. Owner-turn sampling can lag and must be tested against yield processing order.

## Acceptance tests
Capital excluded; isolated satellite zero; road-connected satellite +2 Food/+1 Science; rail and harbor connections follow engine; international trade route alone zero; pillage/disconnection removes dummy at next check; reconnection never stacks; capital relocation and capture cleanup; save/load; Scout sight/defense/upgrade; Granary baseline retained; Marathon no double scaling. Test six-city example and non-civ capture. No runtime testing performed.

## Lore and diplomacy
Greeting: “Welcome. We have already met your roots.”
War: “Your road network has been classified as compost.”
Attacked: “You have declared war on a surface symptom.”
Trade: “We offer nutrients. Please stop calling them leftovers.”
Defeat: “You conquered the mushroom. The rest of us are still here.”

City names: Deepweave, Sporehaven, Rootjunction, Underbloom, Nutrient Basin, Hyphal Crossing.
Art: gold-rimmed branching white hyphae emblem on dark plum; colors #38243F and #E7DCC4, gold #C5A052. Leader portrait a luminous fungal collective, unit flag branching filament, 1024×768 Dawn of Man showing a forest floor and imagined network below.
