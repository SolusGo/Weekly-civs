# 061 — The League of Misassigned Professionals

Date: 26 December 2026. Design archive only; implementation and gameplay tests unverified.
Leader: Chief Recruitment Officer Mabel Mismatch. Capital: Wrong Department.
Theme: absurd bureaucracy, interdisciplinary specialists, versatile early defense.
Victory focus: Culture / Diplomacy (with secondary Science potential). Complexity 3/5.
Target: Civ V Brave New World + Community Patch v151, SQL/XML/gameplay Lua only, no mandatory Vox Populi or custom DLL, Playable=1, AIPlayable=0.

## Premise
A national recruitment agency accidentally shuffled every citizen's qualifications. Engineers were assigned to libraries, historians to accounting, and accountants to the army. Instead of correcting the mistake, the League made interdisciplinary employment a constitutional principle. Its national slogan: "Experience in a related field is strictly prohibited." No literal job reassignment is required in game.

## UA — Cross-Departmental Experience
At each owner-turn reconciliation, each owned city not in resistance earns +2 base Gold and +1 base Culture per distinct occupied specialist profession beyond the first, capped at three increments per city. Count only the six BNW professions Scientist, Engineer, Merchant, Writer, Artist, Musician, and only if at least one citizen is currently assigned to that profession; default Citizen/unemployed, empty slots, Great People units and passive Great Person points do not count. Puppets qualify if their actual assignments meet the rules. No technology gate. No bonus in resistance. All native specialist yields and GPP remain intact.

| Distinct occupied professions | Gold | Culture |
|---:|---:|---:|
| 0–1 | 0 | 0 |
| 2 | 2 | 1 |
| 3 | 4 | 2 |
| 4–6 | 6 | 3 |

Three Scientists plus one Engineer count as two professions (+2 Gold/+1 Culture); one Scientist, one Engineer, one Merchant and one Writer count as four (+6/+3). Six cities each with three professions yield +24 Gold and +12 Culture before modifiers. No direct Food, Science, Production, GPP, Happiness or Tourism from UA. Citizen assignments are sampled at reconciliation, not continuously; the snapshot lasts until the next reconciliation unless city ownership changes. No one-time payouts or persistent counters.

## UU — Emergency Substitute (Spearman)
A civilian with a certificate in something entirely unrelated who has been urgently reassigned to military duty.

| Stat | Stock BNW Spearman | Emergency Substitute |
|---|---:|---:|
| Base Production cost | 56 | 66 |
| Combat strength | 11 | 11 |
| Movement | 2 | 3 |
| Sight | 2 | 2 |
| Ranged attack | None | None |
| Strategic resource | None | None |
| Technology | Bronze Working | Bronze Working |
| Anti-mounted modifier | +50% | +50% |
| Upgrade / obsolescence | Pikeman / Civil Service | Same |

Implementation clones the active CP v151 Spearman and all relevant child rows, adds 10 base Production and one intrinsic movement; retain actual CP stats and native promotions, faith-purchase eligibility and other native behavior. The extra movement does not persist on upgrade; normal terrain, zone of control and combat movement rules apply. No move-after-attack grant. Standard BNW stats above are illustrative of the replacement; CP v151 database is authoritative.

## UB — Institute of Unrelated Qualifications (Library)
A library staffed by engineers because the civil-service examination was printed upside down.

| Stat | Stock BNW Library | Institute |
|---|---:|---:|
| Base Production cost | 75 | 90 |
| Maintenance | 1 | 1 Gold |
| Science | +1 per 2 population | Same |
| Specialist slots | 0 | 1 Engineer |
| Great Work slots | 0 | 0 |
| Technology | Writing | Writing |
| Prerequisite building | None | None |

Clone active CP v151 Library with all relevant child rows; +15 base Production, add one Engineer specialist slot using Buildings.SpecialistType and SpecialistCount. Preserve existing baseline effects. Expected baseline is no specialist slots; if the installed Library already has Engineer slots add one, if it has a different occupied slot type fail validation and explicitly reconcile design rather than silently replacing that type (one specialist type per building). Engineer uses native specialist yields/GPP (stock BNW +2 Production and +3 Great Engineer points per assigned citizen per turn), not free output; consumes an actual citizen. Native Library class prerequisites, purchase and free-building interactions must remain valid.

## Strategy and balance
Ancient: Writing gives an early Engineer option, but assigning it costs a worked tile; defend expansion with mobile substitutes. Classical: Currency Markets or Writers' Guild enable a second profession. Medieval: Workshops and Universities open more categories; prioritize food and growth so cities can staff diverse jobs. Spread guilds if that helps more cities hit a useful tier, or concentrate them for Great People generation. Late: use Gold for city-state influence and Culture for policies; build actual tourism if seeking cultural victory. Specializing heavily in a single profession may still be optimal in a city. No yield just for constructing a slot. Early Great Engineer generation is a balance risk: test early wonder timings and science-vs-growth opportunity costs. Base cost surcharges scale natively with game speed; permanent UA yields, intrinsic movement and specialist-slot counts do not scale. No simulations performed.

