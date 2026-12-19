# Size My Off-Grid Setup: prototype

Files in this folder:
- offgrid-finder.html: a single self-contained page (HTML, CSS and vanilla JavaScript in one file, no CDN or external assets). Open it directly in any browser, online or offline.
- screenshot-desktop.png: Guided Intake view (was the default tab before the Dec 19 update). screenshot-describe.png: Describe Your Load mode. screenshot-custom-inverter.png: an uncataloged inverter (Victron MultiPlus-II). screenshot-mobile.png: older mobile check from the first version.

## How it works
1. The left panel asks 8 intake questions: daily winter kWh (number box plus slider) with days of autonomy, climate zone, inverter brand / model (open-ended text), battery setup, generator backup, budget range, panel type and installation type. You can answer them all on one screen, or tick "Step through one question at a time". Results update on every change. "Reset to sample defaults" returns to 12.5 kWh/day, 3 days, severe cold, blank inverter field (no preference), tier-default batteries, "Need a new off-grid generator" (Generac Guardian 14kW + 2-wire kit), no budget chosen, SolarSpace pallet and IronRidge mount.
2. evaluateSystem(intake, catalog) runs the rules and builds three tiers side by side: Budget, Mid-Range and Premium. The best match gets a highlight. Each tier lists product name, SKU, quantity, unit price, line total, seller, a stock badge, a Buy link, "Prices checked: Dec 19, 2026", and tier-specific flags.
3. Below the tiers: the sizing summary, the inverter idle-draw callout, compatibility notes and warnings. (The collapsible JSON data-layer inspector drawer that used to follow them was removed from the public page on Dec 19, 2026; see below.)

### Default results (sample inputs)
| Tier | Build | Equipment total |
|---|---|---|
| Budget | EG4 12000XP V2 + SOK SK48V100N x8 + Guardian 14kW 7223 + 2-wire kit G0071090 + SolarSpace 580W pallet + IronRidge 36-panel | $26,506.10 |
| Mid-Range | EG4 18kPV-12LV + EG4 WallMount AllWeather 280Ah x3 + Guardian 14kW 7223 + 2-wire kit G0071090 + SolarSpace pallet + IronRidge | $29,701.07 |
| Premium | Sol-Ark 15K-2P-N + Pytes V10 x4 + Guardian 14kW 7223 + 2-wire kit G0071090 + SolarSpace pallet + IronRidge | $31,472.11 |

### Battery sizing: read this
- The page always shows the nominal target from the research formula: daily kWh x days / 0.8. At the defaults that is 46.9 kWh.
- The battery counts use the benchmark rule: units = ceil(daily kWh x days / battery kWh). Only this rule reproduces the saved Dec 19 sample builds (SOK x8, EG4 AllWeather x3, Pytes x4). Sizing strictly to the 46.9 kWh target would give SOK x10 and EG4 AW x4, which comes to about $29,051 and $33,401.
- The benchmark banks are smaller than the 80% target. Each tier flags the shortfall and says how many units full 80% autonomy would take. The idle-draw callout has an optional toggle, "Size batteries to the full 80%-usable target", which switches to the stricter rule.
- The idle-draw toggle adds 2 kWh/day to the sizing load.

### Best-match logic
- Budget range: Under $28k picks Budget, $28k-$31k picks Mid-Range, $31k-$35k and $35k+ pick Premium. The pick is the highest preferred tier that fits. If none fits, the cheapest preferred tier is shown and marked over budget.
- Brand preference: Sol-Ark forces Premium. EG4 limits the choice to Budget or Mid-Range.
- No budget chosen (the default) highlights Mid-Range.

### Other rules
- Battery setup "Tier default" keeps the sample batteries. "Heated outdoor IP65+" puts EG4 AllWeather 280Ah on Budget and Mid-Range and Pytes V10 on Premium. "Heated indoor rack" puts SOK racks on every tier.
- "Unheated indoor": in cold or severe-cold climates the page substitutes heated batteries and warns. In a mild climate it still shows heated batteries, because the catalog has no verified, priced unheated drop-in battery, and it says so.
- Generator: see "Update: generator backup question" below.
- Panels: one pallet. Mounts: the IronRidge 36-panel kit, BrightMount kits at one per 4 panels (9 kits for a 36-panel pallet), or nothing for roof or existing racking.
- Grade A/A+ raw DIY cells are excluded, and the battery question says so.

