# Daily Surprise Civ V #051 — The Embassy of Inanimate Objects

**Release:** 5 December 2026
**Leader:** Ambassador Granite (a rock on a velvet cushion)
**Capital:** Permanent Address
**Motto:** We stand firmly on our position.
**Theme:** Absurd fantasy diplomacy; furniture and household objects demand representation.
**Victory focus:** Diplomacy / Culture
**Complexity:** 2/5 — light Lua
**Target:** BNW + Community Patch v151; human-only (Playable=1, AIPlayable=0).
**Status:** Archived; implementation and balance unverified.

## Premise
A diplomatic summit accidentally seated a rock in place of a missing ambassador. Its refusal to interrupt anyone was hailed as a breakthrough in international relations. Soon chairs, kettles and doorstops demanded diplomatic representation. Granite has never lost an argument, although it has never participated in one.

## UA — A Very Stable Relationship
At each owner-turn callback, count distinct living minor civilizations for which the Embassy is the current ally. Grant +1 Culture and +1 Gold per qualifying ally in the current capital, capped at six allies (+6 Culture and +6 Gold). No capital means no bonus. Friends, dead minors, and other players' allies do not qualify. The bonus is sampled, not continuous; changes after the callback take effect at the next check. No direct influence, votes, or free alliances. No bonus in other cities.

## UU — Diplomatic Doorstop (Spearman replacement)
Retain the active CP v151 Spearman's strength, cost, movement, sight, technology, resource requirements, anti-mounted promotion, all other baseline properties and upgrade path. Add +20% defense against ranged attacks via a unique free promotion, retained through upgrades. No additional melee defense or offensive modifier. The unit is a normal mobile land combat unit, not a literal stationary object.

## UB — Office of Object Affairs (Constabulary replacement)
Retain all active CP v151 Constabulary properties, including espionage defense, cost, maintenance, prerequisites, and any baseline yields. Add +2 Culture and +2 Gold per turn. No extra spy, specialist slot or influence. This is a flat yield addition before ordinary modifiers.

## Strategy and balance
Ancient–Classical: explore and protect your territory with Doorstops; pursue city-state quests and selective alliances rather than indiscriminate gifts. Medieval: maintain allies and use capital Culture to advance policies. Renaissance onward: build Offices in developed cities to support diplomatic spending. Six allies and eight Offices yield +22 Culture and +22 base Gold per turn, before modifiers. Two allies and no Offices yield +2 of each. The UA cap prevents unlimited scaling in huge maps; the late UB is intentionally modest. No special Happiness, Science or direct vote generation. Losing allies weakens the capital economy; maps with few minors constrain the UA. Marathon: flat yields and promotion unchanged; costs and influence mechanics follow engine scaling.

## Implementation
Identifiers: CIVILIZATION_INANIMATE_EMBASSY, LEADER_GRANITE, TRAIT_STABLE_RELATIONSHIP, UNIT_DIPLOMATIC_DOORSTOP, PROMOTION_DOORSTOP, BUILDING_OBJECT_AFFAIRS, BUILDING_DUMMY_OBJECT_ALLIES_1 through _6.
Register civilization, leader, trait and class overrides in SQL/XML. Clone active baseline rows and companion tables. Add promotion through Unit_FreePromotions; verify UnitPromotions.RangedDefenseMod in installed CP v151. Use Building_YieldChanges for UB flat yields.
Gameplay Lua: GameEvents.PlayerDoTurn; enumerate minor player slots (verify GameDefines.MAX_MAJOR_CIVS and MAX_CIV_PLAYERS), check IsAlive(), IsMinorCiv(), and GetAlly() against owner ID. Use GetCapitalCity() and SetNumRealBuilding() to reconcile six mutually exclusive hidden dummy buildings with flat Culture and Gold equal to tier. Clear all other tier buildings from every owned city and clear stale bonuses for non-owners. Dummies unbuildable, unsellable, no maintenance, no capture persistence; use CityCaptureComplete for cleanup, verify callback signature. Preserve sampled tier on reload rather than resampling midturn; next owner turn reconciles. No per-frame/UI-dependent processing. Verify exact APIs and callback order in installed v151; if unavailable report blocker rather than inventing hooks. Native BNW does not simulate object ambassadors, and the design does not alter diplomacy AI. No custom DLL or mandatory Vox Populi.
## Acceptance tests
0/1/6/7 allied minors => 0/1/6/6 of each yield; friends and dead minors excluded; alliance lost after check persists until next check; capital relocation and capture remove old bonuses and reconcile next turn; reload does not duplicate or resample; no capital => zero; ranged defense works only against ranged attacks and persists on upgrade; Constabulary baseline espionage defense retained; Standard and Marathon flat yields identical; human-only selection. Verify dummy buildings do not affect building counts used by other mechanics or become purchasable.

## Diplomacy
Greeting: “Ambassador Granite will see you now. Please allow three to five business centuries for a response.”
War: “Our position is immovable.”
Attacked: “You have mistaken our silence for consent.”
Trade: “The kettle has reviewed your proposal. It is boiling.”
Defeat: “Granite remains in office. Technically, it remains on the desk.”

## Artwork
Gold-rimmed icon: a grey rock on a burgundy velvet cushion; leader portrait: the same rock at a diplomatic desk; UU icon and flag: bronze doorstop; UB icon: embassy with a kettle and chair in its windows. Dawn of Man 1024×768: grand diplomatic hall filled with objects seated at a conference table. Colours: Slate #59636D, Burgundy #702D45, Gold #C6A15B. Cities: Permanent Address, Table of Negotiations, Standing Committee, The Waiting Room, Neutral Shelf, Fixed Position.
