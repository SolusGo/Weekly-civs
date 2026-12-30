# 066 — The Midnight Pyrotechnic Union

**Release:** 31 December 2026  
**Motto:** *“Every ending deserves an excessive amount of punctuation.”*  
**Theme:** New Year's Eve, festive industry and siege mobilisation  
**Complexity:** 2/5 (simple strategy, modest Lua)  
**Target:** Civilization V BNW + Community Patch v151; SQL/XML/Lua; no mandatory Vox Populi or additional DLL.  
**Human only:** `Playable=1`, `AIPlayable=0`.  
**Status:** Archived design; implementation and gameplay unverified.

## Identity and lore
Grand Marshal of Midnight Aurelia Fuse rules from Last Light. A guild of fireworks designers accidentally won a border war when its New Year's parade was mistaken for an invading army. The guild subsequently became a sovereign nation. Its annual celebration is funded by the Ministry of Excessive Enthusiasm; its military budget is filed under entertainment. The Union is a domination-oriented civilisation with a modest cultural fallback. Its strongest period is Medieval–Industrial.

## UA — The Grand Finale
- Golden Age duration modifier +25% from the beginning of the game; native duration calculation, other modifiers and rounding apply.
- During a Golden Age, all owned non-resisting, non-razing cities receive +25 percentage points to production of siege-class units (UNITCOMBAT_SIEGE), including puppets when they can train eligible units. No additional modifier to buildings, wonders, other unit combat classes, purchasing or upgrading.
- The conditional bonus is sampled at each owner-turn reconciliation; remains in effect until the next reconciliation. Golden Ages started/ended between samples do not toggle this particular bonus instantly. Native Golden Age effects retain their ordinary timing.
- One binary hidden building per eligible city, no stacking across consecutive/extended Golden Ages. No free Golden Ages, no change to the happiness threshold, no special calendar counter or real-time New Year's trigger.
- Example: 40 base production allocated to a siege unit receives 10 additional production from the UA in an active sampled turn, before rounding and assuming the same base. The native Golden Age production effect and other modifiers are separate. With the stock Forge's +15% land unit modifier, the two incremental modifiers contribute +40 percentage points in total, not 1.25 × 1.15; verify installed stacking. Eight such turns provide 80 extra production. At 20 base production, the UA contributes 5 per sampled turn. Permanent percentage modifiers remain identical on Marathon; native duration and training costs scale normally.

## UU — Grand Finale Battery (replaces Cannon)
Stock BNW reference vs unique target: base production 185 → 205; combat strength 14 → 14; ranged strength 20 → 20; range 2 → 2; movement 2 → 3; effective sight 1 → 1 (native limited visibility); unlock Chemistry; obsolete Dynamite; upgrade Artillery; no strategic resource requirement in stock BNW; native ranged-only siege, setup (normally one movement point), no defensive terrain bonuses, and +200% attack against cities retained. Retain normal purchase eligibility, costs and all native promotions/abilities.
Implementation: clone installed CP v151 Cannon, add 20 base cost and 1 intrinsic movement; no other changes. Extra intrinsic movement does not persist through upgrade. It can move, set up and potentially shoot in a single turn if enough movement remains and the engine permits it. No setup waiver, extra attack, extra range or splash damage. It still needs escorts.

## UB — Skyburst Foundry (replaces Forge)
Stock BNW reference vs unique target: base production 120 → 150; gold maintenance 1 → 2; +15% land-unit production unchanged; +1 production from each worked Iron tile unchanged; +1 local Happiness (was 0), +1 Culture (was 0); local improved Iron prerequisite removed; technology Metal Casting unchanged; no building prerequisite or specialist/Great Work slots in stock BNW. No strategic resource consumed by the building. Keep all other active CP Forge effects.
Implementation: clone active Forge baseline, add 30 cost, 1 maintenance, 1 Culture and 1 local Happiness; remove the clone's local Iron construction requirement only, not global Iron checks nor its worked Iron yield. Native local Happiness cap applies. Functions outside Golden Ages; a Foundry is not required for the UA. A city without Iron receives no Iron tile yield unless it actually works Iron under native rules.

## Strategy and balance
Ancient/Classical: play normally, secure luxuries and preserve positive happiness. Medieval: Metal Casting, build Foundries especially in productive cities without Iron; use Trebuchets during Golden Ages. Renaissance: Chemistry and Batteries; coordinate mobilisation with Great Artist Golden Ages or natural ones. Industrial and later: upgrade to Artillery, retain UA siege production but lose the Battery's movement bonus. Culture is a secondary route, not a direct Tourism bonus.
A 40-base-production city training siege gains 10 per sampled Golden Age turn from the UA; in stock-style additive rules a Foundry adds another 6 from its ordinary Forge effect. Without Golden Ages, the UA contributes no extra unit production. Outside siege training, only the native Golden Age extension matters. Opportunity costs: military maintenance, expensive Foundries and happiness investments, weak early game, no extra Science/Food/Tourism, no direct combat bonus. The +25% duration and restricted +25% production are provisional balance choices, not tested results. On Marathon, longer native Golden Ages and more expensive units keep the percentage bonuses the same. Do not multiply the percentages by game speed.

