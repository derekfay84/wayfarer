# Wayfarer's Fortune

A trading and adventure game that runs in the browser. Buy low and sell high across a frontier of five regions and twenty-five towns. Travel the roads on foot or by wagon, deal with whoever you meet, hire sellswords, join a guild, and build a fortune or an empire.

It's a single HTML file with no dependencies and no build step. It's inspired by the merchant RPGs of the Flash era, with its own world, characters and rules.

## Playing

Open `index.html` in any modern browser. The game saves itself in the browser's local storage as you play, so you can close the tab and pick up later. To start over, use **New game** at the bottom of the **Hero** tab.

To host it, serve the file from any static host, such as GitHub Pages.

## How it works

### The map
- **Click a town** to compare its prices with yours, see its statistics, and choose a route.
- **Double-click a town**, or press **Travel**, to set out by the main road.
- The dotted circle shows how far your vessel can go in one trip.
- ▲ and ▼ next to a town mean news has pushed a price up or down there.
- A gold square marks the destination of a contract you've taken.

### Trading
Each region produces some goods cheaply and pays well for others. Every unit you buy pushes the local price up, and every unit you sell pushes it down. Prices drift back over the following days. Villages react most to each trade and cities least. Expensive goods (Silver, Gems, Blackleaf) move the price more per unit than cheap ones.

- **The comparison table** shows the price per unit in both towns. **Best load** shows the most profitable amount to buy here and sell there, after allowing for prices shifting as you trade and goods spoiling on the way. Its **Buy** button buys exactly that amount.
- **Best cargo** appears above the table when you click a town in range. It is the most profitable mix of goods for that town, given your space and gold, with enough kept back for the trip's wages. **Buy all** buys the whole mix.
- **Price knowledge.** You see live prices only where you stand. Towns you've visited show the prices from your last visit, and how many days ago that was. Towns you've never had word from show a rough range. Merchants, travelers you've helped, and rival traders can tell you prices elsewhere.
- **Market news.** Shortages and gluts raise or lower a good's price in one town or a whole region for one to two weeks.
- **Spoilage and breakage.** Grain and wine lose a little each day on the road, and glass breaks in fights.
- **Blackleaf** is contraband. It sells only in lawless towns (crime 55 or more) and in towns you rule, and Lantern patrols confiscate it.

The market panel shows what selling all of a good would bring. Its **Sell** button sells everything that turns a profit. **Fill** buys as much as you have room and gold for.

### On the road
Every trip plays out as a scrolling scene. You can speed it up to 2× or 4×. There are three routes to choose from:

| Route | Time | Risk |
|---|---|---|
| Safe road | A day longer | Far fewer raiders |
| Main road | Normal | Normal |
| Shortcut | Faster | More dangerous, but no toll bridges |

Roads near high-crime towns are more dangerous. Along the way you may meet:

- **Travelers:** merchants, pilgrims, hunters, sellswords and Lantern patrols. You can greet them, avoid them, or attack them.
- **Someone fallen in the road**, whom you can help or rob. Some of them are bait for an ambush.
- **Abandoned cargo**, to search or leave alone.
- **Storms** that change with the region. Push through and risk losses, or camp and lose a day.
- **Toll bridges.** Pay, haggle, ford the river, or force your way across.
- **Smugglers.** Buy or sell Blackleaf, report them to the Lanterns, or attack them.
- **Rival traders** heading to your destination. If they arrive first, the good they carry sells cheap there.
- **Raiders and beasts.** These always attack. Fight, try to escape, pay the raiders off, or throw grain to the beasts.
- **People from your past.** Those you helped come back with gifts, warnings, or an offer to join you. Those you robbed come back for revenge, and raiders you paid off come back for more.

At each town's gates you can **enter peacefully** or **attack** to take the town for yourself.

### Combat
Fights are turn-based. Each round you can:

