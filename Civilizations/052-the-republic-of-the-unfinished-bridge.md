# Daily Surprise Civ V #052 — The Republic of the Unfinished Bridge

**Date:** 6 December 2026  
**Leader:** Chief Engineer Mara Span  
**Capital:** Farbank  
**Motto:** The other side is a matter of time.  
**Theme:** Infrastructure fantasy / river engineering  
**Victory focus:** Production / Domination  
**Complexity:** 1/5 — SQL/XML only  
**Target:** BNW + Community Patch v151; human-only (Playable=1, AIPlayable=0).  
**Status:** Archived; implementation and gameplay unverified.

## Premise
A nation founded by engineers whose first bridge was never completed. Rather than admit defeat, they built an entire economy around river crossings. Their constitution is printed on the back of a bridge blueprint; the final page is still missing.

## UA — The Other Side
Worked river-adjacent tiles yield +1 Gold, using the native trait river yield mechanic. No bonus on non-river tiles, no bonus merely for owning unworked tiles. City-center eligibility follows native river yield handling; no separate scripted city-center award. Multiple river edges do not stack. No free roads or actual bridges.

## UU — Span Guard (Swordsman replacement)
Retain active CP v151 Swordsman cost, combat strength, movement, sight, technology, resources, baseline promotions and upgrade path. Grants the existing Amphibious promotion for free (native removal of river-crossing and amphibious attack penalties). Promotion persists through ordinary upgrades. No extra movement or combat strength. The amphibious landing benefit is intentional, not a river-only approximation.

## UB — Bridgeworks (Water Mill replacement)
Retain active CP v151 Water Mill cost, maintenance, technology, river-city requirement, baseline yields and other properties. Add +1 Production and +1 Gold per turn. No extra slots or percentage modifiers. Only eligible cities can construct it.

## Strategy and balance
Settle along rivers, work productive river tiles and prioritize Water Mills. Use Span Guards to attack across rivers without the ordinary crossing penalty. River-poor maps weaken both the UA and UB; no special Happiness, Science, or growth beyond baseline buildings. Six cities working four eligible river tiles each and containing six Bridgeworks yield +30 Gold and +6 Production per turn before ordinary modifiers (assuming 24 eligible tiles total, including any qualifying city centers). Flat yields and promotion effects unchanged on Marathon; engine scales ordinary costs. Estimated skill floor 2/10, ceiling 5/10; no simulation performed.

## Implementation
Identifiers: CIVILIZATION_UNFINISHED_BRIDGE, LEADER_MARA_SPAN, TRAIT_OTHER_SIDE, UNIT_SPAN_GUARD, BUILDING_BRIDGEWORKS. Register normal civilization/leader and class overrides. Use Trait_RiverYieldChanges (verify installed schema and native city-center handling), Unit_FreePromotions with PROMOTION_AMPHIBIOUS, and Building_YieldChanges. Clone active replacement rows and related tables; add to existing yields rather than overwrite. Preserve river eligibility and all baseline requirements. No gameplay Lua, custom DLL or mandatory Vox Populi intended. Civ V cannot represent individual constructed bridges as independent tile objects through these mechanics; road/bridge movement rules remain vanilla/CP. If native trait table is missing, report blocker rather than silently changing UA. Verify promotion behavior against installed CP v151.

## Acceptance tests
Compare worked/unworked river and non-river tiles; test city center and multiple river edges. Verify Water Mill eligibility, yields, costs and capture conversion. Test Span Guard attacks across river, amphibious landing, ordinary attack, and upgrade persistence. Test save/load, Marathon cost scaling, human-only selection and coexistence with other mods.

## Artwork and diplomacy
River teal #23656A, stone grey #81888A, imperial gold #C6A15B. Gold-rimmed icon: two bridge arches with a missing central span. Leader portrait: engineer with rolled plans. Unit flag: bridge arch. Dawn of Man 1024×768: bustling river city with unfinished monumental bridge. City names: Farbank, Halfspan, Pier Nine, Abutment, Nextbank, Pending Crossing.

Greeting: “Welcome! The bridge will be ready by next Thursday. We have not specified a year.”
War: “We are extending our infrastructure into your territory.”
Attacked: “They have crossed the river without submitting a permit!”
Trade: “We offer excellent stone. Please do not ask where it was supposed to go.”
Defeat: “At least the bridge is now somebody else's problem.”
