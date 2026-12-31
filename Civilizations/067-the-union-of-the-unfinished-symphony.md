# Daily Surprise Civ V #067 — The Union of the Unfinished Symphony

**Date:** 1 January 2027  
**Motto:** *The final movement belongs to everyone.*  
**Leader:** Grand Conductor Vivienne Fermata (fictional)  
**Capital:** Overture  
**Theme:** Musical fantasy; decentralised cultural infrastructure and military morale  
**Victory focus:** Culture / Diplomacy; defensive military secondary  
**Power spike:** Renaissance–Industrial  
**Complexity:** 3/5 — Moderate  
**Target:** Civilization V BNW + Community Patch v151; SQL/XML/Lua only; human-only (`Playable=1`, `AIPlayable=0`)  
**Status:** Archived design; implementation and gameplay unverified.

## Premise

A federation of orchestral city-states attempted to compose a single national symphony. Every city insisted on writing a separate movement, and the finale has been delayed for centuries. The conductor is the head of state; the annual budget is approved in four-four time. A declaration of war is called an unexpectedly aggressive tempo change.

## UA — Every City a Movement

Starting at Acoustics, each owned city displaying at least one Great Work of Music in an occupied music-specific Great Work slot gains **+4 Gold and +2 Production per turn**. Binary per city: two or more works in the same city add no further UA yield. No empire cap; at most one eligible city per displayed work. Music from any creator or civilization qualifies; empty slots, Art, Writing, Artifacts and concert tours do not. Puppets qualify; resisting and razing cities do not. No direct Tourism or Culture modifier, no free Great Musicians, no change to native Great Work yields or theming. Eligibility sampled during owner-turn reconciliation; no instantaneous adjustment promised.

| Distribution of six music works | Eligible cities | UA Gold | UA Production |
|---|---:|---:|---:|
| Six in one city (if slots permit) | 1 | 4 | 2 |
| Two in each of three cities | 3 | 12 | 6 |
| One in each of six cities | 6 | 24 | 12 |

## UU — Processional Guard (Musketman replacement)

Clone installed CP v151 Musketman and its associated rows. Add **20 base Production cost**, grant existing **Morale** promotion (stock BNW +15% Combat Strength, retain native CP magnitude and upgrade rules; verify). No extra copy of Morale from Heroic Epic; same promotion ID. All other native stats unchanged. Reference stock BNW: cost 150 -> 170, Combat 24 -> 24, Movement 2, Sight 2, no ranged attack or strategic resource, Gunpowder, obsolete at Rifling, upgrades to Rifleman; ordinary Faith eligibility/cost inherited (stock 300 if eligible), not discounted. Native maintenance and other rules unchanged. Morale should persist through eligible upgrades under native rules. No aura, healing, adjacent-unit buff or new concert mission.

## UB — Civic Concert Hall (Opera House replacement)

Clone installed CP v151 Opera House plus all dependent rows. Reduce base Production cost by **40** (stock 200 -> 160), add **+1 base Culture per turn** (stock 1 -> 2). Maintenance 1 Gold, one Great Work of Music slot, no specialist slots, Acoustics, Amphitheater prerequisite; inherit these and all other CP baseline effects including class prerequisites for Hermitage and Museum. No free work, extra slot, or theming bonus. Works when empty; UA requires actual displayed music. If installed baseline cost <=40, fail validation rather than setting a nonpositive cost.

## Strategy and balance

Ancient–Classical: normal economic development; Medieval: prepare Amphitheaters and pursue Acoustics. Renaissance: build Musicians' Guild, work musician slots, construct Halls, distribute works across cities rather than hoard in capital; train Guards when needed. Industrial onward: weigh more hosted music against native concert tours and any theming bonuses; defend the collection and pursue cultural victory or diplomacy with the Gold. Eight Halls with four cities hosting music give +16 Gold, +8 Production and +8 Culture compared with baseline, before modifiers, and cost 320 fewer base hammers in total. Scarcity of works, late activation and opportunity cost of concert tours limit scaling. No direct Science, Food or Happiness advantage. All permanent yield and percentage modifiers unchanged on Marathon; construction costs use native speed scaling. The stock Hall is 480 and Guard 510 at 300% construction/training scaling, subject to actual CP baseline and rounding.

## Implementation pointers

Identifiers: CIVILIZATION_UNFINISHED_SYMPHONY, LEADER_VIVIENNE_FERMATA, TRAIT_EVERY_CITY_A_MOVEMENT, UNIT_PROCESSIONAL_GUARD, BUILDING_CIVIC_CONCERT_HALL, BUILDINGCLASS_DUMMY_SYMPHONY, BUILDING_DUMMY_SYMPHONY.

