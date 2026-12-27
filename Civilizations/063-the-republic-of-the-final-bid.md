# 063 — The Republic of the Final Bid

Date: 28 December 2026. Theme: absurd commercial fantasy, land auctions and opportunistic cavalry.
Leader: High Auctioneer Octavia Hammer. Capital: Lot Number One. Primary victory: Diplomacy; secondary: Domination. Complexity: 1/5 (SQL/XML only), skill floor 2/10, skill ceiling 7/10 (design estimates).
Target: Civilization V BNW + Community Patch v151 only. Human-only by default (Playable=1, AIPlayable=0). Status: Archived design; implementation and gameplay unverified.

## Premise
After an auctioneer accidentally sold the national parliament, the citizens decided that public auctions were a superior form of government. Every vacant plot is considered a lot, national cavalry enforces repossessions, and cabinet meetings begin at a reserve price. Motto: "Going once. Going twice. Sovereign."

## UA — Everything Has a Reserve Price
- From the start of the game, apply a -40% modifier to the Gold cost of buying plots (Traits.PlotBuyCostModifier=-40).
- Apply a +25% modifier to the Culture threshold for natural city border expansion (Traits.PlotCultureCostModifier=25). This is a cost penalty, not a reduction in Culture generation or a social policy cost increase.
- Applies to all owned cities, no cap, no tech prerequisite. Only native eligible plot purchases and native culture expansion are affected. No buying enemy land, expanded purchase radius, automatic auction, bidding against other players, sale of plots or rebate.
- Illustrative otherwise-unmodified base plot prices of 50/100/150 Gold become 30/60/90 before engine rounding, minimums and other modifiers. An otherwise-unmodified 100-Culture border threshold becomes 125 before engine modifiers. Native pricing is authoritative.
- Other trait/policy/building modifiers and game-speed scaling follow native rules; no separate multiplication in Lua.

## UU — Repossession Cavalry (Knight)
| Statistic | Stock BNW Knight reference | Repossession Cavalry reference |
|---|---:|---:|
| Base Production cost | 120 | 130 |
| Combat | 20 | 20 |
| Ranged combat | 0 | 0 |
| Movement | 4 | 4 |
| Base sight | 2 | 2 |
| Horses | 1 | 1 |
| Technology | Chivalry | Chivalry |
| Obsolete tech | Military Science | Military Science |
| Upgrade | Cavalry | Cavalry |
| Move after attack | Yes | Yes |
| Defensive terrain bonuses | No | No |
| City attack modifier | -33% | -33% |
| Movement spent pillaging | Native cost | 0 |

Clone active CP v151 Knight and its relational rows, add 10 base Production cost and unique Lien Enforcement promotion cloned from PROMOTION_FREE_PILLAGE_MOVES; set LostWithUpgrade=0 and CannotBeChosen=1 on the clone only. Preserve inherited Knight abilities, purchase/faith rules, prerequisites, resource requirements and upgrade path; the active CP baseline takes precedence over stock numbers. No extra pillage Gold, heal, attacks or movement. All ordinary pillage eligibility rules apply, including any remaining-movement requirement, war restrictions and valid improvements. Promotion persists through upgrades subject to native validity rules, not a civilization-wide trait. Use ordinary Knight art until custom art exists.

## UB — National Auction House (Bank)
| Statistic | Stock BNW Bank reference | National Auction House reference |
|---|---:|---:|
| Base Production cost | 200 | 210 |
| Maintenance | 0 | 0 |
| Flat Gold | +2 | +4 |
| Gold modifier | +25% | +25% |
| Flat Culture | 0 | +1 |
| Merchant slots | 1 | 1 |
| Great Work slots | 0 | 0 |
| Technology | Banking | Banking |
| Required building class | Market | Market |
| Local plot Culture cost modifier | 0 | -25 percentage points |
| Incoming international trade route Gold | +1 to owner and +1 to route owner | unchanged |

Clone active CP v151 Bank plus all relational rows; add 10 base Production cost, +2 flat Gold and +1 flat Culture and subtract 25 percentage points from Buildings.PlotCultureCostModifier. Retain normal Bank effects, including specialist, native trade-route and national building prerequisite behavior. Local border cost modifier is intended to offset the UA's +25 points under additive engine rules; verify actual stacking and rounding instead of hard-coding a final threshold. Does not modify social policy costs, purchase radius or other cities' border costs. No custom auction interface.

