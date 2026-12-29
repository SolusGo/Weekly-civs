# 065 — The Bowerbird Court

**Daily Surprise:** 30 December 2026 | **Leader:** Regent Cobalt of the Blue Bower | **Capital:** Azure Glade
**Theme:** Nature-inspired fantasy; collections of luxury resources | **Victory:** Culture / Diplomacy | **Complexity:** 2/5
**Target:** Civilization V BNW + Community Patch v151, SQL/XML/Lua; Playable=1, AIPlayable=0. Design archived, implementation and gameplay unverified.

## Premise
An anthropomorphic court of bowerbirds considers a beautiful collection the highest expression of national legitimacy. Diplomacy is an elaborate exchange of rare objects. The Regent is particularly enthusiastic about anything blue. This is fantasy inspired by display-building behavior, not a biological simulation.

## UA — A Collection Fit for a King
After Currency, the current capital receives +2 base Gold and +1 base Culture per distinct luxury resource type available to the player beyond the first two, capped at eight contributing types (+16 Gold and +8 Culture per turn). Define N as the number of resource IDs classified by the engine as luxury with player:GetNumResourceTotal(id,true)>0; tier = max(0,min(8,N-2)). Count retained domestic copies, imports, city-state supply, and other grants insofar as the engine includes them in that total; exports reducing the net total to zero remove eligibility. Duplicate copies never add a tier; strategic/bonus resources, unconnected deposits and mere trade-route destinations do not count. No bonus without a capital or before Currency. The ability does not alter normal luxury happiness, trades, deal duration or resource quantities. Snapshot at owner-turn reconciliation; not live mid-turn.
Examples (N: Gold/Culture): 0–2: 0/0; 3: 2/1; 5: 6/3; 8: 12/6; 10 or more: 16/8. Capital-only; no multiplier by city count. All flat yields unchanged on Marathon.

## UU — Trinket Seeker
Replaces Scout (UNITCLASS_SCOUT). Clone installed CP v151 Scout including relational tables and apply +10 base Production, +1 Moves, +1 BaseSightRange. Stock BNW Standard reference: 25 -> 35 Production; 5 melee strength unchanged; 0 ranged; 2 -> 3 movement; 2 -> 3 sight; no tech or strategic resource requirement; land recon; retains native ignores-terrain-cost promotion, combat restrictions, upgrade/obsolescence rules (stock Scout has no ordinary upgrade and becomes obsolete at Scientific Theory). Intrinsic extra sight and movement do not transfer to an upgraded unit, including ruin transformations if the engine creates a different unit. No bonus to ancient ruin rewards, flight, resource discovery or combat. CP baseline takes precedence over reference totals.

## UB — Ceremonial Bower
Replaces Amphitheater (BUILDINGCLASS_AMPHITHEATER). Clone installed CP v151 Amphitheater and its prerequisites, yield rows, Great Work data, flavors and other relationships. Add +20 base Production, +1 Culture and +1 local Happiness (Buildings.Happiness, not global UnmoddedHappiness; verify local cap). Stock BNW Standard reference: 100 -> 120 Production; 1 Gold maintenance unchanged; +1 -> +2 base Culture; 0 -> +1 local Happiness; one Great Work of Writing slot; no specialists; Drama and Poetry; Monument-class prerequisite. Retains all native effects and eligibility for later building prerequisites. No requirement for an occupied Great Work slot or a particular luxury. Native capture/conversion behavior retained.

## Strategy and balance
Ancient: use Seekers to locate trading partners and varied settlement sites; additional cost limits scouting spam. Classical: research Currency, trade surplus luxuries for missing types; consider Drama and Poetry for Bowers. Medieval onward: protect resource improvements, renew expiring deals, compete for city-state alliances; build Bowers in developed cities. Late: use Culture for policies and develop actual Tourism for cultural victory, or spend Gold on diplomatic influence. The capital cap makes a tall or moderate-width empire viable and prevents multiplying UA by city count. No direct Science, Food, Production, Tourism or military strength bonus. Buying an expensive luxury solely for +2 Gold/+1 Culture may not be worthwhile; native happiness is an additional benefit. At ten luxury types and six Bowers, incremental base yields are +16 Gold and +14 Culture, plus up to six local Happiness, relative to baseline, before modifiers. Bowers cost an extra 120 base Production in aggregate. On Marathon, yields, movement, sight and happiness unchanged; native costs scale (normally 105 for the Seeker and 360 for Bower at 300% stock costs; CP baseline authoritative).

