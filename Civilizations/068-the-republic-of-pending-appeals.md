# Daily Surprise Civ V #068 — The Republic of Pending Appeals

**Date:** 2 January 2027. **Theme:** Absurd legal bureaucracy and integration of foreign-founded cities. **Complexity:** 2/5 (native unique components and a small Lua reconciliation). **Leader:** Chief Justice Vera Continuance. **Capital:** Adjournment. **Motto:** "Conquest is temporary. Paperwork is forever." **Victory:** Domination / Culture. **Target:** Civilization V: Brave New World + Community Patch v151; SQL/XML/Lua; no mandatory Vox Populi, extra DLL or ModBuddy. Human-only: Playable=1, AIPlayable=0. Concept archived; implementation and gameplay unverified.

## Premise
The Republic began when a dispute between two villages lasted longer than the villages themselves. Their lawyers inherited the land, established a government and declared every military campaign a jurisdictional disagreement. They retain foreign city names because renaming them would require another hearing. Their greatest weapon is a legally binding notice of annexation.

## UA — Incorporated by Reference
After Mathematics, each owned city that (1) was originally founded by a different player, including a city-state, (2) has at least 6 population, (3) is not a puppet, resisting or razing, and (4) contains an actual Courthouse-class building, receives +2 base Production and +2 Culture per turn. The courthouse may be the unique replacement, an ordinary courthouse or another compatible replacement. The bonus is binary per city; no capital-only restriction or empire-wide cap. Ordinary city yields and native courthouse effects remain intact. A recaptured city originally founded by the Republic is ineligible. A foreign-founded city acquired by treaty or gift can qualify if it satisfies all four conditions; there is no requirement to have conquered it militarily. A foreign-founded city without a courthouse is ineligible even if native occupation unhappiness is otherwise removed. No instant reward for capture, annexation or constructing/selling a courthouse. Eligibility is sampled at owner-turn reconciliation. No actual legal hearings or negotiations are simulated.

Examples: native city with courthouse (0); foreign-founded pop-5 annexed with court (0); foreign-founded pop-6 puppet with court (0); foreign-founded pop-6 annexed with court, no resistance or razing (+2 Production/+2 Culture); 4 eligible cities (+8/+8); 8 eligible cities (+16/+16); 12 eligible cities (+24/+24). City count, policy and tech cost penalties, ordinary unhappiness, diplomatic penalties and resistance are unchanged.

## UU — Writ Bearer (Longswordsman)
Clone the active CP v151 UNIT_LONGSWORDSMAN and its companion tables. Add 10 base Production cost and a free unique promotion, Final Notice, granting +20% combat modifier when attacking cities (not when attacking units or defending). Cannot be chosen by ordinary level-up; LostWithUpgrade=0, retained on eligible upgrades following native rules. Stock BNW reference: 130 Production (120+10), 21 melee strength, 2 Movement, 2 Sight, 1 Iron, Steel technology, no ranged attack, obsolete Gunpowder, upgrades to Musketman. No changes to native purchase eligibility, resource requirements, combat class, upgrade chain, baseline promotions or ordinary healing. Production cost delta authoritative against installed CP baseline; other values inherited. Not a ranged siege unit: city counterdamage and native siege rules remain. Reference: https://civilopedia.app/civilization/5/brave-new-world/en-US/units/unit-longswordsman/ and https://civfanatics.com/civ5/info/units/brave-new-world/.

## UB — Bureau of Final Appeals (Courthouse)
Clone active CP v151 BUILDING_COURTHOUSE including relational tables and occupation-specific construction rules. Reduce base Production cost by 20 (minimum 1) and Gold maintenance by 1 (minimum 0), add +1 base Science per turn. Stock BNW reference: 80 Production (100-20), 3 Gold maintenance (4-1), Mathematics, no prerequisite building, no specialist or Great Work slots; retain native occupation-unhappiness removal, no flat Happiness grant. Preserve native hurry/purchase restrictions, conquest probability and NoOccupiedUnhappiness. Cannot build in ordinary domestic cities just because it is unique; native courthouse eligibility governs. No free courthouse or forced annexation. The +1 Science and maintenance savings are independent of UA population qualification and apply under native building yield rules. Reference: https://civilopedia.app/civilization/5/brave-new-world/en-US/buildings/building-courthouse/.

## Strategy and balance
Ancient: develop Iron access and economy; no guaranteed unique early advantage. Classical: unlock Mathematics and prepare siege support. Medieval: Steel and Writ Bearers help take valuable cities, then wait out resistance, annex when affordable, build Bureaus and grow them to six population. Renaissance onward: consolidate instead of razing good cities; preserve veteran promotions and use integrated settlements as productive centres. Choose annexation selectively: the UA does not remove normal expansion penalties. Six eligible cities each with a Bureau yield +12 Production, +12 Culture, +6 Science, and save 6 maintenance Gold per turn compared with ordinary Courthouses; save 120 base Production on construction, before speed scaling. No extra Gold yield (maintenance saving only). No special benefit to peaceful self-founded expansion; diplomatic isolation and Iron shortages are weaknesses. Main balance risk is conquest snowball; proposed values untested. Standard and Marathon: per-turn yields, six-population requirement, city attack percentage and maintenance delta unchanged. At stock 300% Marathon cost scaling, Writ Bearer 390 vs 360 Production, Bureau 240 vs 300; native CP rounding and speed rules govern. No persistent counters.

