# Daily Surprise Civ V #050 — The Republic of the Last Coin

**Release:** 4 December 2026
**Leader:** Treasurer Aurelia Penn
**Capital:** Copperkeep
**Motto:** *A penny saved is a national emergency avoided.*
**Theme:** Fantasy fiscal austerity and emergency reserves
**Victory focus:** Diplomacy / Production
**Complexity:** 2/5 — light Lua
**Target:** BNW + Community Patch v151; Playable=1, AIPlayable=0
**Status:** Archived; implementation and balance unverified.

## Premise
Founded by a treasury clerk who discovered the royal vault contained precisely one coin, the Republic treats cash reserves as sacred. Its constitution requires the finance minister to count the treasury twice before lunch. The last coin is displayed in a vault guarded by an entire regiment.

## UA — Rainy Day Fund
At each owner-turn callback, sample current treasury Gold G. Each owned city receives a flat +1 Production per turn for each complete 200 Gold in the treasury, capped at +3 Production per city. On Marathon the thresholds are 600/1200/1800 Gold; on Standard 200/400/600. For other speeds multiply 200 by GameSpeeds.TrainPercent/100 and round up to an integer (minimum 1). The bonus is a snapshot until the next owner-turn callback, not a continuous treasury check. No Gold is consumed; negative treasury counts as zero. All cities including puppets qualify; resistance and ordinary engine restrictions still apply. No interest, no bonus Gold, no additional purchase discount. New or captured cities first qualify at the next owner-turn check; remove stale dummy buildings on capture. At six cities the maximum is +18 Production/turn. Holding reserves means foregoing immediate purchases; the cap prevents runaway scaling.

## UU — Vault Guard (Pikeman replacement)
Clone the active CP v151 Pikeman and all companion data. Base cost, strength, movement, sight, prerequisites, resources, anti-mounted abilities and upgrade path unchanged. Gains unique promotion Copper Wall: +15% general defense (DefenseMod=15), no attack bonus. Promotion retained on normal upgrades; unavailable through ordinary leveling. This is not limited to the capital or treasury level.

## UB — Emergency Treasury (Bank replacement)
Clone the active CP v151 Bank, including costs, maintenance, prerequisites, specialist slots, yields and percentage modifiers. Adds +2 flat Gold and +1 flat Culture per turn, no extra slots. No treasury-dependent effect. Ordinary capture/conversion rules apply.

## Strategy and balance
Ancient: accumulate reserves while expanding carefully; do not sacrifice survival for the threshold. Medieval: use Vault Guards to protect cities and trade routes. Renaissance: build Emergency Treasuries to replenish reserves and support diplomatic purchases. Late game: spend down reserves when decisive purchases outweigh temporary production. Six Banks provide +12 base Gold and +6 Culture before modifiers; at maximum UA six cities add +18 base Production. No happiness, science, growth or direct wonder modifier; flat production can still contribute to wonders through ordinary engine rules. Wide empires benefit more but face normal expansion penalties. Balance is a design estimate, not a simulation.

## Implementation
Identifiers CIVILIZATION_LAST_COIN, LEADER_AURELIA_PENN, TRAIT_RAINY_DAY_FUND, UNIT_VAULT_GUARD, PROMOTION_COPPER_WALL, BUILDING_EMERGENCY_TREASURY, BUILDING_DUMMY_RESERVE_1/2/3.
Use SQL/XML civilization and class overrides, Unit_FreePromotions, UnitPromotions.DefenseMod, Building_YieldChanges. Use GameEvents.PlayerDoTurn, Players[playerID]:GetGold(), player:Cities(), GameInfo.GameSpeeds and city:SetNumRealBuilding() for mutually exclusive hidden dummy buildings with +1/+2/+3 Production. Set all three dummy counts to 0 or 1 based on sampled tier, never increment. Process non-owner cities to remove stale dummies; use GameEvents.CityCaptureComplete for immediate capture cleanup, with next owner-turn cleanup as fallback. Dummies must be unbuildable, zero maintenance, no slots, no conquest survival (NeverCapture), no sale or visible normal construction entry. Preserve saved snapshot on reload; do not resample on UI refresh. Verify installed CP v151 schema and hooks, including timing of PlayerDoTurn relative to yield processing. The snapshot may affect the next production processing rather than the current one; document observed timing. No real-time treasury listener, no forced spending restriction, no custom DLL or mandatory VP. Snapshot spending after the check is intentionally allowed; repeated spending cannot stack the bonus. Guard against duplicate initialization and ownership changes.

## Acceptance tests
Standard treasury 199/200/399/400/599/600/10000 gives tiers 0/1/1/2/2/3/3. Marathon 599/600/1199/1200/1799/1800 gives 0/1/1/2/2/3. Negative gold gives zero. Test purchase after snapshot, next turn downgrade, save/reload preserving tier, city founding/capture/puppets/resistance, no duplicate dummies, normal Bank conversion, Vault Guard attack versus defense and upgrade retention, game speed costs not double-scaled. Test wonder production uses ordinary flat yield. Human-only selection.

## Lore and diplomacy
Greeting: “Welcome to Copperkeep. Please do not touch the emergency coin.”
War: “We have budgeted for your defeat.”
Attacked: “This was not in the quarterly forecast!”
Trade: “We accept gold, gold, and occasionally gold.”
Defeat: “At least the accounts balance.”
City names: Copperkeep, Rainyday, Pennybridge, Ledgerhall, Reserve, Lastfarthing.
Artwork: gold-rimmed coin with a tiny padlock; leader in ceremonial accountant robes; unit flag locked chest; UB icon vault; 1024x768 Dawn of Man showing a grand vault containing one coin. Colours: Treasury Green #244B39, Copper #B87333, Gold #C6A15B.
