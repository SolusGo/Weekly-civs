# 064 — The Concord of a Thousand Tongues

Date: 29 December 2026. Theme: fictional multilingual crossroads and religious pluralism. Leader: First Interpreter Samira of the Many Voices. Capital: Polyglotta. Victory focus: Culture / Science; secondary Diplomacy. Complexity 3/5. Human-only: Playable=1, AIPlayable=0. BNW + Community Patch v151, SQL/XML/Lua, no mandatory Vox Populi or additional DLL. Design archived; implementation and balance unverified.

## Premise
A federation founded when translators at an international congress discovered that nobody had agreed on which language the constitution was written in. Rather than start over, they adopted all the translations. Public debates require three interpreters, two dictionaries and a very patient chairperson. The civilization welcomes competing religions as a gameplay abstraction of cultural exchange; it neither changes real religions nor models language directly.

## UA — Lost in Translation
After Philosophy, each owned city with population >= 6, not in resistance or being razed, gains +2 base Culture and +1 base Science per qualifying distinct full religion beyond the first, capped at two bonus tiers. A qualifying religion must have at least two followers in that city. Exclude pantheon and nonreligious citizens. No majority, founder or own-religion requirement; puppets qualify. No Temple requirement. At owner-turn reconciliation, sample actual current follower counts. No permanent or instant reward.

| Qualifying religions | Culture | Science |
|---:|---:|---:|
| 0–1 | 0 | 0 |
| 2 | +2 | +1 |
| 3 or more | +4 | +2 |

Example: population 10 with followers 5/3/2 of three religions earns +4 Culture and +2 Science; 8/1/1 earns nothing. Six fully qualifying cities earn +24 Culture and +12 Science before modifiers. Religious pressure may dissolve a tier; bonuses update next reconciliation. The ordinary majority religion, beliefs, holy cities, religious pressure and victory rules remain unchanged.

## UU — Itinerant Interpreter (Missionary replacement)
Stock BNW reference: 200 base Faith (actual price changes with era, speed and beliefs), 4 movement, 1000 religious strength, 2 spread actions, civilian, no combat/ranged strength, normal Missionary limited visibility, rival territory access and Unwelcome Evangelist attrition, no resources, no production purchase, no upgrade, no separate tech gate beyond native purchase rules. Replacement keeps all baseline stats and rules except ReligionSpreads = baseline + 1 and ReligiousStrength = floor(baseline * 0.75), so stock example is 3 spreads at 750 strength, same 200 base Faith and 4 movement. Native religious affiliation from purchasing city's majority; cannot choose religion arbitrarily or spread a pantheon. No unique promotion, no upgrade persistence. Native belief bonuses, attrition, capture and wonder-granted unit behavior must be tested. Lower strength per use allows smaller interventions; total nominal undiminished strength 2250 vs 2000, not a guarantee of follower conversions. Use multiple majority-religion source cities to seed minority faiths, not repeated conversion of a single city.

## UB — House of Interpretation (Temple replacement)
Stock BNW: 100 Production, 2 Gold maintenance, +2 Faith, Philosophy, Shrine-class prerequisite, no specialists or Great Work slots. Replacement: 115 base Production, 2 maintenance, +2 Faith, +2 Gold and +1 Culture; all other native effects, class prerequisites and National Wonder eligibility retained. Delta against active CP baseline: Cost +15, Gold yield +2, Culture yield +1; maintenance and Faith unchanged. Functions even without a religion or UA tier. Gold offsets nominal maintenance before modifiers.

## Strategy and balance
Ancient: grow cities and acquire Writing/Calendar on the road to Philosophy. Classical: build Houses and welcome naturally arriving competing religions; a city with six citizens can support three groups of two but need not have a majority to get UA. Medieval: purchase Interpreters from cities of different majority faiths, using their weaker spreads to tune minority populations. Renaissance onward: leverage Culture for policies and Science for research; protect trade links and avoid blanket religious conversion. A homogeneous empire gains only the UB and UU advantages. No direct military, growth, happiness, tourism or free faith-purchase bonus. Strongest on religiously diverse maps; if only one religion exists, UA cannot activate. Founding one's own religion is optional. Balance watch: +4 Culture/+2 Science per city is capped and needs three religions with two followers each; the active CP religious pressure model may make this harder or easier. Marathon: ongoing yields, follower threshold, unit strength ratio and extra spread are unchanged; base construction/Faith costs follow native speed and era scaling. No artificial reward multiplier.

## CP v151 implementation
Identifiers: CIVILIZATION_THOUSAND_TONGUES, LEADER_SAMIRA_MANY_VOICES, TRAIT_LOST_IN_TRANSLATION, UNIT_ITINERANT_INTERPRETER, BUILDING_HOUSE_INTERPRETATION, BUILDING_DUMMY_TONGUES_T1/T2 and corresponding building classes.
Clone active UNIT_MISSIONARY and BUILDING_TEMPLE rows and all applicable relational data, excluding primary keys; use Civilization_UnitClassOverrides and Civilization_BuildingClassOverrides. Change only the stated deltas; preserve SpreadReligion, purchase eligibility, promotion, unit AI, class and art relations. BNW Units fields ReligionSpreads, ReligiousStrength, FaithCost are native. Use Building_YieldChanges for gold/culture deltas, upserting existing rows rather than duplicating them. Use distinct hidden buildings (tier 1 +2 Culture/+1 Science; tier 2 +4 Culture/+2 Science), no production cost access or Faith purchase, no maintenance, never captured, not sellable in normal UI. Verify local schema and actual selling behavior; choose native hidden dummy conventions. Do not modify global religious logic.