## Implementation and engine limits
Identifiers: CIVILIZATION_PENDING_APPEALS, LEADER_VERA_CONTINUANCE, TRAIT_INCORPORATED_BY_REFERENCE, UNIT_WRIT_BEARER, PROMOTION_FINAL_NOTICE, BUILDING_BUREAU_FINAL_APPEALS, BUILDINGCLASS_DUMMY_APPEALS_INTEGRATION, BUILDING_DUMMY_APPEALS_INTEGRATION.
Register civilization/leader/trait and class overrides using Civilization_UnitClassOverrides and Civilization_BuildingClassOverrides. Clone all applicable active baseline rows, not only primary Units/Buildings records. Use UnitPromotions.CityAttack=20, CannotBeChosen=1, LostWithUpgrade=0 and Unit_FreePromotions; verify field and promotion validity against installed CP. Building_YieldChanges for Science and dummy Production/Culture; use installed native Culture representation (verify whether dedicated Buildings.Culture is required). Preserve NoOccupiedUnhappiness and native courthouse behavior. Do not modify default Courthouse or Longswordsman globally.
Lua: cache all Building IDs where BuildingClass is BUILDINGCLASS_COURTHOUSE. At GameEvents.PlayerDoTurn(playerID), for living major players, compute desired dummy state from civilization, Mathematics (Teams[player:GetTeam()]:IsHasTech), city:GetOriginalOwner(), city:GetPopulation(), IsPuppet, IsResistance, IsRazing, and city:IsHasBuilding(id) for cached classes. Set city:SetNumRealBuilding(dummyID, desired and 1 or 0) only when count differs. Non-Republic cities must have zero dummies; ensure no transfer through conquest (ConquestProb=0, test peaceful transfers too), and perform cleanup on verified CityCaptureComplete or ownership-change callback where available; otherwise reconcile on next owner turn. Hidden dummy must be unbuildable, unsellable, maintenance-free, no slots and no courthouse effects. Do not use IsOccupied as primary predicate: courthouse removes occupation penalties and engine semantics can differ. Original-owner API is documented at https://modiki.civfanatics.com/index.php/City.GetOriginalOwner_(Civ5_API). Reconstruct state after reload; no full-map scans or reward ledgers. Exact CP v151 hook timing, Culture storage, courthouse build eligibility, original-owner behavior after transfer, native promotion and dummy cleanup are not tested. State can lag until reconciliation; no promise of instantaneous update. Legal systems, court hearings and true independent city citizenship are thematic only.

Core predicate (caller checks civ and Mathematics; cached IDs validated):
```lua
local function Qualifies(city, playerID, courthouseIDs)
    local founder = city:GetOriginalOwner()
    if founder < 0 or founder == playerID
        or city:GetPopulation() < 6
        or city:IsPuppet() or city:IsResistance()
        or city:IsRazing() then
        return false
    end
    for _, id in ipairs(courthouseIDs) do
        if city:IsHasBuilding(id) then return true end
    end
    return false
end
```

## Proposed acceptance tests
- Native-founded and recaptured native-founded cities: no UA; no free courthouse.
- Before Mathematics, population 5, puppet, resistance, razing, missing courthouse: no UA.
- Foreign-founded pop-6 annexed city with either courthouse version: +2 Production and +2 Culture.
- City-state founder qualifies on same terms; treaty/gift acquisition only qualifies with all criteria met.
- Four qualifying cities: +8/+8; repeat callback gives no stacking. Population drops below six or courthouse removed: dummy removed at reconciliation.
- Capture, peaceful transfer, liberation, reload: no permanent dummy leakage; former owner receives no bonus from lost city. Other civs unaffected.
- Writ Bearer: 20% city attack modifier, no extra modifier against units or on defense; native counterdamage, Iron, upgrades and promotion retained as specified.
- Bureau: native occupation-unhappiness removal and construction eligibility, cost -20, maintenance -1, Science +1; no extra Happiness. Verify UI/tooltips and no domestic construction loophole.
- Standard/Marathon: flat yields and thresholds unchanged, native cost scaling. All tests proposed, not run.

## Art and lore
Palette: Judicial Navy #26354E, Parchment #E9DDC2, Imperial Gold #C6A15B. Circular gold-rimmed icon: balanced scales above a stack of stamped documents. Unit icon: armoured bailiff with sealed writ; unit flag: golden scales; building icon: courthouse with enormous paper stacks; leader: Vera at a judicial bench surrounded by mountains of case files; Dawn of Man 1024x768: capital's grand courthouse and long line of petitioners. City names: Adjournment, Exhibit A, Motion Granted, Due Process, Reconsideration, Docket Nine, Final Notice, Pending Review.

Greeting: "Welcome. Your arrival has been entered into the record."
War: "Your objection is overruled. The bailiffs are on their way."
Trade: "Subject to clause seventeen, subsection B."
Denouncement: "We find your empire in contempt of geography."
Defeat: "We intend to appeal this result."

Boundless City crossover (fictional): Aurel Veyr says the One City Law is absolute. Vera asks for the original signed copy. Aurel produces an intergalactic constitution. Vera replies, "Unfortunately, it's missing a witness signature." Hearing adjourned for twelve thousand years.

## Archive notes
Compared all 67 index themes; related #019 concerns destroyed cities, #039 healing and sanctuary, #042 peace streaks, unlike this integration mechanic. Independent repository keyword search found no Pending Appeals matches, but unindexed or unarchived designs and full independent mechanics cannot be exhaustively checked. Design is not a verified mod.