## Implementation pointers
Identifiers: CIVILIZATION_BOWERBIRD_COURT, LEADER_REGENT_COBALT, TRAIT_COLLECTION_FIT_FOR_KING, UNIT_TRINKET_SEEKER, BUILDING_CEREMONIAL_BOWER, BUILDING_DUMMY_BOWER_COLLECTION_1 through _8 (each its own class).
Use Civilization_UnitClassOverrides, Civilization_BuildingClassOverrides, Units.Cost/Moves/BaseSightRange, Buildings.Cost/Happiness, Building_YieldChanges for Gold/Culture (verify CP v151 Culture handling; use native Buildings.Culture if that schema requires it, never both). Copy baseline dependencies rather than modifying global rows. Cache luxury IDs via GameInfo.Resources() and Game.GetResourceUsageType(id)==ResourceUsageTypes.RESOURCEUSAGE_LUXURY. GameEvents.PlayerDoTurn, Teams[player:GetTeam()]:IsHasTech(GameInfoTypes.TECH_CURRENCY), player:GetCapitalCity(), city:GetNumRealBuilding()/SetNumRealBuilding().
```lua
local function CollectionTier(player, luxuryIDs)
    local n = 0
    for _, id in ipairs(luxuryIDs) do
        if player:GetNumResourceTotal(id, true) > 0 then
            n = n + 1
        end
    end
    return math.max(0, math.min(8, n - 2))
end
```
Use eight mutually exclusive hidden dummy buildings, each with exactly +2*tier Gold and +tier Culture. For each city of a living owner, set desired dummy counts to 0 except one tier in the eligible current capital. Only update changed counts. Clear dummies on non-Court owners too, verify CityCaptureComplete for immediate cleanup, otherwise next owner turn; use non-capturable, unbuildable, unsellable, maintenance-free dummy definitions, no slots/other effects. Rebuild from current state on load/next reconciliation; no reward ledger, full-map scan or permanent counters. Complexity O(R+C*8) per eligible owner, R luxury types, C owned cities. Validate identifiers and APIs against installed CP v151 before registering. No mandatory VP, ModBuddy or additional DLL.
Reference API: https://modiki.civfanatics.com/index.php/Player.GetNumResourceTotal_%28Civ5_API%29 ; https://modiki.civfanatics.com/index.php/Game.GetResourceUsageType_%28Civ5_API%29 ; https://modiki.civfanatics.com/index.php/CIV5Units . Stock stats: https://civilopedia.app/civilization/5/brave-new-world/en-US/units/unit-scout/ ; https://civilopedia.app/civilization/5/brave-new-world/en-US/buildings/building-amphitheater/ .

## Engine limitations and tests
No object inventory, color detection, courtship, actual bower construction, flying scouts or custom deals. Engine net resource total defines possession (verify imports, exports, city-state supplies, special resources and expired deals in CP); bonuses can lag until owner-turn reconciliation, including capture/relocation and pillaging. Verify native local Happiness limits and Culture field, replacement cloning, and free Scout grants; no claims of compilation or gameplay testing.
Proposed acceptance tests: pre-Currency no yields; 2 types zero, 3 types +2G/+1C, 8 types +12G/+6C, 10 or 15 types +16G/+8C; multiple copies no stacking; import adds missing type and expiry removes if last copy; exporting final copy removes; city-state luxury contributes only if included in net total; strategic/bonus ignored; capital relocation clears old and updates new; capture by foreign civ clears dummies; repeated callbacks and save/reload reproduce identical tiers; Scout native terrain behavior preserved with +1 movement and sight; upgrade does not carry intrinsic stats; Bower has native writing slot and +1 Culture and local Happiness; later buildings recognize Amphitheater class; no global changes to other civs; Marathon permanent yields unchanged and costs scale.

## Aesthetics and dialogue
Colors: Cobalt Blue #2459A6, Forest Jade #284B3A, Imperial Gold #C6A15B. Gold-rimmed blue bower emblem, arch of twigs around a sapphire; Seeker icon a bird carrying a blue bead; Bower icon a decorated avenue; unit flag blue bead; Dawn of Man 1024x768 forest clearing with elaborate blue treasures. Cities: Azure Glade, Beadbridge, Satin Court, Cobalt Hollow, Ribbon Vale, Glassberry, Trinket Grove, Buttonfall.
Greeting: “Welcome. Is that necklace negotiable?”
War: “You have refused to return our favourite blue bottle cap.”
Trade: “Three diamonds for your blue pebble. Do not question the valuation.”
Denouncement: “Your collection lacks cohesion.”
Defeat: “At least the museum will be lovely.”
