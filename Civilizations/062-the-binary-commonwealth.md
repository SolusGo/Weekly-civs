# 062 — The Binary Commonwealth

**Daily Surprise: 27 December 2026** | Fictional digital civilization | Complexity 3/5 | Science / Production | Human-only | Design archived, implementation unverified

## Identity and premise
Leader: First Synchronist Ada Two. Capital: Bit One. Motto: "No city left unpaired."
A society founded by distributed-systems engineers who concluded that political stability requires every city to have an identical counterpart. Census reports are treated as sacred texts. A city growing one citizen ahead of its partner is officially a synchronization fault. Its parliament has two speakers, both of whom insist the other must speak first.

## UA — Redundant Civilization
After researching Philosophy, at each owner-turn reconciliation, group eligible cities by their exact current integer population. Eligible cities are owned by the Commonwealth, population at least 5, not puppets, not in resistance, not being razed. Capitals qualify. Sort each population group lexicographically by city X then Y coordinates, pair adjacent entries (1 with 2, 3 with 4, etc.). A city may have only one partner. No geographic, road, continent or religion requirement. Each paired city gains +2 base Production and +1 base Science until the next owner-turn reconciliation; unmatched cities gain nothing. No empire-wide cap beyond the number of disjoint pairs. No reward for a pairing event itself. Capture removes the captured city's dummy immediately if the verified capture hook is available; the old owner's partner remains on the sampled bonus until its next reconciliation. All ownership changes are repaired on the next owner turn. Growth, starvation and annexation affect the next sample. No hidden persistent counters.
Examples: population [5,5,7,7,7,9] -> four paired cities, +8 Production/+4 Science; [6,6,6] -> first two by coordinate gain +4 Production/+2 Science total; [4,4] -> zero. Eight cities in four pairs -> +16 Production/+8 Science. Two cities at pop 5 and 6 get zero. Formula: paired cities = sum over eligible population groups of 2*floor(group count/2).

## UU — Parity Warden (Crossbowman)
BNW reference: cost 120, melee defensive combat strength 13, ranged strength 18, range 2, movement 2, ordinary sight 2, Machinery, no strategic resource, upgrade Gatling Gun, cannot melee attack. Unique: base cost +10 (130), base Combat +2 (15); no change to ranged strength, range, movement, sight, prerequisites, resource requirements, combat class, attack count, faith-purchase eligibility, obsolescence (Industrialization) or upgrades. Preserve all other CP v151 Crossbowman rules and relations. Intrinsic Combat bonus ends on upgrade; no unique promotion. More resilient against melee (and any native defensive calculations using base Combat), not guaranteed a particular damage reduction. Warden training has no pairing requirement.

## UB — Synchronization Hall (Granary)
BNW reference: cost 60, maintenance 1 Gold, +2 Food, +1 Food per worked Wheat/Bananas/Deer, Pottery, no prerequisite building or specialist/Great Work slots, enables internal food trade routes from this city. Unique: base cost +15 (75), +1 flat Food (3 total), +1 flat Production (1 total). All other native Granary effects and class semantics retained. No need for a partner to receive UB yields. No forced growth or food transfers between paired cities.
All numeric unit/building deltas apply to installed CP v151 baseline; stock totals are illustrative reference. All permanent yields and Combat deltas identical on Marathon; native costs scale normally (base cost deltas are not separate turn rewards).

## Strategy and balance
Ancient: Pottery and Halls, settle cities in pairs and establish sufficient food. Classical: Philosophy, align cities at population 5 or higher, optionally stagger growth by selecting production tiles or using the normal Avoid Growth setting (do not automatically freeze cities). Medieval: Machinery, Wardens protect paired cities. Renaissance onward: build science infrastructure and let pairs grow at similar rates. A larger unmatched city may be worth more than a matched smaller city; do not sacrifice long-term population simply to maintain the bonus. No automatic growth synchronization, free citizens, free happiness, or offensive ranged boost. Four paired cities with four Halls provide +12 Production, +4 Science, +4 Food relative to stock buildings. No direct Gold, Culture, Faith or Happiness bonus. Stronger with manageable even numbers of cities; conquest, resistance, population loss and asymmetric terrain disrupt pairings. Estimates only: early 3/5, mid 4/5, late 3/5, skill floor 3/10, ceiling 8/10. Marathon suitable; no game-speed multiplication of recurring yields.

