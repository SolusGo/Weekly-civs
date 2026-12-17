# 057 — The Republic of the Night Shift
Date: 18 December 2026. Leader: Forewoman Mara Midnight. Capital: Graveyard Junction. Theme: industrial workers who keep civilization running after everyone else goes home. Human only (Playable=1, AIPlayable=0). BNW + Community Patch v151, SQL/XML only. Complexity 1/5; estimated skill floor 2/10, ceiling 6/10. Victory focus Production / Domination.

## UA — Somebody Has to Keep the Lights On
+1 Production from every worked Railroad-free or railroad-connected Lumber Mill (i.e. all worked Lumber Mills), and +1 Gold from every worked Lumber Mill. Unlock naturally with Construction or the installed baseline Lumber Mill prerequisite. No bonus on unworked or pillaged improvements, no bonus to roads, forests without mills, or mines. Use native trait improvement yield changes; no turn callbacks. Permanent yields unchanged on Marathon.

## UU — Night Patrol (Musketman)
Clone installed CP v151 Musketman including relational data, add +1 sight and free Sentry-equivalent custom promotion with +10% defense (not attack); sight bonus is intrinsic and lost on upgrade, defense promotion persists. Stock BNW reference: 150 Production, 24 combat, 2 movement, 2 sight, Gunpowder, no strategic resource, upgrades to Rifleman. Unique: 150 Production, 24 combat, 2 movement, 3 sight, +10% defense. No other changes. Native upgrade path, purchase rules and promotions retained. Do not add native Sentry as well; sight is from Units.BaseSightRange. Promotion cannot be selected normally.

## UB — All-Night Workshop (Workshop)
Clone installed Workshop: stock reference 120 Production, 2 Gold maintenance, +2 Production, +10% Production, one Engineer slot, Metal Casting, no prerequisite building in stock BNW. Add +1 flat Production and +1 Gold; unique stock-reference totals +3 Production, +1 Gold, +10% Production, one Engineer slot, 120 cost, 2 maintenance. Retain native internal trade route permissions and all other baseline effects.

## Strategy and balance
Preserve forests for Lumber Mills rather than chopping everything. Six worked mills give +6 Production and +6 Gold; a Workshop adds another +1 of each before modifiers. Patrols scout approaches and defend industrial cities. No direct Science, growth, happiness or offensive combat bonus. Forest-poor starts are weaker. Permanent yields and combat modifiers do not scale with game speed; native costs do. Balance is a proposal, not simulated.

## Implementation
Identifiers CIVILIZATION_NIGHT_SHIFT, LEADER_MARA_MIDNIGHT, TRAIT_KEEP_LIGHTS_ON, UNIT_NIGHT_PATROL, PROMOTION_NIGHT_WATCH, BUILDING_ALL_NIGHT_WORKSHOP. Use Trait_ImprovementYieldChanges for IMPROVEMENT_LUMBERMILL / YIELD_PRODUCTION and YIELD_GOLD, +1 each. Verify exact schema against CP v151. Clone unit and building rows and all applicable relation rows, use Civilization_UnitClassOverrides and Civilization_BuildingClassOverrides. Units.BaseSightRange +1; UnitPromotions.DefenseMod=10, LostWithUpgrade=0, CannotBeChosen=1; Unit_FreePromotions. Building_YieldChanges add +1 Production and +1 Gold to cloned baseline. No global changes to improvement yields. No custom DLL, VP or Lua needed if stock schema supported. Engine has no time-of-day or shift simulation; bonuses always active. Native improvement yield handling determines pillage behavior; verify. If trait table or sight field differs, inspect installed schema before implementing, do not invent a hook.

## Acceptance tests (unverified)
Worked mill gives +1 Production and Gold; unworked mill gives no city yield; pillage removes bonus; repair restores; non-owner gets no trait bonus; captured city follows current owner trait; Workshop retains Engineer slot and internal route functionality; Patrol has +1 sight and +10% defense only; upgrade retains defense but not intrinsic sight; save/reload and Marathon unchanged; AIPlayable=0. No gameplay tests performed.

## Lore and art
Mara founded the republic after the day shift took credit for an entire industrial revolution. Motto: We fixed it while you slept. City names: Graveyard Junction, Overtime, Third Shift, Breakroom, Coffee Reservoir, Dawn Handover. Gold-rimmed crescent moon over a gear; midnight navy #18243A and amber #E8B44F. Leader portrait: forewoman with lantern and clipboard; unit icon lantern-bearing musketeer; building icon illuminated workshop; unit flag crescent gear; Dawn of Man 1024x768 industrial town at night.
Greeting: Please keep your voice down. Management is asleep.
War: Your invasion has been added to tonight's maintenance schedule.
Attacked: Of course. Nobody ever attacks during business hours.
Trade: Can you sign here? The day shift will take credit tomorrow.
Denouncement: You left the machine running again.
Defeat: Fine. You can cover the weekend shift.