## Implementation
Identifiers: CIVILIZATION_MISASSIGNED_PROFESSIONALS, LEADER_MABEL_MISMATCH, TRAIT_CROSS_DEPARTMENTAL_EXPERIENCE, UNIT_EMERGENCY_SUBSTITUTE, BUILDING_UNRELATED_QUALIFICATIONS, BUILDING_DUMMY_MISASSIGNED_TIER_1/2/3 (separate building classes).
Use Civilization_UnitClassOverrides and Civilization_BuildingClassOverrides for replacements. Units.Moves, Units.Cost; Buildings.Cost, SpecialistType, SpecialistCount. Copy relevant native Unit_* and Building_* rows including free promotions, class prerequisites and per-population yields; do not modify base Spearman or Library.
Use GameEvents.PlayerDoTurn to reconcile cities. Resolve six specialist IDs by name from GameInfoTypes, validate all exist in installed BNW/CP. City:GetSpecialistCount(id) is the documented API. Count >0, then tier = math.max(0, math.min(3, distinct-1)); return 0 in resistance or for non-League owners. Use three mutually exclusive unbuildable, unsellable, maintenance-free, noncapturable dummy buildings with exact Gold/Culture yields (2/1,4/2,6/3); use Building_YieldChanges and verify displayed Culture and yield accrual against CP v151. Set counts to exactly 0 or 1 with City:SetNumRealBuilding, only change if necessary. Use Cost=-1, NeverCapture=1 and other supported dummy flags; verify selling/UI behavior rather than assuming hidden from all UI. No global Specialist changes. Reconcile all owners' cities on their turns to remove stale dummies. On CityCaptureComplete clear any UA dummies on ownership change, then allow new owner's next turn to recalculate; verify hook signature and ordering in installed CP v151. Save/reload retains dummy state and next owner turn reconstructs it. Do not trigger on arbitrary UI redraws. O(6 * cities) specialist queries, no map scans.
Engine limitations: specialist type is a single building field; no new profession, forced reassignment, dual job or custom citizen interface. Bonus is city-level, not an individual specialist tooltip. Turn snapshot can lag citizen assignment/resistance changes; exact native yield collection ordering needs testing and the intended rule is the sampled state, not live recalculation. CP v151 build and tests have not been run. Native stock reference: https://civilopedia.app/civilization/5/brave-new-world/en-US/units/unit-spearman/ and https://civilopedia.app/civilization/5/brave-new-world/en-US/buildings/building-library/ ; specialist API: https://modiki.civfanatics.com/index.php/City.GetSpecialistCount_(Civ5_API).

## Proposed acceptance tests
0/1 profession -> no bonus; 2 -> 2 Gold/1 Culture; 3 -> 4/2; 4/5/6 -> 6/3. Repeated copies of same profession, empty slots, unemployed citizens and passive GPP do not inflate count. Reassign or remove last citizen of a profession -> correct tier next reconciliation. Resistance -> zero next reconciliation; puppet with actual qualifying assignments -> normal reward. Duplicate callback -> no stack; capture -> clear old dummies; save/load -> same sampled state and correct next-turn recalculation. Institute retains Library science and enables one actual Engineer; check normal GPP, National College prerequisite, free buildings, and early Great Engineer timing. Substitute +1 movement, normal combat/terrain/resource behavior, no extra movement after upgrade. Marathon -> same flat UA yields and movement, native cost scaling. Test large empire turn cost. All tests pending.

## Lore and art
Colors: Bureaucratic Teal #285A60, Form Beige #E8DDC6, Imperial Gold #C6A15B. Icon: gold-rimmed crossed wrench and quill over a misfiled personnel form. Leader: Mabel with two incompatible certificates. UU icon: soldier with a spear and an accounting ledger. UB icon: bookshelves with a mechanical workshop. Unit flag: crossed wrench and quill. Dawn of Man: grand civil-service examination hall with mislabelled doors, 1024x768.
City names: Wrong Department, Transfer Pending, Human Resources, Second Interview, Job Description, Please Hold, Other Duties, Probation.
Fictional diplomacy:
Greeting: "Welcome! Your qualifications suggest you should be our admiral."
War: "Our accountants have requested a more hands-on role."
Trade: "We can offer excellent engineers. They are currently licensed as poets."
Denouncement: "You have been marked unsuitable for your current position."
Defeat: "I suppose we should have hired an actual general."