Register civilization, leader and trait with class overrides (Civilization_UnitClassOverrides and Civilization_BuildingClassOverrides), localization, art and city names. Clone baseline rows including relational effects, no global mutations. Units.Cost += 20; add existing PROMOTION_MORALE through Unit_FreePromotions, verify promotion semantics. Buildings.Cost -=40 and add 1 Culture through Building_YieldChanges (verify installed Culture schema). Preserve Music slot and original prerequisites.

At initialization cache building definitions with the native music-specific GreatWorkSlotType and positive GreatWorkCount; verify exact identifiers in installed database. For each city in GameEvents.PlayerDoTurn, require owning civ and Team:IsHasTech(TECH_ACOUSTICS), not resistance or razing. For each actual present music-slot building (city:GetNumBuilding(buildingID)>0), read its BuildingClass ID and zero-based slots 0..GreatWorkCount-1 using city:GetBuildingGreatWork(classID, slot). A nonnegative valid work index means occupied; stop at first occupied music slot. Avoid duplicate classes and read the actual present building definition, including unique replacements and wonders. Music-only native slots suffice to identify qualifying works; if another mod allows mixed works in these slots, validate actual work class using verified APIs or declare incompatibility. Never scan guessed Great Work indices. Set city:SetNumRealBuilding(dummyID, desired) to 1 or 0, only if different. Dummy provides +4 Gold and +2 Production in Building_YieldChanges. Unbuildable, maintenance-free, no slots, no capture retention; remove from captured cities and non-Union cities (validate CityCaptureComplete signature and use owner-turn fallback). No persistent state; reconstruct from slots after load. No full-map scan or per-unit loop. Complexity proportional to cities times cached music building types.

Engine limitations: no national composition editor, audible custom soundtrack, concert-routing mechanic or automatic redistribution of works. UA uses actual existing music slots; slot queries and sentinel, capture event, turn ordering, dummy behavior and native Morale stacking/upgrade must be verified in actual v151. If slot APIs are absent, do not silently count all Great Works. No custom DLL or mandatory Vox Populi. Native BNW references: https://civilopedia.app/civilization/5/brave-new-world/en-US/buildings/building-opera-house/ ; https://civilopedia.app/civilization/5/brave-new-world/en-US/units/unit-musketman/ ; https://civilopedia.app/civilization/5/brave-new-world/en-US/promotions/promotion-morale/ ; base UI callsites for slot API: https://github.com/rashadnaqeeb/Civ-V-Access/blob/main/docs/llm-docs/lua-api/City.md . These do not certify v151 execution.

## Acceptance tests (proposed, not run)

- Before Acoustics or with empty music slots: no UA; Writing/Art/Artifacts alone: no UA.
- One displayed music work: +4 Gold/+2 Production. Two in same city: same bonus. Two separate cities: +8 Gold/+4 Production.
- Transfer last work to another city: move bonus at reconciliation; transfer one of two works: old city retains bonus.
- Foreign-origin work in native music slot qualifies; concert tour alone does not.
- Puppet qualifies; resistance/razing excluded. Capture removes obsolete bonus; recapture reconciles. Repeated callbacks and reload never stack.
- Concert Hall empty: +1 Culture over baseline, 40 fewer base hammers, same slot and class prerequisites; filling it activates UA.
- Guard gets one native Morale, including when trained in Heroic Epic city; upgrade retains where legal. Other units and civilizations unchanged.
- Marathon costs scaled once; UA unchanged. Verify native production and yield settlement timing.

## Lore and diplomacy

Greeting: “Welcome. We were expecting you on the third beat.”  
Trade: “Your offer is acceptable, but could you repeat it in B-flat?”  
War: “You have forced us into an allegro furioso.”  
Denouncement: “Your national anthem is in the wrong key.”  
Defeat: “The orchestra will now observe an extremely long rest.”

City names: Overture, Crescendo, Counterpoint, Fermata, Brasshaven, Adagio, Cadenza, Final Movement (provisional). Colours: Midnight Plum #362B50, Copper Rose #B96E69, Imperial Gold #C6A15B. Icon: gold-rimmed conductor's baton crossing a musical staff; UU: ceremonial infantry with a drum; UB: concert pavilion; dawn of man 1024x768: multiple city orchestras linked by a luminous staff.

## Distinctness

Compared against all 66 indexed themes, including #044 Forgotten Names (per-artifact Science/Culture, not binary city music Gold/Production) and #039 Mercy Marches (healing-focused). Exact name search in three Wacky Civ repositories returned no matches; not an exhaustive mechanic audit of independent mods or unarchived concepts.
