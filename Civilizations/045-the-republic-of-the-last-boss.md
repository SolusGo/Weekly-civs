# Daily Surprise Civ V #045 — The Republic of the Last Boss

**Date:** 29 November 2026  
**Leader:** Lord Phase Two  
**Capital:** Final Arena  
**Motto:** *You thought that was my final form?*  
**Theme:** Video-game boss encounters and defensive military doctrine  
**Victory focus:** Defensive domination / Science  
**Complexity:** ★★★☆☆ — Moderate  
**Target:** BNW + Community Patch v151, human-only (Playable=1, AIPlayable=0).  
**Status:** Archived; implementation and gameplay unverified.

## Premise
A nation founded by retired video-game bosses. Every military academy teaches dramatic entrances, every fortress has a second health bar painted on the wall, and surrender is officially called a phase transition.

## UA — This Isn't Even My Final Form
At each owner-turn gameplay check, owned land military units with 1–50 HP inclusive receive a temporary **+15% general combat strength** promotion until the next owner-turn check. Units above 50 HP lose it at that check. Applies to melee and ranged land combat units, excluding embarked units, civilians, air and naval units. No territory restriction. The bonus is binary, never stacks, and does not heal or prevent death. Eligibility is sampled at the check, not continuously; healing or damage between checks does not change it. Use current HP (maximum HP minus damage). Standard 100 HP assumed; threshold is absolute 50 HP. Captured or gifted units must not retain the promotion under another civilization.

## UU — Phase Guardian (Swordsman replacement)
Clone active CP v151 Swordsman and associated data. Combat strength, cost, movement, sight, technology, Iron requirement and upgrade path unchanged. Receives a unique free promotion granting **+15% defense against ranged attacks**; persists on normal upgrades. No extra offensive strength. Stacks normally with earned promotions and UA. Use RangedDefenseMod after verifying schema.

## UB — Arena of Trials (Colosseum replacement)
Retains active CP v151 Colosseum cost, maintenance, prerequisites, happiness and other effects. Adds **+1 Science and +1 Culture per turn**. No extra happiness, slots or military experience. Captured building conversion follows normal rules.

## Strategy and balance
Ancient: play conventionally; preserve damaged units rather than treating them as disposable. Classical: Iron access enables Phase Guardians; Arenas give modest stable economic returns. Later: rotate wounded units carefully, use defensive terrain and ranged support; the UA remains useful without scaling infinitely. At 40 HP during a check, a unit receives +15% strength, not 15 HP or a second life. A unit at 51 HP gets nothing. Six Arenas grant +6 Science and +6 Culture per turn. Wounded-unit combat penalties still apply according to CP rules; the bonus is not guaranteed to offset them. The UA is intentionally weaker than a permanent combat bonus and cannot save a unit killed in one engagement. On Marathon all flat yields, HP thresholds and percentages stay unchanged; engine scales base production costs normally.

## Implementation
Identifiers: CIVILIZATION_LAST_BOSS, LEADER_PHASE_TWO, TRAIT_FINAL_FORM, UNIT_PHASE_GUARDIAN, BUILDING_ARENA_TRIALS, PROMOTION_BOSS_PHASE_TWO, PROMOTION_PHASE_GUARDIAN.
Use SQL/XML class overrides, Building_YieldChanges, Unit_FreePromotions and promotion CombatPercent/RangedDefenseMod (verify active schema). Mark temporary promotion unavailable through normal leveling and LostWithUpgrade where supported; reapply on next eligible check. Use GameEvents.PlayerDoTurn and iterate units, checking civilization, domain, military status, embarked status and damage via verified BNW/CP APIs. SetHasPromotion to exact boolean, never accumulate. On every player's turn remove temporary promotion from ineligible foreign owners. For immediate transfer cleanup, use verified CP capture/gift hooks if available; otherwise explicitly document that cleanup occurs at recipient's next turn check and test whether transfer copies the promotion. No custom DLL or mandatory VP intended. Exact instantaneous HP-triggered combat modifiers are not promised; this is deliberately sampled. Verify event order relative to natural healing; the observed HP at the callback is authoritative. No persistent ledger required. If upgrade or transfer hooks are absent, temporary promotion may persist until next check; test and document. Do not claim runtime verification.

## Acceptance tests
HP 1, 50, 51, 100; damage/healing between checks; melee/ranged units, embarked/civilian/naval exclusions; repeated reconciliation and reload; upgrade, gifting/capture and foreign ownership cleanup; compare ranged defense and normal attack; Colosseum baseline and capture conversion; Marathon cost scaling; human-only setup. Test promotion interaction with wounded-unit penalties.

## Diplomacy
Greeting: “Welcome to Final Arena. Please skip the cutscene if you've already seen it.”
War: “Congratulations. You've unlocked phase two.”
Attacked: “You attacked during my monologue? Unbelievable.”
Trade: “I'll exchange three Iron for your legendary loot. No refunds.”
Defeat: “Wait. There was supposed to be a third phase.”

## Art
Black and crimson with gold trim; emblem a cracked crown above two stacked health bars. Leader portrait: theatrical armored monarch on an oversized throne. Unit icon: shield with a cracked crown. Building icon: circular arena with dramatic banners. Dawn of Man: 1024×768, monumental arena and assembled guardians. Gold-rim circular icons and unit flag; use original assets, not existing game character art.
