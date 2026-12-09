# 056 — The Kingdom of the Paper Sea
Date: 10 December 2026. Theme: fantasy origami maritime civilization. Complexity 2/5. Victory: Culture / Diplomacy. Leader Admiral Nami Fold; capital Creasehaven. Human only (Playable=1, AIPlayable=0). BNW + Community Patch v151, no VP or custom DLL.
## Premise
A guild of paper folders mistook a bathtub regatta for a naval founding myth. Their ships are actually wooden; the paper fleet is ceremonial. Every treaty is folded into a crane.
## UA — A Thousand Folds
Each owned coastal city receives +2 base Culture per turn if it has a completed Lighthouse-class building and a completed Amphitheater-class building. One bonus per city, no stacking; puppets qualify, resistance excluded at owner-turn sample. Coastal means native city:IsCoastal() (engine water-area rules). No bonus without both buildings. No Tourism or Great Person points. Flat +2 unchanged on Marathon.
## UU — Foldwing (Caravel)
Clone active CP v151 Caravel: stock BNW reference 20 strength, 120 Standard production, 4 movement; active CP baseline controls all stats except +1 intrinsic movement (stock reference 5 total). Retain sight, tech (Astronomy in stock), resources, melee naval domain, promotions, upgrade path and all restrictions. Extra movement disappears on upgrade. No combat bonus, no paper ship fragility.
## UB — Paper Dock (Lighthouse)
Clone active CP Lighthouse (stock reference 75 Standard production, 1 maintenance, Optics); preserve coastal requirement, all yields, prerequisites, slots, purchase and capture behavior. Add +1 base Gold and +1 base Production per turn; no extra sea tile yields. Counts as Lighthouse class for UA. All flat bonuses unchanged on Marathon; native costs scale normally.
## Strategy and balance
Settle coastal cities, build Paper Docks early, Amphitheaters to activate Culture, explore with Foldwings and seek trade partners. Six qualifying cities yield +12 Culture, +6 Gold and +6 Production if all six have docks; 12 yield +24/+12/+12. No inland UA, no science, happiness, tourism or direct military advantage. Wide coastal growth constrained by ordinary happiness and naval vulnerability. Skill floor 2/10, ceiling 5/10, estimates only.
## Implementation
CIVILIZATION_PAPER_SEA, LEADER_NAMI_FOLD, TRAIT_THOUSAND_FOLDS, UNIT_FOLDWING, BUILDING_PAPER_DOCK, BUILDING_DUMMY_PAPER_CULTURE. SQL/XML clone active baseline and dependent rows, override unit/building classes, Units.Moves baseline+1, Building_YieldChanges. Lua GameEvents.PlayerDoTurn iterates owned cities; check city:IsCoastal(), not city:IsResistance(), and GetNumBuilding for any building in each required class (verify APIs in CP v151). SetNumRealBuilding(dummy,1 or 0), never increment. Dummy has +2 Culture, no cost/maintenance/slots, unbuildable/unsellable, conquest survival disabled. Capture cleanup via verified CityCaptureComplete signature, clear old-owner dummy immediately; new owner gets next sample. Reload preserves sampled state; do not resample midturn. Check callback ordering and actual coastal predicate, including lakes; native eligibility controls. No physical folding, paper ship material or dynamic naval physics. Native capture conversion and free buildings count if completed; no continuous building-sale listener, changes apply next owner check. Test coastal with neither/one/both, inland with both, duplicate class buildings, resistance, puppet, capture, reload, Caravel movement and upgrade, baseline Lighthouse effects, Marathon. No gameplay tests performed.
## Lore and art
Colors indigo #293B69, paper ivory #F1E6CC, gold #C6A15B. Gold-rimmed origami crane over waves; leader in admiral coat holding folded chart; UU folded sail, UB dock with paper lanterns, flag crane, Dawn of Man 1024x768 harbour of wooden ships with ceremonial paper flotilla. Cities Creasehaven, Valley Fold, Craneport, Unfolding, Paperwake, Dry Ink.
Greeting: Welcome aboard. The fleet is waterproof. The constitution is not.
War: Consider this our formal declaration, folded diagonally.
Attacked: WHO BROUGHT WATER TO A NAVAL BATTLE?
Trade: Your treaty is now a swan.
Defeat: Please recycle the empire responsibly.
