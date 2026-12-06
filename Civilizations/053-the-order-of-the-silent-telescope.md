# Daily Surprise Civ V #053 — The Order of the Silent Telescope

**Date:** 7 December 2026
**Leader:** Astronomer-General Iona Parallax
**Capital:** Zenith
**Theme:** Science fiction / astronomy
**Victory focus:** Science / Culture
**Complexity:** 3/5 — turn-based Lua
**Target:** BNW + Community Patch v151; Playable=1, AIPlayable=0.
**Status:** Archived; implementation and gameplay unverified.

## Premise
An order of astronomers mistakes a distant repeating radio signal for a request to remain quiet. Its cities observe the sky in coordinated shifts. The signal eventually turns out to be their own malfunctioning equipment, but the research programme continues.

## UA — The Long Observation
At each owner-turn callback, count owned non-resistant cities with a completed Observatory-class building. If at least two qualify, grant the capital +2 Science per qualifying city, capped at +12 Science (six cities). Otherwise zero. Capital must exist and not be in resistance. Puppets qualify; capital may count if eligible. Sample once per turn; no instant recalculation on construction or sale. No mountain requirement beyond the native Observatory building. No direct technology unlocks or one-off grants.

## UU — Night Watch (Musketman replacement)
Clone active CP v151 Musketman stats, costs, technology, resources, movement, sight, combat, upgrade path and free promotions. Add existing Sentry promotion (+1 sight, subject to native terrain visibility rules), retained on upgrade; no combat bonus. Do not stack duplicate promotion. 

## UB — Listening Station (Observatory replacement)
Clone active CP v151 Observatory including cost, maintenance, prerequisites, mountain eligibility and science modifier. Add +2 base Culture per turn; no additional slots or science modifier. Counts as Observatory class for UA. Native building placement rules remain unchanged.

## Strategy and balance
Scout mountain-adjacent settlement sites, defend with Night Watch, and build at least two Listening Stations after Astronomy. Four qualifying cities give +8 base Science in capital and +8 Culture across four stations; six give +12 and +12 respectively. Eight give +12 and +16. Science receives normal capital modifiers. No early economic bonus, no extra happiness, no free technologies. Geographic dependence and late activation balance the benefits. Skill floor 3/10, ceiling 6/10, estimated not simulated. All flat yields and sight unchanged on Marathon; normal costs scale.

## Implementation
IDs CIVILIZATION_SILENT_TELESCOPE, LEADER_IONA_PARALLAX, TRAIT_LONG_OBSERVATION, UNIT_NIGHT_WATCH, BUILDING_LISTENING_STATION. Clone active replacement rows and dependent tables; add Culture via Building_YieldChanges, Sentry via Unit_FreePromotions (verify PROMOTION_SENTRY). Use GameEvents.PlayerDoTurn, player:Cities(), city:GetNumRealBuilding() or GetNumBuilding() for completed Observatory-class buildings (verify free-building handling), city:IsResistance(), player:GetCapitalCity(), city:SetNumRealBuilding(). Count each city once, use five mutually exclusive dummy buildings granting 4/6/8/10/12 Science; clear all other tiers and all noncapital copies. Dummies unbuildable, unsellable, zero maintenance, no conquest survival. CityCaptureComplete cleanup and owner-turn reconciliation; preserve sampled tier on reload. If capital changes, remove old bonus immediately where hooks permit, new capital gets bonus next check. No mandatory VP or custom DLL. Engine does not model radio signals or observation schedules; native sight does not guarantee vision through obstacles. Verify callback order, API signatures and actual CP v151 schema; no runtime test performed.

## Tests
0/1 qualifying cities: zero; 2: +4; 6: +12; 7: +12. Resistant city excluded, puppet included, duplicate class buildings count once. Missing/resistant capital zero. Test construction/sale timing, capture, capital relocation, save/load, free building handling, Sentry upgrade and terrain visibility, Observatory eligibility and baseline yields, Marathon and human-only selection.

## Artwork and diplomacy
Midnight blue #18283F, silver #B9C8D8, gold #C6A15B. Gold-rimmed telescope icon, leader in observatory, unit flag crescent telescope, 1024×768 Dawn of Man mountain observatories under stars. Cities: Zenith, Nadir, Meridian, Aphelion, Quiet Array, Far Signal.
Greeting: “Welcome. Please whisper; the universe is listening.”
War: “We have detected an intolerable amount of noise.”
Attacked: “That was not a meteor.”
Trade: “We accept gold, lenses and absolute silence.”
Defeat: “At least the data survived.”