## Implementation (SQL/XML/Lua, CP v151 only)
Identifiers: CIVILIZATION_BINARY_COMMONWEALTH, LEADER_ADA_TWO, TRAIT_REDUNDANT_CIVILIZATION, UNIT_PARITY_WARDEN, BUILDING_SYNCHRONIZATION_HALL, BUILDING_DUMMY_BINARY_PAIR, BUILDINGCLASS_DUMMY_BINARY_PAIR.
Use Civilization_UnitClassOverrides and Civilization_BuildingClassOverrides. Clone the live baseline after CP database updates, including relational rows (unit AI, promotions, upgrades, resource requirements, flavors; building resource yield rows and trade-route properties). Set Units.Cost += 10, Units.Combat += 2 for Warden only. Buildings.Cost += 15 for Hall only, add +1 YIELD_FOOD and +1 YIELD_PRODUCTION to existing Building_YieldChanges without duplicate rows. Trait registered normally; human-only Civilizations.Playable=1, AIPlayable=0. Use existing art models if custom art absent.
One dummy with its own class, +2 YIELD_PRODUCTION and +1 YIELD_SCIENCE via Building_YieldChanges, cost -1, never construct/purchase/sell, zero maintenance, no normal capture (NeverCapture where supported), no free-building grants; verify hidden building/Pedia and sales flags against live CP schema. Use City:SetNumRealBuilding(id, 0 or 1) only if different from City:GetNumRealBuilding(id). No multiple-instance stacking, no map scans, no save data required.
GameEvents.PlayerDoTurn(playerID): for each alive player's cities, compute desired set for Commonwealth after Teams[player:GetTeam()]:IsHasTech(GameInfoTypes.TECH_PHILOSOPHY); for others desired set empty. Validate IDs and APIs at load; use city:GetPopulation(), city:IsPuppet(), city:IsResistance(), city:IsRazing(), city:GetX(), city:GetY(), player:Cities(). Group and sort as above. Reconcile all owned cities, including newly ineligible ones, against desired state (use stable per-owner city ID only for transient lookup). O(C log C) worst case, no unit iteration. No repeated dummy writes. Use verified GameEvents.CityCaptureComplete signature to clear dummy on captured city; test capture callback timing and NeverCapture. On save/reload, engine stores dummy state and next owner-turn fully reconstructs it; optionally reconcile on a verified safe gameplay-load event, not UI-only callbacks. No global yield or unit changes.
Core pseudocode (Lua):
```lua
local function ComputePairs(player)
  local groups, paired = {}, {}
  for city in player:Cities() do
    local n = city:GetPopulation()
    if n >= 5 and not city:IsPuppet()
       and not city:IsResistance() and not city:IsRazing() then
      groups[n] = groups[n] or {}
      table.insert(groups[n], city)
    end
  end
  for _, group in pairs(groups) do
    table.sort(group, function(a,b)
      if a:GetX() == b:GetX() then return a:GetY() < b:GetY() end
      return a:GetX() < b:GetX()
    end)
    for i = 1, #group - 1, 2 do
      paired[group[i]:GetID()] = true
      paired[group[i+1]:GetID()] = true
    end
  end
  return paired
end
```
Call only for the eligible civ and tech. Then set dummy count for each city to paired[city:GetID()] and 1 or 0; for all other owners clear stale dummy counts. Verify exact CP v151 methods, schema, callbacks and yield/turn ordering. No custom DLL, mandatory VP or ModBuddy. The engine has no city-pair system or shared population pool; pairing is a derived Lua snapshot, not an instantaneous relationship. City UI displays ordinary city yields (dummy visibility subject to engine). No forced matching, migration, shared queues, or automatic food balancing. Owner-turn callback ordering relative to yields must be tested; do not promise an immediate yield change after growth.

## Acceptance tests (not yet run)
- Before Philosophy, two pop-5 cities: no UA. After tech at reconciliation: +2 P/+1 S each.
- Pop 4+4, 5+6: no bonus; 5+5+5: only two sorted cities; 5+5+7+7+7+9: four pairs' members (two pairs).
- Population rises 5 to 6, or falls 6 to 5: recompute next sample, no burst reward. Puppet/resistance/razing exclusion; annexation can restore eligibility. Capital eligible; cross-continent pairing allowed.
- Capture: no dummy for recipient; former partner recalculated at next owner turn. Raze/refound: no residual progression. Duplicate reconciliation: identical counts. Save/reload: no stacking. Test non-Commonwealth owners, eliminated players and 34-civ Marathon scenario.
- Warden: +2 base Combat, same ranged attack, +10 base cost; upgrade ends intrinsic bonus; no other civ changed.
- Hall: +1 Food/+1 Production, +15 base cost, ordinary resource Food and internal trade retained. Marathon native costs and unchanged ongoing yields.
- Test DLL load, database.log, Lua.log, actual yield display and timing. Status unverified.

## Art and diplomacy
Palette: Binary Indigo #303C78, Circuit Cyan #75D6D0, Imperial Gold #C6A15B. Gold-rimmed circular icon showing two identical city skylines joined by a circuit. Warden: paired crossbow motif; Hall: two linked silos; unit flag: two parallel bars; DoM 1024x768: twin cities across a river connected by luminous circuits. Leader portrait: Ada Two in indigo uniform with two synchronized clocks.
City names: Bit One, Bit Two, Checksum, Replica, Twinport, Handshake, Parity, Redundancy, Mirror Node, Packet Rest.
Greeting: "Welcome. Did you bring an identical ambassador?"
War: "Your empire has failed its consistency check."
Trade: "We will accept two of everything."
Denouncement: "Your census contains a rounding error."
Defeat: "Restoring from backup... backup not found."