- **Attack.** Everyone strikes.
- **Focus** everyone on the strongest enemy.
- **Defend the wagon.** Deal and take half damage, and protect your glass.
- **Fight it out** automatically.
- **Flee**, or against raiders, **surrender**.

Companions have roles:

| Role | Passive | Skill (once per fight) |
|---|---|---|
| Guard | Draws enemy attacks | Shield Wall: half damage for 2 rounds |
| Archer | Hits 20% harder | Volley: strikes every enemy |
| Medic | Patches up badly hurt allies | Field Dressing: heals the party 30% |

If you lose a fight, you lose gold and half your cargo. Companions who fall in a lost fight may die.

### In town
| Tab | What it's for |
|---|---|
| Market | Buy and sell; deliver contracts |
| Board | Delivery contracts: bring a set amount of a good to a named town by a deadline for a fixed payment. They require a deposit, which you lose if you're late. Up to three at once. |
| Warehouse | Store goods safely between trips. Hire a stall keeper to sell stored stock a few units a day, only above what you paid. |
| Outfitter | Weapons and armor. Wealthier towns stock better gear. |
| Tavern | Rest, and hire or dismiss sellswords |
| Wright | Vessels, paid for in goods as well as gold. Bigger vessels carry more cargo and more companions and travel farther. |
| Guild | Join the Lanterns (◆) or the Red Gulls (▲) for a five-part questline. At the other side's hall you can pay to defect; it costs 500g plus 20g for each point of standing below 0 with them, and restarts your questline. If your standing is too low to join for free, you can pay the same price to get in. |
| Rule | Only in towns you own. Station a garrison, hold a feast, or answer the town's petitions to keep unrest down. |
| Hero | Spend stat points, change your look, and see your record, your towns, the people you've crossed, and your endings |

### Owning towns
Towns you take pay tribute every day. Unrest rises with crime and over time, and it cuts into tribute. At 100 the town rebels and you lose it. Garrisons calm a town but cost gold every day.

### Stats
- **Attack:** damage with any weapon.
- **Defense:** health and armor.
- **Travel:** faster trips, fewer ambushes, better escapes, and safer storm crossings.
- **Trade:** better prices (up to 6 points) and sharper price estimates.

You earn two stat points each level. Experience comes from fights, deeds and profitable trades.

## Endings
There are four endings. After reaching one you can keep playing.

- **The Gilded Road:** amass 100,000 gold.
- **Lamp in the Dark:** finish the Lantern questline.
- **The Spire Falls:** finish the Red Gull questline.
- **Crown of the Frontier:** rule every town at once.

## Tips
- Early on, run cheap goods between neighboring regions, and take Board contracts you can actually carry.
- Watch the news. A shortage ▲ in a town you can reach is the best sale you'll get.
- Don't fill your wagon just because you can. Check **Best load**.
- Keep a medic in the party, and choose **Defend the wagon** when you're carrying glass.
- Station watchmen in towns you take before unrest gets away from you.

## For developers
Everything is in `index.html`: the markup, the styles, and one script. The script is organized into commented sections (DATA, STATE, MARKET, NEWS, CONTRACTS, HOLDINGS, WAREHOUSES, TRAVEL, ROAD EVENTS, SCENE, COMBAT, QUESTS, and so on).

- **Rendering:** the map and the road scenes are drawn on `<canvas>`. The panels are plain HTML.
- **Buttons:** they carry `data-act`, `data-a` and `data-b` attributes, and a single click handler routes them through the `ACT` table.
- **State:** game state lives in the global `S` and is saved to `localStorage` under the key `wayfarer-save`. `migrate()` adds missing fields when an older save loads.
- **Prices:** each town has a market pressure value for each good, `S.mk[town][good]`. Trading moves it, and it drifts back toward zero each day. `simBuy`, `simSell` and `bestLoad` estimate a trade without touching the market.
- **Time:** days pass only while traveling, through `advanceDay()`. That function also runs news, contracts, holdings, stalls and spoilage.