## Strategy and balance
Ancient: settle with useful resources just outside starting borders, budget for essential tiles rather than waiting for culture.
Classical: use Markets and luxury sales to finance acquisitions; do not buy useless land just because it is discounted.
Medieval: Repossession Cavalry can pillage then reposition using remaining movement; protect them from anti-mounted units and use normal siege support for cities.
Renaissance onward: Auction Houses help fund land acquisition, unit upgrades and city-state influence; local culture cost relief makes mature cities less dependent on paid expansion.
Example: buying 12 tiles at an illustrative unmodified 100 Gold each costs 720 instead of 1200, saving 480 before rounding/stacking. Six Auction Houses provide +12 base Gold and +6 Culture per turn beyond ordinary Banks, for +60 total base Production cost.
Weaknesses: slower natural borders before Banking, treasury pressure, no direct Food, Science, Happiness, extra votes, or combat strength. Small/packed maps can leave few legal plots for purchase. The pillage promotion can be strong on mobile units; test cavalry raiding before considering changes. No balance simulation has been performed.
Marathon: percentage modifiers, flat recurring yields and zero movement cost remain identical; normal game-speed scaling applies to building/unit costs and native plot thresholds/prices. No independent speed scaling.

## CP v151 implementation
Identifiers: CIVILIZATION_FINAL_BID, LEADER_OCTAVIA_HAMMER, TRAIT_RESERVE_PRICE, UNIT_REPOSSESSION_CAVALRY, PROMOTION_LIEN_ENFORCEMENT, BUILDING_NATIONAL_AUCTION_HOUSE.
Use Traits, Leader_Traits, Civilization_Leaders, Civilization_UnitClassOverrides (UNITCLASS_KNIGHT), Civilization_BuildingClassOverrides (BUILDINGCLASS_BANK), Unit_FreePromotions, Building_YieldChanges, and native building fields. SQL/XML only, no gameplay Lua, no custom DLL or mandatory Vox Populi, no ModBuddy dependency. Use unique text/art identifiers and normal mod load order after CP; never update the original Knight, Bank or promotion.
Example trait update after inserting unique trait:
```sql
UPDATE Traits
SET PlotBuyCostModifier = -40,
    PlotCultureCostModifier = 25
WHERE Type = 'TRAIT_RESERVE_PRICE';
```
Use schema-aware explicit-column cloning (not INSERT SELECT * with duplicated ID); copy every relevant child table row and change foreign keys. Merge yield deltas into existing unique rows, rather than duplicate conflicting primary keys. Validate column names, promotion source, native modifiers and active replacement stats in the installed CP v151 database (PRAGMA table_info). Public stock Civ V schema documents the trait fields and building plot culture field; exact installed CP v151 behavior is not verified here. If a required field or behavior is absent, report a blocker rather than silently swapping in a different mechanic.
Limitations: no native auction marketplace or competing land bids, no selling national assets. Plot purchase availability, tile price floors, cultural expansion thresholds, promotion validity and rounding are engine controlled. No new save counters or full-map scans; normal mod save compatibility applies, not a promise that installing/removing mid-save is safe.

## Proposed acceptance tests (not executed)
1. Compare identical legal plot purchase quotes for this civ and control: -40 percentage-point native modifier, subject to rounding and other modifiers; another civ unchanged.
2. Compare natural border thresholds: +25 percentage-point native modifier; empire policy costs unaffected.
3. Auction House changes local border cost by -25 points relative to native Bank; test combined trait and building stacking, other cities unaffected.
4. Illegal/out-of-range/enemy plots cannot be bought; culture acquisition is not refunded.
5. Repossession Cavalry inherits mounted penalties, ordinary movement and resource requirements; pillage consumes no movement but grants only native loot and healing; test with zero remaining moves and multiple eligible tiles.
6. Cavalry upgrade retains unique promotion where native rules permit; ordinary Knights and native promotion unchanged.
7. Auction House retains Bank prerequisites, specialist and trade effects; grants +2 Gold/+1 Culture over baseline and costs +10 Production; capture converts/retains buildings according to native rules.
8. Repeat new-game and save/reload tests, including Marathon; inspect database.log, Lua.log and UI quotes; test human-only flags and absence of global edits.

## Lore and art
Colours: Auction Burgundy #682D45, Parchment #E7D5AE, Imperial Gold #C6A15B. Gold-rimmed circular icon: raised auction gavel over a hexagonal lot marker; unit flag: gavel; UU icon: mounted official with repossession ledger; UB icon: grand auction hall. Leader portrait: Octavia with a brass gavel at a crowded auction podium. Dawn of Man: 1024×768 marketplace auctioning a vast map.
City names: Lot Number One, Reserve Not Met, Hammerfall, Fair Market, Parcel Seven, Under Offer, Going Twice, Unsold.
Greeting: "Welcome! Do I hear an opening offer for your embassy?"
War: "Your failure to meet the reserve price has resulted in compulsory repossession."
Trade: "A magnificent luxury resource, barely used. Any advance on thirty Gold?"
Denouncement: "We have reviewed your valuation. It is embarrassing."
Defeat: "The entire Republic is now available as one convenient lot."