## JSON data layer
Everything sits in the <script> block.
- CATALOG: an array that follows the catalog schema in ../RECOMMENDATION_SYSTEM.md. Each item has id, cat, brand, model, sku, seller, price, url, affiliate_url, stock, stock_label and checked_at. Batteries also carry kwh, heated, ip_rating, listings and closed_loop.
- DEFAULT_INTAKE / INTAKE_STATE: the intake schema, extended with climate_zone, inverter_query, battery_setup, panel_type, install_type, include_idle_draw and size_to_80pct_target.
- evaluateSystem(intake, catalog) returns { intake, derived, tiers, best_tier, best_reasons, warnings, totals }.
- For testing, the page exposes window.OffGridFinder = { CATALOG, DEFAULT_INTAKE, evaluateSystem, getState, getResult }.

## Swap direct URLs for affiliate links
No affiliate IDs exist yet, so affiliate_url is null on every item and the Buy buttons use url. Once a program approves you, set affiliate_url on that seller's items. The Buy button uses affiliate_url whenever it is set:
    CATALOG.find(p => p.id === "eg4_aw_280").affiliate_url = "https://signaturesolar.com/...?aff=YOUR_ID";
If affiliate links are used, keep rel="noopener noreferrer" and add rel="sponsored" to those anchors.

### Public page: affiliate section removed (Dec 19, 2026)
- The public page no longer renders the "Verified affiliate programs" section (the five program signup cards) or the FTC affiliate disclosure box. They were removed from the HTML, and renderStatic() no longer writes to them.
- The underlying data layer is unchanged and ready for use: the AFFILIATES array (all five programs) is still in the code, every CATALOG item still has affiliate_url, and the Buy link still uses affiliate_url whenever it is set (affiliate_url || url).
- When affiliate links are populated, restore the affiliate disclosure on the public page (FTC rules require disclosing commission links) and, if wanted, the program cards.

### Public page: JSON data-layer inspector removed (Dec 19, 2026)
- The public page no longer displays the "Inspect data layer" developer drawer (the collapsible "Inspect Data Layer (JSON State & Catalog)" viewer with the Copy live state and Copy catalog buttons, the live-state JSON and the CATALOG JSON). Its heading, the <details id="jsonViewer"> block, and the script code that filled it and handled its copy buttons were removed.
- The underlying data and logic remain in the source: the CATALOG array (every item still has affiliate_url), the AFFILIATES array, PRICES_CHECKED and evaluateSystem() are unchanged. The page still exposes window.OffGridFinder (including getResult()) for testing, so the live state can be inspected in the browser's developer console if needed.

