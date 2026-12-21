# 060 — The Parliament of Migrating Mountains
22 December 2026. Fantasy / geology. Leader: Speaker Basalt the Patient. Capital: First Summit. Human only (Playable=1, AIPlayable=0). Complexity 2/5; skill floor 2/10, ceiling 7/10 (estimates). Production / science / defensive domination.

## Premise
Sentient mountains formed a parliament after discovering that tectonic movement was too slow for parliamentary attendance. They send stone delegates instead. Their constitution takes 400 years to amend, which they consider a rapid response.

## UA — Continental Patience
Worked Mines on hills yield +1 Production and +1 Science from Engineering onward. All hill Mines qualify, including resource Mines; flat Mines do not. No bonus from unworked or pillaged Mines. No cap other than workable land and citizens. Reconcile at owner-turn start; changes between checks may be delayed. Use a city dummy for aggregate yields, not global improvement changes. A city with 4 eligible worked Mines gains +4 Production and +4 Science before modifiers. No direct food or happiness. No mountain movement.

## UU — Stone Delegate
Replaces Catapult. Stock BNW reference: 75 Production, 8 melee defense strength, 14 ranged strength, 2 movement, 2 range, 2 sight, 1 Iron, Mathematics, upgrades to Trebuchet. Clone active CP v151 Catapult and all relational rows, then add +10 base Production cost (85 stock reference) and free unique promotion Geological Stability (+20% ranged defense, not ranged attack or melee defense). Retain native setup, city attack bonus, indirect restrictions, resource requirements and upgrade path. Promotion persists through upgrades, cannot be selected normally. No extra attack or movement.

## UB — Chamber of Strata
Replaces University. Stock BNW reference: 160 Production, 2 Gold maintenance, +33% Science, 2 Scientist slots, +2 Science on worked Jungle, Education, Library prerequisite. Clone installed baseline including all native effects. Add +2 base Production and +1 Gold maintenance (3 stock reference); cost unchanged. No extra slots. Retain native trade-route and other relational effects.

## Strategy and balance
Ancient: settle hill-rich locations with enough food. Classical: Mathematics gives durable siege, but expensive and vulnerable to melee. Medieval: Engineering activates mines, Education converts production into science infrastructure. Later: build factories and research buildings; defend hill corridors. Four cities each working four hill Mines and with Chambers produce +24 base Production and +16 base Science, with +4 extra maintenance. Food scarcity, flat starts, and delayed UA limit strength. Standard and Marathon use identical per-turn yields and combat percentages; native costs scale normally.

## CP v151 implementation
SQL/XML/Lua, no mandatory VP or extra DLL. IDs CIVILIZATION_MIGRATING_MOUNTAINS, LEADER_BASALT_PATIENT, TRAIT_CONTINENTAL_PATIENCE, UNIT_STONE_DELEGATE, PROMOTION_GEOLOGICAL_STABILITY, BUILDING_CHAMBER_STRATA, BUILDING_DUMMY_STRATA.
Use Civilization_UnitClassOverrides, Civilization_BuildingClassOverrides, Unit_FreePromotions, UnitPromotions.RangedDefenseMod=20 (verify field in installed schema), LostWithUpgrade=0, CannotBeChosen=1; Building_YieldChanges for UB and dummy. Dummy gives +1 Production and +1 Science per instance; use city:SetNumRealBuilding(dummy,n) with exact count; verify multiple instances actually scale yields, otherwise use mutually exclusive tier buildings for counts 1–36. Dummy unbuildable, unsellable, maintenance-free, never captured. GameEvents.PlayerDoTurn: for each city of eligible owner with Engineering (Teams[player:GetTeam()]:IsHasTech), enumerate city plots via GetNumCityPlots/GetCityIndexPlot; require plot owner, IsHills, IMPROVEMENT_MINE, not IsImprovementPillaged, city:IsWorkingPlot(plot). Count only plots actually worked by that city; exclude city center. Set exact dummy count; clear for other owners. Verify API signatures in v151; use capture callback if available and tested, otherwise next owner turn cleanup. No persistent counters, reconstruct on load/turn. Yield appears in city totals, not necessarily tile tooltip. Engine cannot move mountains or model tectonics. No global terrain changes. Native ranged defense rules govern promotion. No gameplay test or schema verification performed.

## Acceptance tests
Before Engineering zero; after Engineering 4 worked hill Mines give +4/+4; flat, unworked, pillaged or foreign Mines give zero; resource hill Mines qualify; overlapping cities count only actual working city; reassign citizen and reconcile; capture clears dummy; reload and repeated reconciliation do not stack; verify 1–36 dummy scaling or fallback; ranged attack against Delegate gets defense bonus, melee does not; upgrade retains promotion; University retains native effects and adds +2 Production and +1 maintenance; Marathon costs scale, yields unchanged.

## Art and diplomacy
Slate #465563, moss #72875B, imperial gold #C6A15B. Gold-rimmed mountain silhouette with parliamentary benches; unit flag mountain peak; DoM 1024x768 stone assembly under clouds. Cities: First Summit, Quorum Ridge, Motion Pending, Old Granite, Faultline, Second Reading.
Greeting: "We have been expecting you for approximately three million years."
War: "The motion to crush you has passed unanimously."
Trade: "We offer a rock. It is a very senior rock."
Defeat: "We shall appeal this decision in the next geological epoch."
