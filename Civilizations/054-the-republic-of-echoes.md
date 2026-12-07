# Daily Surprise Civ V #054 — The Republic of Echoes

**Date:** 8 December 2026
**Leader:** First Listener Vela Reson
**Capital:** Reverberation
**Theme:** Acoustic fantasy / military logistics
**Victory focus:** Domination / Culture
**Complexity:** 1/5 — SQL/XML
**Target:** BNW + CP v151; Playable=1, AIPlayable=0.
**Status:** Archived; implementation and gameplay unverified.

## Premise
A mountain society discovers that orders shouted into its valleys return several seconds later. It mistakes this for an exceptionally efficient chain of command and builds a republic around acoustic signalling. Every parliamentary vote is counted once, despite vigorous lobbying by the echoes.

## UA — Orders Across the Valley
All newly created land melee and gunpowder combat units receive the existing Drill I promotion (+15% combat strength in rough terrain in stock BNW; preserve active CP v151 promotion behavior). This includes trained, purchased and gifted units only insofar as the native trait free-promotion mechanism grants it; do not retrofit captured units or implement extra Lua. Promotion persists on upgrade according to native rules, does not stack with itself, and does not grant XP. Exclude mounted, ranged, siege, naval, air and civilian combat classes. Use Trait_FreePromotionUnitCombats with UNITCOMBAT_MELEE and UNITCOMBAT_GUN, verify actual identifiers and table in installed database. Native promotion prerequisites and terrain classification apply.

## UU — Resonance Corps (Longswordsman replacement)
Clone all active CP v151 Longswordsman stats, cost, movement, sight, resource requirements, prerequisites, upgrades and baseline promotions. Add existing Shock I promotion (+15% combat strength in open terrain in stock BNW; preserve CP behavior). It persists on upgrade under native rules. No extra base strength, movement or XP. The UA also grants Drill I to this unit if its combat class is melee. The two promotions apply to their respective terrain categories, not a universal +30%.

## UB — Echo Chamber (Amphitheater replacement)
Clone all active CP v151 Amphitheater stats, cost, maintenance, prerequisites, Great Work slots and baseline yields. Add +1 Culture and +1 Production per turn, flat. No extra slots, tourism or percentage modifiers.

## Strategy and balance
Early melee units are stronger on rough terrain; prioritize hills and forests for tactical engagements, but do not assume the bonus is determined by the attacker's tile. Medieval Resonance Corps is flexible across terrain categories. Echo Chambers support policy progression and infrastructure. Six chambers yield +6 Culture and +6 Production per turn; twelve yield +12 each. No science, happiness, growth or gold bonuses. Native promotion availability may accelerate access to later promotions; test this as a balance consideration. Skill floor 2/10, ceiling 6/10 (design estimates). Marathon: all flat yields and promotion modifiers unchanged; native costs scale normally.

## Implementation and tests
Identifiers CIVILIZATION_ECHOES, LEADER_VELA_RESON, TRAIT_ORDERS_VALLEY, UNIT_RESONANCE_CORPS, BUILDING_ECHO_CHAMBER. Use Traits, Trait_FreePromotionUnitCombats, Unit_FreePromotions, Building_YieldChanges and civilization class override tables. Clone baseline associated rows, not merely primary unit/building records. Verify CP v151 schema, combat class identifiers, actual Drill I/Shock I values, native trait grant timing and promotion prerequisites. No Lua, VP or custom DLL intended. If native trait table is missing, report blocker rather than silently change mechanics. No actual acoustic propagation, delayed orders, or sound-based visibility is simulated. Test trained/purchased/gifted/captured units, class exclusions, upgrades, no duplicate promotion, rough/open combat preview, chamber yields and slots, capture, save/load, Marathon and human-only selection. No gameplay testing performed.

## Lore and art
Greeting: “Welcome to Reverberation. Welcome to Reverberation.”
War: “We have issued the order. You will hear it shortly.”
Attacked: “Was that an invasion or the previous invasion?”
Trade: “One offer only. Ignore the second one.”
Defeat: “We surrender. That was not a second surrender.”
Cities: Reverberation, Second Voice, Farwall, Returnnote, Hollow Peak, Aftertone.
Colors: midnight violet #40345F, copper #B87948, gold #C6A15B. Gold-rimmed icon: concentric sound waves between mountains; UU icon: horn and sword; UB icon: circular stone theatre; unit flag: three arcs; leader portrait: Vela with ceremonial horn; 1024×768 Dawn of Man: mountain amphitheatre at sunrise.