## Implementation
Identifiers: CIVILIZATION_MIDNIGHT_PYROTECHNIC_UNION, LEADER_AURELIA_FUSE, TRAIT_GRAND_FINALE, UNIT_GRAND_FINALE_BATTERY, BUILDING_SKYBURST_FOUNDRY, BUILDING_DUMMY_MIDNIGHT_SIEGE and its unique BuildingClass.
- Register civilization, leader, trait and art via ordinary SQL/XML. Use Civilization_UnitClassOverrides for UNITCLASS_CANNON and Civilization_BuildingClassOverrides for BUILDINGCLASS_FORGE. Clone active CP rows and applicable companion tables with new IDs/types. Preserve native upgrades, free promotions, AI roles, art fallback and prerequisites except specified changes.
- Traits.GoldenAgeDurationModifier = 25.
- Dummy: cost -1, zero maintenance, no other effect, no capture, unbuildable, unsellable; use NeverCapture where supported, verify prevention of sale and capture. Add Building_UnitCombatProductionModifiers (BuildingType, UnitCombatType, Modifier) = (BUILDING_DUMMY_MIDNIGHT_SIEGE, UNITCOMBAT_SIEGE, 25). Verify the actual v151 schema and combat class mapping. Use a nonconstructible building class and exclude it from normal UI as far as supported.
- GameEvents.PlayerDoTurn(playerID): reconcile each live player's cities, for Union players sample player:IsGoldenAge() once, normalize boolean return if needed (true or 1), then set exact dummy count 1 only for eligible cities; clear otherwise, including non-Union owners. Use city:GetNumRealBuilding() and city:SetNumRealBuilding() only if the count differs. Verify IsResistance/IsRazing and callback timing. A city founded or acquired between owner-turn samples can wait for the next sample. A transferred city must never carry a foreign owner's active dummy; clear it via native no-capture behavior and verified CityCaptureComplete handler where necessary. Reconstruct at next owner turn after load; don't resample mid-turn on load, preserve serialized building state and clear foreign-owned remnants. No cumulative yield awards or persistent Lua counters required. Single gameplay context, not UI callback.
- Units.Cost and Units.Moves for Battery. Buildings.Cost, GoldMaintenance, Happiness and Building_YieldChanges for Foundry; inspect CP schema for local Happiness and Culture handling. Remove only unique building's Iron rows from Building_LocalResourceAnds/Building_LocalResourceOrs where present; inspect any additional CP prerequisites. Do not alter ordinary Forge or global resources.
- Engine cannot natively simulate fireworks displays, splash damage or calendar festivities with these data fields. These are narrative; the mechanics use native Golden Ages, siege training and unit movement. Exact CP v151 yield settlement order is not verified; test when sampled modifier affects the actual production tick, including transition and save/load turns. If production tick precedes callback, document the resulting one-tick timing; no retroactive production. Do not use modern VP-only events or invent hooks. Hidden building may still appear in some UI contexts; no new UI required.
- References (stock BNW, not installed CP): https://civilopedia.app/civilization/5/brave-new-world/en-US/units/unit-cannon/ ; https://civilopedia.app/civilization/5/brave-new-world/en-US/buildings/building-forge/ ; https://modiki.civfanatics.com/index.php/CIV5Traits ; https://modiki.civfanatics.com/index.php/CIV5Buildings ; https://modiki.civfanatics.com/index.php/Player.IsGoldenAge_(Civ5_API) ; https://modiki.civfanatics.com/index.php/GameEvents.PlayerDoTurn_(Civ5_API).

## Proposed acceptance tests (not executed)
1. Ordinary turn: no siege modifier. Golden Age start at sample: exactly +25 percentage points on Catapult, Trebuchet, Cannon/Battery, Artillery and Rocket Artillery if their active class is siege; no bonus to Archer, melee, buildings, wonders, purchases or upgrades. Test actual city production delta and native Golden Age stacking.
2. Natural and Great Artist Golden Age durations: native +25% modifier with rounding and speed rules; extend active age without duplicate dummies.
3. End or begin Golden Age between samples: expected sampled state until next callback; verify actual production settlement order. Repeated callback cannot stack. No double payout on reload. Resisting and razing cities excluded at sample.
4. Capture, trade/liberation, city founding and save/load: no leaked dummy to foreign owners; eligible Union cities reconcile next owner turn. Other civilizations unaffected.
5. Battery cost, movement, sight, native setup and attack limits, no free splash, upgrade loses +1 intrinsic movement.
6. Foundry builds without local Iron, retains native land-unit modifier and worked Iron bonus, adds 1 local Happiness and Culture, 1 maintenance, 30 base cost; no effect on ordinary Forge. Check local cap and any national-wonder class prerequisites.
7. Marathon: same percentages and stat deltas; native costs/duration scale; no extra per-turn flat rewards.

## Artwork
Primary Midnight Violet #241B46; secondary Ember Coral #F06543; accent Imperial Gold #C6A15B. Circular gold-rimmed civilization icon: three fireworks over a midnight skyline. Leader: Aurelia in formal midnight uniform holding a ceremonial countdown clock. UU icon: bronze siege battery under stylised starbursts. UB icon: foundry with luminous paper lanterns. Unit flag: three golden sparks. Dawn of Man: skyline reflected in a river beneath midnight fireworks (1024×768). Use existing art until custom assets are provided.
City names: Last Light, Ten Seconds, Skyburst, Grand Finale, Fusewick, Sparkhaven, Midnight Bay, Morning After.

## Original diplomacy
Greeting: “Welcome! Please stand behind the ceremonial line.”
Trade: “We offer magnificent displays. The noise is complimentary.”
Declaration of war: “Ten. Nine. Eight...”
Denouncement: “Your national celebrations lack ambition.”
Defeat: “We have run out of fireworks, but not enthusiasm.”

Distinct from #003's fixed six-turn production/science chime, #006's unit-triggered city festivals and #035's WLTKD city yields: this uses the ordinary empire-wide Golden Age system to mobilise siege production. No existing entries modified. 