## Live catalog refresh / product feed
The page is static on purpose. To refresh prices:
1. Keep the catalog as a separate catalog.json with the same fields. Have the existing price-watch script write price, stock and checked_at into it twice a week.
2. Either paste the refreshed JSON into CATALOG, or serve the page and load it with fetch("catalog.json"). fetch of local files is blocked when the page is opened via file://, so inlining is safer for an offline copy.
3. Shopify stores expose /products/<handle>.json (Off Grid Source, Ben's Deals). Current Connected returned 403. Signature Solar runs on BigCommerce, so read its page meta or JSON-LD instead.
4. After approval, A1 SolarStore offers affiliates a product feed and a custom API, which suits the SolarSpace pallet.
5. Mark any item whose checked_at is more than 7 days old as stale in the UI.

## Extend questions or rules
- Add a question: add an entry to QUESTIONS with a key and options, and add its default to DEFAULT_INTAKE. The renderer builds radio options automatically. Only the load question has a custom layout.
- Change a rule: edit buildTier, chooseBattery or pickBestTier. Add warnings in evaluateSystem.
- Add a product: add a catalog entry with a verified price, stock status, checked_at and URL, then reference its id in the tier maps (TIER_INVERTER, BENCHMARK_BATTERY) or in chooseBattery.

## Verify
    python3 -c "import re;h=open('offgrid-finder.html').read();open('/tmp/f.js','w').write(re.findall(r'<script>(.*?)<\/script>',h,re.S)[0])"
    node --check /tmp/f.js
Then open the file in Chrome and check the console.

## Caveats carried from the research
The 12000XP V2 is on backorder until mid-January 2027. The Generac EcoGen is not recommended (uncertain availability, dealer discontinuation reports). The Pytes V10 usable capacity is inconsistent on its listing. Sol-Ark support for EG4 batteries is a risk. Standard Generac units lose warranty coverage in off-grid prime-power or battery-charging use. Rural cold-climate deliveries involve LTL freight, liftgate requests, residential surcharges and Class 9 UN3480 hazmat. Prices are from Dec 19, 2026 and exclude freight, tax, wire, breakers and labor.

## Update: open-ended inverter input
Question 3 is no longer a fixed brand choice. It is a free-text field (input type="text") with a datalist of suggestions and quick-fill chips: No preference, EG4 12000XP V2, EG4 18kPV, EG4 6000XP, Sol-Ark 15K, Sol-Ark 12K, Victron MultiPlus-II, Outback, SMA, MidNite Rosie, Growatt. Any text is accepted, and blank means no preference. The value is stored as intake.inverter_query. The same field also appears in Describe Your Load mode.

### How evaluateSystem() resolves the named inverter
resolveInverter(query, catalog) returns one of four statuses. It never filters tiers out by brand.
- none: the field is blank. The three benchmark tiers are unchanged: Budget $26,506.10, Mid-Range $29,701.07, Premium $31,472.11 (with the Guardian 14kW generator default). Mid-Range is highlighted when no budget is chosen.
- catalog: the text matches a catalog inverter by model, SKU or alias, ignoring case, spaces and hyphens. Examples: "Sol-Ark 15K", "solark 15k", "EG4 12000XP", "18kPV", "EG4 6000XP".
  - If the matched inverter is one of the three tier inverters, that tier is highlighted and keeps its real SKU, price, seller, stock badge and Buy link. Example: "Sol-Ark 15K" highlights Premium.
  - If it is cataloged but not a tier inverter (EG4 6000XP, $1,499.99, Signature Solar, SKU 1511090), a fourth "Your inverter" card appears. It is built on the otherwise best benchmark tier, with that tier's batteries, generator, panels and mount, and it uses the real catalog price.
- brand_only: the text is only a brand, such as "EG4", "Sol-Ark" or "Victron". A "Your inverter" card shows the typed text as an unpriced custom item. If the catalog has models of that brand, the card says so and asks for the model.
- uncataloged: any other brand, model or custom text, such as "Sol-Ark 12K", "Victron MultiPlus-II" or "MidNite Rosie". A "Your inverter" card shows the typed name as a custom line with the price "Not in catalog — verify quote". It adds the Verify compatibility caveat: confirm 48 V battery closed-loop BMS communications, kW and surge capacity, and 2-wire generator auto-start / dry contact. No price is invented. The card's total excludes the inverter and is labeled "Excludes the custom inverter" and "+ inverter quote".

The three benchmark tiers always stay visible with their catalog prices.

### Capability matching
Inverters are judged on capability, not brand:
- kw: continuous rating. Units under 8 kW get a flag to check surge and continuous capacity or plan to parallel.
- battery_voltage: must be 48 V for these battery banks.
- gen_autostart: the 2-wire or dry-contact generator start method. null means it was not verified in the research, and a flag asks the user to confirm it.

The "Your inverter" card is built on the otherwise best benchmark tier, so its batteries follow that tier and the battery-setup answer.

### Add a new inverter to CATALOG
Add an object like this, using only verified prices, stock and URLs:
    { id:"victron_mp2_48_5000", cat:"inverter", brand:"Victron", model:"Victron MultiPlus-II 48/5000", sku:"...",
      kw:4, battery_voltage:48, gen_autostart:null,
      seller:"...", price:0.00, url:"https://...", affiliate_url:null,
      stock:"in_stock", stock_label:"In stock", checked_at:"YYYY-MM-DD",
      aliases:["victron multiplus-ii", "multiplus"] }
aliases drives the text matching. Also add the name to INVERTER_SUGGESTIONS if you want it in the datalist and chips. To make it a tier default, change TIER_INVERTER.

## Update: "Describe Your Load" mode
Tabs at the top of the left panel switch between Guided Intake (the 8 questions) and Describe Your Load.

**Default tab:** Describe Your Load is the landing tab that opens on page load. Guided Intake (the 8 questions) is still available by clicking its tab.
- The user types a plain-English description, or clicks Example 1 or Example 2, then clicks "Parse loads".
- parseLoadDescription(text) matches the text against APPLIANCE_LIBRARY. It checks longer phrases first, so "water heater" does not become "space heater" and "chest freezer" is not double counted. It handles plurals ("two freezers", quantity 2) and reads an explicit wattage in the same clause, such as "1500W" or "1.5 kW". "Occasional" halves the default hours.
- It also detects:
  - Climate clues: sub-zero, below zero, extreme cold, severe cold, or a negative °F temperature sets severe cold; winter, freezing, cold or snow sets cold; mild sets mild. The detected zone is applied to intake.climate_zone.
  - An inverter brand or model, which is copied into inverter_query.
  - A generator mention: "no generator" sets none, an existing or owned generator sets other_existing, a Generac mention together with "two-wire" sets existing_generac_2wire, and any other mention sets new_generator. Generator mentions never map to the EcoGen.
- The breakdown table lists Appliance, Watts, Hours/day, Qty and kWh/day, with a Remove button on each row and a "+ Add load" button. Editing watts, hours or quantity updates the row, the total and the three tiers live. kWh/day = watts × hours/day × qty ÷ 1000.
- The total feeds intake.winter_kwh_per_day in the same evaluateSystem(intake, catalog). The 80%-usable toggle, the +2 kWh/day idle-draw toggle, budget, autonomy and all warnings still apply. Days of autonomy can be changed in this mode too.
- Surge and 240 V loads found in the description (for example the well pump) add warnings.
- Switching back to Guided Intake restores the guided kWh value. Reset returns to Guided Intake with the sample defaults.
- The result object (available to testing via window.OffGridFinder.getResult()) includes mode and describe_your_load (text, rows, total kWh/day and detected hints).

Example 1, "well pump, fridge, LED lights, a 1500W space heater, occasional power tools, in sub-zero winters", parses to 10.07 kWh/day: well pump 2.00, fridge 1.20, LED lights 0.50, space heater 6.00 (1500 W taken from the text), power tools 0.375. Climate is set to severe cold.

### Appliance library defaults (typical values, editable by the user)
| Appliance | Watts | Hours/day | Flags |
|---|---|---|---|
| Well pump | 1000 | 2 | 240 V, startup surge |
| Refrigerator | 150 | 8 | |
| Chest / upright freezer | 120 | 8 | |
| Space heater | 1500 | 4 | typed wattage used when given |
| Electric water heater | 4500 | 1 | 240 V |
| EV charger | 7200 | 2 | 240 V |
| Power tools / shop tools | 1500 | 0.5 | |
| LED lights | 100 | 5 | |
| TV / entertainment | 120 | 4 | |
| Starlink / satellite internet | 60 | 24 | |
| Furnace blower | 500 | 8 | |
| Microwave | 1200 | 0.25 | |
| Induction / electric range | 2000 | 1 | 240 V |
| Washer | 500 | 1 | |
| Electric dryer | 3000 | 0.75 | 240 V |

These are typical assumptions for estimating, not measured values.

### Extend the appliance library
Add an entry to APPLIANCE_LIBRARY:
    { id:"hot_tub", name:"Hot tub", words:["hot tub","spa"], watts:3000, hours:2, v240:true }
words are the phrases to match, longest phrases win, and plurals are matched automatically. Optional fields: v240, surge, note.

## Update: generator backup question
### EcoGen removed
The Generac EcoGen (7163) is no longer recommended anywhere. It was removed from the catalog, the default intake, the generator options and all tiers, because its availability is uncertain and one dealer reports it discontinued. A visible notice sits at the top of the generator section in both Guided Intake and Describe Your Load: "Note: the Generac EcoGen is not recommended because of uncertain availability and dealer discontinuation reports. It is not offered here." The results warnings repeat it.

### New default generator: Generac Guardian 14kW (7223)
Checked live on Dec 19, 2026:
| Item | SKU / model | Seller | Price | Stock | Link |
|---|---|---|---|---|---|
| Generac Guardian 14kW standby generator, WiFi, LP/NG, air-cooled | 7223 / G0072230 | Service Electric Supply | $4,807.73 | "Status: In Stock" on the page | https://www.servelectric.com/buy/product/GENERAC-7223/3352697 (HTTP 200) |
| Generac 2-Wire Start Kit | G0071090 / 7109 | GenSys Parts | $25.99 | InStock in structured data | https://www.gensysparts.com/generac-2-wire-start-kit-7109/ (HTTP 200) |
| Optional alternative: Generac 14kW cellular standby | 7258 / G0072580 | Abt | $4,799.00 | InStock in structured data | https://www.abt.com/Generac-14kW-Cellular-Air-Cooled-Standby-Generator-in-Gray-7258/p/235313.html (HTTP 200) |

- Generac's own page lists the 7223 at "MSRP Starting At: $4,569.00". Crescent Electric listed it at $4,618.90 but OutOfStock.
- Cold-weather kit note: G0071010 battery pad heater, G0071020 oil heater, G0071032 breather heater. Fit is listed for units built 2008-2025, so confirm fit for newer builds. Kit prices are not included.
- Warranty trade-off: Generac says prime-power use where no utility is present, and charging backup batteries for alternative energy, compromises the warranty of standard units such as the Guardian. Guardians are still widely used in rural cold-climate off-grid builds with cold-weather kits and 2-wire start, but buyers should understand this trade-off and ask a Generac dealer about coverage or dealer-confirmed alternatives.

### The 4 generator options (same in both modes)
intake.generator now uses new_generator (default), existing_generac_2wire, other_existing or none.
1. "Need a new off-grid generator": adds the Guardian 14kW 7223 ($4,807.73) and the G0071090 2-wire start kit ($25.99), and shows the cold-weather kit note and the Guardian warranty trade-off.
2. "Have an existing Generac that needs two-wire start": adds only the G0071090 kit ($25.99). It shows integration guidance: Sol-Ark 12K and Sol-Ark 15K have a built-in two-wire dry-contact GEN start; the EG4 18kPV uses the COM board GEN dry contacts; the EG4 12000XP starts and stops by dry contact based on voltage or SOC. It also asks the user to confirm their model supports the kit.
3. "Have another generator": shows a free-text brand/model field (intake.generator_other_text). The results give generic integration guidance: check 2-wire start, THD and charge current. No generator purchase is added.
4. "No generator": no generator is in the bill of materials. The results note that winter autonomy then depends on battery capacity and solar production.

The generator section, with the same 4 options, the EcoGen notice and the disclaimer, is rendered by generatorSectionHtml() and appears in both Guided Intake and Describe Your Load. In Describe Your Load, parsed generator mentions select one of these 4 options and never the EcoGen.

### Two-wire start warranty disclaimer (amber)
An amber warning box sits directly under the "Have an existing Generac that needs two-wire start" option in both modes. It reads: "Warranty disclaimer: modifying a Generac generator for two-wire start integration may void the manufacturer's warranty, and users should check with Generac or an authorized dealer before proceeding." When that option is selected, the same disclaimer also appears, highlighted amber, in the results "Compatibility notes and warnings" list (warning code TWO_WIRE_WARRANTY_DISCLAIMER).

### Default totals after this change (12.5 kWh/day, 3 days, new generator)
Budget $26,506.10, Mid-Range $29,701.07, Premium $31,472.11. The earlier EcoGen-based defaults were $27,081.38, $30,276.35 and $32,047.39.

### Staging
The updated files are copied to /workspace/offgrid-power-research/deploy/index.html and deploy/README.md.

## Update: Dec 19, 2026 generator scaling, de-localized copy, rename, worked example

- Site name: renamed to "Size My Off-Grid Setup" in the title, header, disclaimer, Terms of Use and this README. The domain offgridestimate.com is unchanged.
- Location-specific copy was replaced with neutral cold-climate / rural wording (climate option "Severe cold / sub-zero winters", freight note, generator and snow notes, example text, parser climate clue, Terms governing-law clause).
- New generator selection now scales with the load when "Include a new backup generator" is chosen:
  - Load band: in Describe Your Load with appliance rows, the summed running watts of the listed loads sets the band (light up to 2,000 W, moderate up to 7,000 W, heavy above 7,000 W), raised to at least the daily-kWh band. In Guided Intake, or for a typed daily kWh total, the band uses daily kWh (light up to 8 kWh/day, moderate up to 30 kWh/day, heavy above 30 kWh/day).
  - Light: Budget gets the Predator 2500W Super Quiet inverter generator, item 72010, $599.99, Harbor Freight, in-store only (the Predator 2000, items 71343 / 59135, is no longer listed by Harbor Freight). Mid-Range and Premium get the Honda EU2200i (EU2200iTAN4), $1,199.00, Martin's Outdoor, in stock. Both add the EG4 Chargeverter-GC (EG4CV48V100AV3), $1,088.98, Current Connected, limited stock, because these generators are 120V-only and the tier inverters' generator inputs are 120/240V split-phase.
  - Moderate: Champion 8.5kW home standby 100199, $2,469.00, NoOutage.com (seller price updated Dec 4, 2026), 120/240V, LP/NG, starting rated to -22°F.
  - Heavy: Generac Guardian 14kW 7223, $4,807.73, plus 2-Wire Start Kit G0071090, $25.99 (unchanged).
  - The other generator options (existing Generac two-wire, another generator, no generator) and the amber two-wire warranty disclaimer are unchanged.
- Worked example card near the top: "cabin: fridge, chest freezer, LED lights, Starlink" = 4.10 kWh/day, light band; Budget $18,436.35, Mid-Range $20,905.35, Premium $23,928.37. A "Try this example" button loads it.
- Default 12.5 kWh/day sample (3,430 W listed running load) is now a moderate load, so its totals are Budget $24,141.38, Mid-Range $27,336.35, Premium $29,107.39 with the Champion 8.5kW.