In gameplay Lua, cache valid full religion IDs from GameInfo.Religions(), excluding RELIGION_PANTHEON and any nonreligion sentinel (standard IDs > pantheon ID, validate with installed DB). Iterate each city at GameEvents.PlayerDoTurn; check team IsHasTech(TECH_PHILOSOPHY), city:GetPopulation(), city:IsResistance(), city:IsRazing(), and city:GetNumFollowers(religionID). Formula:
```lua
local function GetTier(city, fullReligionIDs)
    if city:GetPopulation() < 6 or city:IsResistance()
        or city:IsRazing() then return 0 end
    local n = 0
    for _, id in ipairs(fullReligionIDs) do
        if city:GetNumFollowers(id) >= 2 then
            n = n + 1
            if n >= 3 then return 2 end
        end
    end
    return math.max(0, n - 1)
end
```
For eligible owners with Philosophy, apply tier; otherwise zero. city:SetNumRealBuilding sets exact 0/1 for each dummy, write only when count differs. Reconcile non-Concord cities to zero on owner turn and on verified CityCaptureComplete callback for immediate cleanup where possible; set NeverCapture=1. Rebuild from current state on first reconciliation after load; no persistent counters or full-map scans. Complexity O(cities * religion types). No dependency on new CP-only events; verify actual turn callback timing against yield collection. Optional movement/pressure hooks not needed. Do not launch Civ V automatically.

## Engine limits and testing
Civ V does not simulate spoken languages, multiple official constitutions or religious-follower allocation by the player. Native pressure determines follower counts; precise minority management cannot be guaranteed. UA updates at reconciliation, not necessarily instantly after a spread. Native unit-class override handling for faith purchase, religious affiliation, and free Missionaries from wonders may differ: test and report any mismatch, do not forcibly spawn replacement units or rewrite religion IDs. Dummy yields appear in city totals, not follower tooltips. Verify the CP v151 schema/API and baseline in local database; stock numbers are reference, not verified CP stats.

Acceptance tests (all pending): before Philosophy -> zero; pop 5 with two full religions -> zero; pop 6 with 3/3 -> +2 Culture/+1 Science; pop 6 with 2/2/2 -> +4/+2; 8/1/1 -> zero; two full religions plus pantheon -> only full religions count; 4 full religions each >=2 -> cap; no majority but sufficient groups -> qualifies; puppet -> qualifies; resistance/razing -> zero; follower changes -> correct next reconciliation; duplicate callbacks -> no stacking; capture -> remove dummies; reload -> reconstruct; other civs unaffected; buy Interpreter from two different majority religions -> correct unit and affiliation; 3 base spreads at 750 stock strength, ordinary attrition and belief modifiers; verify wonder-granted Missionary and capture cases; House -> native Faith, +2 Gold/+1 Culture, +15 cost, Temple class recognised; Marathon -> normal costs and unchanged permanent yields. No actual CP gameplay test performed.

## Art and lore
Colors: Deep Indigo #383B70, Manuscript Cream #E7D8B6, Imperial Gold #C6A15B. Gold-rimmed icon: three overlapping speech scrolls. Unit icon: traveling scholar with three scrolls; unit flag: three speech marks. UB icon: colonnaded hall full of translators. Leader portrait: Samira with multilingual manuscripts. Dawn of Man: 1024x768, crowded crossroads city with a council of interpreters. City names: Polyglotta, Many Voices, Glossary, Third Meaning, Common Ground, Footnote, Concordance, Lost Context.

Greeting: “Welcome! That was the short translation.”
War declaration: “Our declaration of war has been proofread in seventeen languages.”
Trade: “The contract is six hundred pages. The actual terms are on page two.”
Denouncement: “Your statement has been accurately translated. That is the problem.”
Defeat: “We request clarification of the word 'conquered'.”

## References
- BNW Civilopedia Missionary: https://civilopedia.app/civilization/5/brave-new-world/en-US/units/unit-missionary/
- BNW Civilopedia Temple: https://civilopedia.app/civilization/5/brave-new-world/en-US/buildings/building-temple/
- City:GetNumFollowers API: https://modiki.civfanatics.com/index.php/City.GetNumFollowers_(Civ5_API)
- BNW source field reference: https://github.com/Gedemon/Civ5-DLL/blob/master/CvGameCoreDLL_Expansion2/CvUnitClasses.cpp
- Religious strength reference: https://www.well-of-souls.com/civ/civ5_units.html

Design checked against 63 indexed names and complete repository paths; exact-name search in known Wacky repos returned no matches. All unarchived past designs and independent mechanics could not be exhaustively checked.
