# Build a Bakery Recipe Profit Ranker

Static page. Shows all 70 recipes in the Roblox game Build a Bakery &mdash; ribbon, dough/batter base, pan, batch size, bake time, price, and derived revenue per bake and per minute at base oven timers. Filter by ribbon, pan or base, search by name, or sort by any column. Defaults to sorting by revenue per minute, descending.

## Data

Parsed from `../source.txt` (text dump of `../source.html`) &mdash; bloxodes.com/wiki/build-a-bakery/recipes, page "Updated December 2, 2026", fetched 2026-12-08 &mdash; via `../parse.py` into `../parsed.json`, then converted into `data.js` by `../build_data.py`.

All 70 rows parsed; ribbon counts Easy 6, Advanced 12, Hard 21, Very Hard 23, Masterpiece 8, matching the page's own section headings. Revenue per bake is price &times; batch size when the price is listed "each"; when the price has no "each" (including prices marked "total" for a multi-slice dessert like an 8-slice cake), the listed number is already the whole bake's revenue, per the source's own pricing convention. Revenue per minute divides that by the ribbon's base bake time &mdash; Easy 6s, Advanced 30s, Hard 1m45s, Very Hard 6m45s, Masterpiece 15m. Oven upgrades, Helpers and machine levels speed up real bakes, so this is a floor, not a ceiling, and is labeled "derived" in the table. The one-time first-bake claim reward is a separate mechanic and is not part of this ranking.

11 recipes are built at the Assembly Bench from other finished bakes rather than baked in a pan (Éclair, Cream Puff, Jasmine Matcha Egg Tart, Mille-Feuille, Orange Cream Bars, Wedding Cake, Napoleon Cake, Pear Charlotte, Matcha Tiramisu, Strawberry Matcha Cake, Tiramisu). Their Pan column is blank (null), not guessed. **Anomaly disclosed:** the CHARTER briefing for this build said 10 recipes have no Pan; the source text itself lists 11 recipes whose base is "Assembly Bench" and that have no real Pan value (3 in the Masterpiece ribbon, not 2). This was verified against the literal source text, not assumed from the brief; see `../DONE_REPORT.md`.

## Files

- `index.html` &mdash; the page
- `data.js` &mdash; the 70 recipes, also usable from Node via `module.exports`
- `test.js` &mdash; known-answer tests, run with `node test.js`

## Caveat

Single source, game version unstated. Prices, bake times and pans may change with game updates. Verify in game before committing real playtime.
