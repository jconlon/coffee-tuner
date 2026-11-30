# Bean storage: freezing single doses

Set up 2026-11-30. Beans are frozen one dose per tube and ground straight from the freezer.

## What I use
**25 × 50 mL polypropylene conical centrifuge tubes in a rack**, bought from [Walmart](https://www.walmart.com/ip/50ml-Polypropylene-Centrifuge-Tubes-Racked-Package-Test-Tubes-Flat-Seal-Conical-Tubes-Sterilisation-RNase-DNase-Free-25-Tubes-Rack/19662863488).
- **Caps:** flat-seal screw caps, going by the listing title. Screw them down fully every time.
- **Sterile and RNase/DNase free.** Coffee doesn't need this, but it does no harm.
- **The rack** keeps the tubes upright in the freezer, so it's easy to see what's left.
- **Capacity:** 50 mL holds about 18–22 g of whole beans, depending on roast and bean size. **Check with the first bag** that a full dose (18.5–19 g) fits with the cap closed.
- **Freezer rating:** lab PP tubes are usually rated to about −80 °C. This hasn't been checked on the listing.
- **Count:** 25 tubes hold about two 240 g bags.

## Fridge: don't
It's humid and full of odours, and every time you take the beans out, water condenses on them. Beans keep better at room temperature than in the fridge.

## Bags: 240 g → 12 doses
| Dose | Full doses | Left over |
|---|---|---|
| 18.5 g | 12 (222 g) | 18 g, almost a 13th dose |
| 19 g | 12 (228 g) | 12 g |

Weigh the whole bag first, because bags are rarely exactly 240 g. If it comes to about 241 g or more, you can get 13 doses at 18.5 g. Otherwise, use the leftover as an extra dial-in shot or for a filter brew.

**12–13 tubes per bag.** The 25-pack holds about two bags: one in the freezer while the next rests, or two coffees going at once. Empty tubes are reused.

## When to freeze
**Default: freeze the whole bag at about 7–10 days off roast, and dial in using the frozen doses.**
- **All 12 shots are then in the same state.** The grind and recipe you settle on hold for the rest of the bag. A dial-in can easily use 4–6 of a bag's 12 shots. Dialing in fresh and then moving to frozen doses can mean partly starting over.
- **The bag stops ageing.** The last shot tastes like the first, rather than drifting finer and flatter over 2–3 weeks.

**Alternative:** if a bag will be finished within about 10 days, keep 3–4 doses out to dial in fresh and freeze about 8. Expect a small grind change when you move to the frozen doses.

Freeze only once, and freeze early. Freezing keeps beans in the state they're in; it doesn't bring stale beans back.

## Filling (when the bag is rested)
1. Weigh the whole bag.
2. Weigh one dose (18.5 or 19 g) and pour it into a tube.
3. Screw the cap down fully.
4. Label the tube with the bean and roast date, e.g. `TM 11-09`.
5. Repeat for every dose. Stand the tubes in the rack, and put the rack deep in the freezer, away from the door.

## Pulling a shot
1. Take one tube out of the freezer.
2. Open it and **pour it straight into the DF64 right away**, then grind. Don't leave the beans out open, because water starts condensing on cold beans within a minute or two.
3. You don't need to weigh again, since the dose was weighed before freezing. A quick check on the scale is fine.
4. If grounds cling from static, add a drop of water to the beans (RDT) once they're out of the tube.
5. Rinse and dry the tube, then put it back in the rack.

## Rules
- **Never refreeze** beans that have been thawed.
- **Treat the first frozen shot of each bean as a new starting point.** Frozen beans may need a slightly different grind. Log it in Beanconqueror and note "frozen" in the shot note.
- **Don't mix frozen and room-temperature doses of the same bag** in one dial-in. The grind setting won't carry over between them.
- **Shelf life:** sources give about 3–12 months in a home freezer (around −20 °C). Some report longer, with the brightest notes fading after about a year.

## Tracking frozen beans in Beanconqueror
The export has `frozenDate`, `unfrozenDate` and `frozenStorageType` fields for each bean. Freezing part of a bag in the app probably creates separate bean entries, but this hasn't been confirmed, and `scripts/parse.nu` doesn't read these fields yet. After the first export that includes frozen beans, update the parser so frozen portions stay linked to their original bag, and so time in the freezer isn't counted in days off roast.

## Other options (researched 2026-11-30, not bought)
Prices come from search-result listings and may be out of date.

- **Plug-seal caps:** a screw cap with an extra plug that pushes into the tube mouth, so it seals in two places. It's a small improvement in airtightness. Consider it if the tubes are ever replaced.
- **Cheaper 50 mL PP tubes, sold loose:** [Sponix via Walmart](https://www.walmart.com/ip/Centrifuge-Tubes-Conical-Bottom-Flat-PP-50-mL-Non-Sterile-Cap-Color-Red-Qty-50-by-Sponix-BioRx/852341302) (non-sterile, red caps) · [eBay 50-pack, about $25](https://www.ebay.com/itm/256458708339) · [EMS Diasum 500-pack, about $0.37 a tube](https://www.emsdiasum.com/centrifuge-tubes) · [Zoro 100-pack](https://www.zoro.com/jorgensen-laboratories-conical-centrifuge-tubes-wscrew-cap-50ml-100pk-j0546d/i/G822901391). Any standard 50 mL tube fits the rack.
- **Weber Workshops Bean Cellar:** polypropylene with a gasket and a one-way CO₂ valve, about £2.70–4 a tube in the UK. Glass versions with a caddy cost $175–260 or more. The valve adds little for beans 2–3 weeks off roast. Listings: [Clive Coffee](https://clivecoffee.com/products/weber-bean-cellar-polymer) · [Sigma Coffee](https://sigmacoffee.co.uk/products/weber-workshops-bean-cellar%c2%ae-tubes) · [Eight Ounce Coffee](https://eightouncecoffee.ca/products/weber-workshops-resin-bean-cellar-bulk) · [Coffee Parts](https://coffeeparts.com.au/weber-workshops-bean-cellar-10-pack) · [Weber Workshops](https://weberworkshops.com/products/bean-cellar-glass-renewed)
- **Small freezer zip bags** (inside one larger freezer bag) are the cheapest option but the least airtight. **Vacuum-sealed pouches** protect best but can't be resealed.
- **Avoid polystyrene (PS, code 6) tubes**, which get brittle and crack when frozen.

## Sources
- [Clive Coffee: How to store coffee beans for espresso](https://clivecoffee.com/blogs/faqs/how-to-store-coffee-beans-for-fresh-espresso-at-home-clive-coffee)
- [Recipe Series: How to store coffee beans (freeze single doses)](https://recipeseries.coffee/how-to-store-coffee-beans/)
- [The Basic Barista: Single dose coffee](https://thebasicbarista.com/en-us/pages/single-dose-coffee)
- [The Basic Barista: Freezing coffee beans](https://thebasicbarista.com/en-us/blogs/article/freezing-coffee-beans-barista-basics)
- [The Home Barista's Quill: Freeze coffee beans the right way](https://www.thehomebaristasquill.com/p/freeze-coffee-beans-the-right-way)

Vendor pages (Clive Coffee, The Basic Barista) promote their own products, so weigh their advice accordingly.
