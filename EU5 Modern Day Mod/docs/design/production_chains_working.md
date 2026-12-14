# Production Chains — Working Decisions

**Drive synchronization status (23.10.2026):** The owner-approved 77/42/119 catalogue and merged recipes are authoritative design decisions. This working file and the handover were saved in Drive. Five other originals, including Goods and Ressources.md and both Design Bible copies, cannot yet be overwritten because Google returns appNotAuthorizedToFile. Their corrected contents are prepared locally; do not restore the two retired categories from those temporarily stale originals. The merge is not fully synchronized across Drive until their file-specific write access is granted.

**Project:** EU5 Modern World Mod  
**Campaign start:** 1 January 1993  
**Created:** 22 October 2026  
**Status:** Working document. New proposals must be explicitly approved before being incorporated into the authoritative design documentation.

## Current approved resource merge — 23 October 2026

**APPROVED 2026-10-23 — Specialty Minerals / Spezialminerale:** The former Rare Earth Elements and Specialty Ores categories are merged into one interchangeable raw good. Current catalogue: **77 raw goods + 42 produced goods = 119 goods**. No separate neodymium, rare-earth, refined-specialty-metal or additional processing good is introduced. Titanium Minerals remains separate. Historical names survive only in migration notes/history, not as active recipe inputs.

**Current recipe migration:** Replace both old raw names with `Specialty Minerals`. The three Electronic Components routes `electronic_components_specialty`, `electronic_components_rare_earth` and `electronic_components_high_end` consolidate into **`electronic_components_specialty_minerals`**. These old IDs are migration aliases only, not three active methods. Retain their material uses within the combined good; no artificial output bonus from counting the former categories twice. Batteries (`batteries_nimh`) and optional advanced Rubber use Specialty Minerals. Round approval counts below describe the historical review rounds, not the revised active method count.

**Research note:** [ARLANXEO butadiene-rubber overview](https://www.arlanxeo.com/en/families/br) documents neodymium-catalysed rubber; this supports the catalogue category, not a numeric throughput coefficient or universal 1993 availability.

## Purpose and source of authority

This working document records discussions on individual production chains for the 42 produced, intermediate, and final goods catalogued in [Goods and Ressources](<Goods and Ressources.md>). The authoritative catalogue, goods definitions, and previously approved design principles remain in that file. General economic flows are governed by [EU5 Modern World Mod – Economic System Foundations](<EU5 Modern World Mod – Economic System Foundations.md>).

**Workflow:** Discuss at most five goods per review round. For every good, **always show the existing Base-EU5/Vanilla production chain first** (existing good, inputs, alternative production methods, relevant production buildings), followed by the separate Modern-Mod proposal. Clearly distinguish verified Vanilla facts from proposals. If the exact Vanilla recipe is not verified, mark it unverified instead of inventing it. Record proposed chains as `PROPOSED` until the project owner approves or amends them; then change to `APPROVED`. Once a round is agreed, transfer the finalized decisions into the appropriate design documentation using Codex/VS Code. Do not silently elevate suggestions into locked rules.

**Already established:** Use only catalogue goods as market-traded production inputs/outputs unless a new good is explicitly approved. Different materials, recipes, qualities, energy requirements, efficiencies, and technologies should wherever practical be represented by production methods, not new goods. Additional processing stages are created only when they have independent economic or strategic importance. Labour, water, logistics, land, production equipment capacity, and non-catalogue auxiliary inputs need not automatically become traded goods. Production input quantities, output amounts and per-building numeric coefficients have not yet been approved. Energy inputs follow the current RGO exemption and justified non-RGO Electricity scope below; the former universal Electricity requirement has been superseded.

## Gesamtaudit — owner decisions on electricity supply and kiln technology [APPROVED 2026-10-22]

**Authority:** Subsequent owner decisions during the overall audit. This section takes precedence over conflicting earlier assumptions about supply scope, starting electricity provision and kiln process heat. Existing chain approvals remain; exact quantities, technology IDs and engine implementation remain pending.

### Electricity supply by trade zone / market
- Electricity remains a traded good. Supply, demand and shortage accounting operate **per trade zone / market**, rather than through a separately invented electricity-grid geography.
- **Every country must have power plants at campaign start (1 January 1993).** Domestic plants are required even if several countries share a market. Plant type, capacity and placement must be assigned during start-data preparation; no country-by-country audit or implementation has yet been completed.
- **Every market starts with 90 days of the relevant materials for electricity generation.** Calculate each required fuel reserve from the corresponding starting power-plant mix and its planned daily input consumption: starting reserve for a fuel = 90 × planned daily consumption of that fuel by the market's starting generators. This is a stock-coverage rule, not an approved numerical per-method coefficient.
- Applicable inputs are those actually bought by active generator methods: Coal, Natural Gas, Fuel, Nuclear Fuel, Hydrogen and/or Lumber as appropriate. A fuel not used by that market's starting generation does not automatically require a reserve. Hydro, wind, solar and geothermal do not consume an invented tradable operating fuel.
- These reserves concern purchased generator inputs. A Nuclear Fuel reserve is not automatically a second 90-day Uranium reserve, nor is refined Fuel automatically counted again as Crude Oil. Upstream supply and replenishment must still work.
- Existing generator exception remains: generation must start without unavailable purchased grid Electricity; station auxiliaries can reduce net output. Combined with usable starting fuel stocks, this breaks the initial fuel-extraction/electricity dependency.
- Remaining implementation questions: market stockpile support or a faithful scripted representation, usable access to the reserves, demand competition from non-power users, country/market mapping, adequate generating capacity, and the ability to replenish supplies. A permanent automatically replenished 90-day minimum, its financing, and a guaranteed restart after complete exhaustion have **not** been separately agreed. No free replenishment is authorized by the starting-stock decision.

### Kiln progression: coal firing, then researched electric firing
- Owner-approved progression for the kiln processes under discussion: **initial coal-fired kiln**, then upgrade to **electric process heat after researching the relevant technology**. The electric variant replaces Coal as the kiln's heat input with Electricity; it does not continue consuming Coal for that same heating function.
- Process heat and auxiliary electricity are distinct. The previous general industrial Electricity rule still applies to drives, controls and other auxiliaries of a coal-fired plant unless subsequently revised. Thus a coal-fired recipe may use Coal + Electricity, while its upgraded electric counterpart has no Coal-for-heat input and a different Electricity demand.
- For Cement, the existing `cement_coal_kiln` is the initial reference and `cement_electric` requires the researched electric-kiln progression. The current wholly electric integrated concrete routes (`cement_electric` and `cement_electric_chemicals`, following the approved 2026-10-23 consolidation) must not bypass that kiln-heat research requirement.
- Apply the same owner-selected coal-to-electric progression when mapping other affected firing methods (e.g. fired Clay Masonry, Ceramics and Porcelain). Exact coal-fired counterparts, technology scope, and treatment of already-approved gas/liquid-fuel alternatives still require explicit method mapping; no alternative is silently deleted here.
- The material-substitution rule takes precedence over merely counting input names: Coal replaced by electric process heat is an energy-route change. It does not force the coal-fired method to outperform the electric one merely because Coal is an additional named input.
- Historical distinction: electric ceramic kilns existed before 1993; the selected progression is an owner design decision, not a claim that every kind of electric kiln was invented after 1993. Industrial cement electrification must be assessed separately.

### Clarified furnace scope — Steel explicitly included [APPROVED 2026-10-22]
- The owner clarified that the coal-fired furnace → researched electric-furnace progression is **not limited to Cement or Ceramics: it explicitly includes Steel furnaces**. Apply the general furnace-energy rule across the affected industries; the earlier kiln-only wording was too narrow.
- For Steel, `steel_coal` is the existing coal-based reference and `steel_electric_basic` is subject to the owner-selected electric-furnace technology progression. Alloy variants must respect the selected furnace route; their alloy inputs are not silently removed. Detailed counterpart recipes and numerical coefficients remain pending.
- Electric furnace heating replaces Coal used for that heating function. **Iron-ore reduction and furnace heat are different process requirements.** Whether the existing Iron input abstracts reduced metallic feedstock, or an integrated steel method needs an explicit reductant, remains the open A03 audit question. This clarification does not silently approve ore-to-steel from electricity alone, new Scrap/DRI goods, or a mandatory Coal input in every electric route.
- This is a selected gameplay progression, not a historical claim that electric steel furnaces did not exist before 1993. Exact technology availability and treatment of the already-approved gas-reduction route require later mapping.
- Technical reference: [worldsteel — raw materials](https://worldsteel.org/steel-topics/raw-materials/) distinguishes ore-based ironmaking from electric steelmaking using recycled steel, DRI and/or hot metal.

### Iron RGO → Steel building — owner clarification [CONFIRMED 2026-10-22]
- Iron is produced by its RGO under the personnel-only/no-goods-input RGO rule.
- Steel is a separate processed good made in a Steel production building from purchased Iron together with the other inputs of the selected method.
- The owner reaffirmed this existing RGO-to-processing structure, referring to the analogous Base-EU5 chain. It is not a newly requested separate iron-refining market stage.
- No new Iron grade, Scrap, DRI or other intermediate good is introduced. Processing stages without an independent market remain abstracted inside the steel-building method.
- The earlier audit must not present the RGO/Steel-building separation as an unresolved design question. Detailed method inputs and process plausibility can still be checked within that agreed structure; this clarification sets no new quantities and does not prove that Electricity alone performs every chemical step.
- The coal-to-researched-electric furnace progression remains as decided. No existing material or alloy variants are removed.

### Construction goods meaning — concrete, asphalt and masonry units [APPROVED 2026-10-23]
**Owner clarification supersedes the earlier binder-versus-finished-material ambiguity:**
- **Cement represents concrete (Beton)** as the purchased construction material, rather than a separately traded pure cement binder.
- **Bitumen represents asphalt (Asphalt)** as the purchased road/surfacing material, rather than a separately traded pure petroleum binder.
- **Masonry represents finished masonry units / building blocks**, such as bricks and other suitable manufactured building stones. It is not unprocessed Stone RGO output.
- Keep the existing three market goods and candidate keys. No new Concrete/Asphalt goods and no key/file renaming are authorized by this terminology decision.
- Consumers buy the same good regardless of producer method. Construction recipes must therefore work without knowing whether a purchased unit came from an aggregate-rich or simpler production method. Do not charge Stone/Sand again for the same concrete/asphalt already purchased; separate foundations, subbase or other distinct construction elements may have their own inputs.
- **Production recipe follow-up:** all Cement methods must represent an integrated process ending in concrete; all Bitumen methods an integrated process ending in asphalt. Former binder-only descriptions must not be treated as a different output quality. Which mineral inputs are explicitly traded versus abstracted in each route must still be reviewed; no extra ingredient, quantity or method deletion is approved automatically.
- **Updated by approved Masonry revision 2026-10-23:** the old Stone + Cement / Clay + Cement methods are replaced by Cement + Electricity → Masonry (concrete blocks), alongside cut stone and coal-/electric-fired brick routes. Concrete is purchased once; no pure cement/mortar market good introduced.
- Furnace progression, RGO personnel-only operation and other existing decisions remain in force. This is a goods-scope clarification, not numeric balancing or a completed building-recipe design.

### RGO versus building production / Fertilizers demand [APPROVED 2026-10-23]
- Treat RGOs according to the owner's selected Base-EU5-style model: **no ongoing goods inputs, only personnel**. This remains true for all RGO outputs.
- The **same catalogue good may also be produced by a non-RGO building**. Its building production method may consume appropriate purchased goods. Whether the output is catalogued as a raw good does not prohibit inputs when it is produced by a building.
- Fertilizers demand is therefore approved for suitable **non-RGO agricultural production buildings**, including buildings producing the same agricultural goods supplied by RGOs. Do not impose Fertilizers on the RGO or require an artificial helper building for every RGO. Exact buildings and method recipes remain pending; no Fertilizers requirement is implied for unrelated extraction/processing buildings or pure food processing.
- **Fertilizers is now a compulsory purchased input in every Explosives production method**, including the basic and advanced methods. The five current method rows below have been updated. Retain their other existing inputs; Electronic Components remains excluded from Explosives.
- All methods produce the same Explosives good. This is a broad economic input abstraction, not a claim that every physical fertilizer chemistry is interchangeable in real explosive manufacture. No formulations, manufacturing instructions, ratios, prices or numeric yields are specified.
- Bought Fertilizers already represents its upstream production cost. Do not automatically add its upstream materials again for the same share of the product. Existing Basic Chemicals, Saltpeter and Plastics inputs represent separate process/material requirements to be apportioned during balancing, not a second full accounting of purchased fertilizer.
- Direct RGO demand is still excluded, but the conceptual Fertilizers demand gap is now assigned to building-based agriculture and mandatory Explosives production. Demand quantities, agricultural building capacity and balance remain pending.
- Qualitative dependency check: Fertilizers has independent Natural Gas + Electricity, Coal + Electricity and Potash + Electricity routes. No current Fertilizers method consumes Explosives. Adding Fertilizers upstream of Explosives therefore introduces no mandatory return dependency in the documented methods. This is a structural check, not a numerical start-capacity or engine test.

### Current RGO operating rule — personnel only, no goods inputs [APPROVED 2026-10-22]
**Owner clarification:** RGOs fundamentally have no operating inputs other than personnel. This supersedes earlier proposals for Fuel, Electricity, Fertilizers or other goods consumed directly by RGOs.

- Applies to **all RGOs**, including crop agriculture, livestock, forestry, mining and other RGO-based resource gathering, not only field crops.
- RGO production requires personnel; labour costs and detailed employment rules are to be implemented consistently with the selected economic framework. No automatic direct national-treasury wage charge is newly defined.
- **No ongoing purchased goods inputs:** no Electricity, Fuel, Crude Oil, Lubricants, Fertilizers, Tools, Machinery, Explosives or other market goods consumed directly by an RGO. Previous optional Fuel-input proposals for mechanised agricultural RGOs are superseded.
- Separate **non-RGO facilities** may have justified inputs. Do not use nominal helper facilities or compulsory operating charges to silently reintroduce the prohibited RGO input costs.
- This decision concerns RGO operation. Construction/expansion costs, workforce capacity, geography and productivity are separate questions; no free expansion, unlimited output or new construction recipe is authorized here.
- Audit consequence: RGOs consume no Fertilizers or mining Explosives, Fuel, Tools or Lubricants. **Updated 2026-10-23:** Fertilizers demand is assigned to appropriate non-RGO agricultural production buildings and all Explosives methods, as specified above. Other non-RGO demand and all quantities still need assessment.
- The owner suggested this resembles Base EU5. The mod rule is approved independently of that comparison. Exact current Vanilla mechanics, personnel remuneration and expansion costs have not been verified against installed game files; do not present the comparison as an engine-tested fact.

### Current electricity-input scope — RGO exemption and justified non-RGO use [APPROVED 2026-10-22]
**This later owner decision supersedes the former blanket Electricity rule and the earlier agriculture UNDER REVIEW section.**

- **Field crop production through RGOs has no direct Electricity input.**
- The owner further restricted direct Electricity consumption to **non-RGO production where it makes sense**. Therefore RGO extraction/harvesting itself is exempt from the blanket purchased-Electricity requirement. This is the selected gameplay scope; it is not a claim that real farms or mines never use electric equipment.
- Separate non-RGO processing facilities may consume Electricity for a justified process. For example, processing, cooling or pumping represented by a separate non-RGO activity is assessed there; it must not silently restore a compulsory Electricity input to RGO fieldwork.
- **Non-RGO status alone does not justify an Electricity input.** Check the actual production method and technical role: electrical drives, process equipment, controls, cooling or electric furnace heat. The existing industrial method tables retain their approved material concepts, but their formerly automatic Electricity inputs are now subject to this relevance check; no mass deletion from industrial recipes has been decided.
- **Superseded clarification:** possible Fuel inputs for mechanised agricultural RGOs were previously under discussion. The later personnel-only RGO rule above now excludes these and all other direct RGO goods inputs.
- Consequence for the audit: the universal `Electricity → fuel RGO extraction → generation` startup deadlock no longer follows from the approved rules. Specific non-RGO fuel-processing dependencies (e.g. Fuel or Nuclear Fuel fabrication) and market supply still need checking.
- Previous approvals remain: Electricity is traded and accounted for per trade zone/market; every country has starting power plants; each market has 90 days of the inputs actually consumed by its starting generators; the coal-to-researched-electric furnace progression includes Steel. Quantities and technical implementation remain pending.

## Historical global rule — Electricity in every production chain [SUPERSEDED by current RGO/non-RGO scope, 2026-10-22]

**Owner decision:** In the modern setting, **all production consumes Electricity**. This is a global rule, not an optional production method for individual goods. It applies to every proposed production method for the 42 processed/intermediate/final goods, including Beer, Books, Artillery, Cloth, and Fine Cloth, and in principle also to modern primary production (mines, farms, forestry, livestock, and other raw-resource extraction). When documenting any new production method, always list `Electricity` as an input **in addition to the actual materials**. Different methods may use different amounts of Electricity depending on technology, automation, scale and efficiency; no numerical consumption has been approved yet.

**Special technical case — electricity generation:** Electricity producers must not require unavailable grid Electricity merely to begin generating it. Power plants can have auxiliary/self-consumption, ideally treated as a net-output effect or a carefully tested non-blocking auxiliary demand; the representation must avoid an impossible self-input loop. The owner has not yet specified the detailed power-plant mechanics. **Natural Gas is not a universal requirement**: a natural-gas-fired plant may consume it as its fuel, but a brewery, print shop or ordinary factory does not need to consume it merely to account for process heat. Direct Fuel, Natural Gas or other energy/material inputs are added only for a specifically justified method and owner approval.

**Accounting of components:** A raw material already consumed in a distinct intermediate good need not be consumed *again* in the final assembly method. Thus Iron enters via Steel; Copper or Tin used in Machinery/Electronic Components is not automatically consumed again by Artillery. Separate direct consumption is only used when a genuine additional production requirement is agreed. This prevents unintended double counting while retaining the importance of the upstream raw resources.

**Documentation status:** The *presence* of Electricity as an input is approved. Exact Electricity input coefficients, method throughput, cost, workers, building tiers, technology unlocks, and building recipes remain to be calibrated and should not be described as locked.

## Global rule — Additional inputs increase throughput [APPROVED 2026-10-22]

**Owner decision:** When a production method uses **additional market inputs** compared with an otherwise comparable simpler production method for the *same output good*, the more input-intensive method **must produce more units of that output good per comparable production cycle/building capacity**. It should represent an improved production process, not merely an extra input for an unchanged amount of output. This applies to all industries throughout this project and all presently agreed and later reviewed chains.

**Economic qualification:** The higher-input method is designed to offer a genuine productivity benefit and the *potential* for a higher operating profit **if the extra required inputs can be supplied reliably at economically favourable prices**. It is **not guaranteed** to be more profitable under every market condition. Higher input costs, shortages, input prices and freight costs can outweigh the higher output; the market should determine which method is worthwhile. Electricity remains compulsory in both the simple and expanded methods; a method may also use more Electricity or labour as part of the balance.

**Comparison rule:** Compare methods with the **same underlying base route** when deciding the production bonus: e.g., `Lumber + Electricity → Furniture` must yield less Furniture than an otherwise comparable `Lumber + Dyes + Electricity → Furniture` route. The same logic applies to Sand/Basic Chemicals for Glass, Livestock/Basic Chemicals for Leather, or Steel/Machinery/Electronic Components for Small Arms. Alternative *substitutions* such as Steel vs Aluminium furniture, Gold vs Silver jewelry, and Livestock vs Wild Game leather are separate base methods, not automatically ranked just because their input types differ. The principle does not invent a new trade good or promise a universal quality/market-price premium.

**Implementation / balancing status:** The strict rule is **APPROVED**; exact bonus size, relative ingredient amounts, output coefficients, input efficiencies, energy quantities, building capacity, unlock conditions and labour effects remain **PENDING**. Provide explicit method-level output comparisons when these quantities are calibrated later; do not silently assign identical output figures to a simpler method and its more input-intensive upgrade.

## Round 1 — Goods 1–5

> **Status: APPROVED at chain / design-principle level, numerical coefficients NOT SET.** Base-EU5 methods are external reference information, not mod approvals. Modern named methods below translate the approved scope into candidate implementation methods. The `core` variants implement existing owner decisions; entries marked `DETAIL TO VERIFY` or `OPTIONAL / PENDING` are not new independently approved goods or obligations. Base-EU5 method names/tiers are only as far as documented in the linked sources; the exact installed-version script remains the source of truth for complete Vanilla coefficients.

| # | Produced good | Base-EU5 (Vanilla) | EU5 Modern World Mod — agreed direction |
| --- | --- | --- | --- |
| 1 | **Beer** | Brewery / Beer Workshop / Large-scale Brewery / Brewery Mill; grain, fruit and honey-related inputs vary by method. | Alternative suitable brewing feedstocks **plus Electricity in every method**. **No mandatory Natural Gas**. Styles/scale stay methods of one Beer good. |
| 2 | **Books** | Scriptorium, Printers Shop, Printing Manufactory, Printing Mill; mostly Paper, and methods with Dyes / Lead. | **Paper + Dyes + Electricity → Books**; technologies/efficiencies represented through methods. |
| 3 | **Artillery** (Vanilla: Cannons) | Bronze: Copper + Tin + Tools; wrought iron: Iron + Tools; various artillery/shot methods; later foundries/factories. | **Steel + Machinery + Electricity → Artillery**. Advanced variant adds **Electronic Components**. No separate Copper, Tin or Iron input in final assembly. |
| 4 | **Cloth** | Cotton/Wool/Fiber Crops → Cloth with different textile-method tiers. | Cotton, Wool, Fiber Crops, Silk and Synthetic Fibers, including realistic blends; **Electricity always required**. |
| 5 | **Fine Cloth** | Finishing Cloth or direct Wool/Silk specialty methods; some consume Dyes. | **Cloth + Dyes + Electricity → Fine Cloth**, plus direct high-grade fiber routes and appropriate blends, all with Electricity. |

### 1. Beer [CHAIN APPROVED]

**Vanilla reference (not our mod).** The shared trade good `beer` is produced at Brewery, Beer Workshop, Large-scale Brewery and Brewery Mill. Known distinct methods include grain brewers, wheat beer, millet/sturdy-grain beer, maize beer, rice beer, fruit cider/beer and honey/braggot variants. Some Vanilla recipes consume Wheat, Sturdy Grains, Maize, Rice, Fruit, Beeswax, Lumber or Tools; the exact recipe varies with the building tier. For instance, the **Large-scale Brewery / Beer Manufactories** method uses Lumber + Wheat + Tools to make Beer, and Beer Workshop methods vary their primary inputs. These historical methods do **not** have to retain obsolete inputs in the modern design.

Sources: [Vanilla Large-scale Brewery with exact material amounts](https://eu5db.com/building/brewery_manufactory), [Beer Workshop variant script](https://eu5db.com/ru/building/beer_workshop), [Brewery](https://paradoxpedia.com/eu5/buildings/brewery/). No complete quantity-accurate Vanilla dump is claimed here; version differences must be resolved against the installed game data.

**Modern production methods — each is a distinct method of the SAME `Beer` output:**

| Method / candidate implementation ID | Material inputs in addition to compulsory Electricity | Output | Design intention / status |
| --- | --- | --- | --- |
| `beer_sturdy_grains` — Standard Grain Brewery | Sturdy Grains + **Electricity** | Beer | CORE; contemporary grain-based brewing; normal route. |
| `beer_wheat` — Wheat Brewery | Wheat + **Electricity** | Beer | CORE; wheat-based beer; alternative grain route. |
| `beer_maize_blend` — Maize Adjunct Brewery | Sturdy Grains + Maize + **Electricity** | Beer | CORE; use of maize as adjunct to ordinary grain brewing. |
| `beer_rice_blend` — Rice Adjunct Brewery | Sturdy Grains + Rice + **Electricity** | Beer | CORE; rice-containing light beers. |
| `beer_multi_grain` — Multi-Grain Brewery | Sturdy Grains + Wheat (optionally Maize or Rice by method choice) + **Electricity** | Beer | CORE; mixed-cereal methods should use real fixed EU5 input combinations, not arbitrary per-cycle substitutions. |
| `beer_fruit` — Fruit Fermentation | Fruit + **Electricity** | Beer | VANILLA-INSPIRED OPTION; preserves broad beer/cider abstraction if desired. Not necessarily the same product in real-world terminology. |
| `beer_sugar_adjunct` — Sugar-Assisted Brewing | Sturdy Grains + Sugar + **Electricity** | Beer | OPTIONAL / PENDING; specific recipes only, not obligatory. |
| `beer_honey_style` — Honey-Based Brewing | Sturdy Grains + Beeswax + **Electricity** | Beer | OPTIONAL / PENDING; only if catalogued Beeswax continues to abstract honey-associated inputs as in Vanilla. |
| `beer_packaged_glass` — Bottled Brewing | Chosen core brewery feedstock + Glass + **Electricity** | Beer | OPTIONAL / PENDING packaging method; Glass represents purchased bottles if explicit packaging inputs are desired. |
| `beer_packaged_aluminium` — Canned Brewing | Chosen core brewery feedstock + Aluminium + **Electricity** | Beer | OPTIONAL / PENDING packaging method. |

**Explicit rules:** Electricity is mandatory on *every* method. Do not list Natural Gas as a direct mandatory brewery input. Water, hops, yeast, fermentation, cleaning and other everyday auxiliaries are part of building/process abstraction unless their own goods are deliberately added later. A production method may vary grain amount, electricity intensity, labour, technology and output; **all coefficient choices pending**. The two packaging options are not compulsory and must not create new Beer goods.

### 2. Books [CHAIN APPROVED]

**Vanilla reference.** Paper is the primary good used by the Scriptorium, Printers Shop, Printing Manufactory, and Printing Mill. Vanilla methods additionally use materials such as Dyes or Lead depending on technology. Do not assume all Vanilla methods use the same additional goods. Sources: [Paper demand by printing buildings](https://eu5db.com/goods/paper), [EU5 building index](https://eu5db.com/building).

**Modern production methods — same `Books` output:**

| Method / candidate implementation ID | Material inputs | Output | Design intention / status |
| --- | --- | --- | --- |
| `books_offset` — Offset Printing | Paper + Dyes + **Electricity** | Books | CORE; standard modern volume book printing. |
| `books_digital` — Digital / Short Run Printing | Paper + Dyes + **Electricity** | Books | CORE; higher flexibility, possibly lower setup labour but potentially higher energy cost per copy. |
| `books_high_volume` — High-Volume Printing | Paper + Dyes + **Electricity** | Books | CORE; industrial mass production; method differs in throughput and labour/energy coefficients. |
| `books_specialty` — Specialised / Colour Printing | Paper + Dyes + **Electricity** | Books | CORE; different paper/ink coefficients, not a new product. |

**Explicit rules:** All methods require Paper, Dyes and Electricity. Binding adhesives, plates, machine depreciation and distribution are abstracted. **Machinery** is not automatically consumed as a recurrent ingredient; installing/upgrading a printing facility is a separate building-capital question. Lead is present in historical Vanilla techniques but is not automatically required for modern Books. Output volumes and numerical input coefficients are not approved.

### 3. Artillery [CHAIN APPROVED]

**Vanilla reference.** Vanilla `cannons` is distinct from modern `Artillery`. It is produced by Cannon Maker, Cannon Workshop, Cannon Foundry and Cannons Factory. The **Cast Bronze Barrels** route historically requires Copper and Tin with Tools; **Wrought Iron Barrels** relies on Iron and Tools. Also listed are **Iron Shot**, **Lead Shot**, **Stone Shot**, and in early tiers **Wooden Barrels**, which represent specialised historic methods rather than new modern goods. Later Cannon Foundries and Gun Factories use their own industrial recipe. Source: [EU5DB Cannons good — all producer methods and tiers](https://eu5db.com/goods/cannons).

**Modern production methods — same `Artillery` output:**

| Method / candidate implementation ID | Material inputs | Output | Design intention / status |
| --- | --- | --- | --- |
| `artillery_standard` — Standard Tube Artillery | Steel + Machinery + **Electricity** | Artillery | CORE; guns, barrels, mounts, mechanical systems. |
| `artillery_advanced` — Digitally Controlled Artillery | Steel + Machinery + Electronic Components + **Electricity** | Artillery | CORE; digital fire control, sensors and automation. |
| `artillery_precision` — Advanced High-Tech Assembly | Steel + Machinery + Electronic Components + **Electricity** | Artillery | CORE method family; greater technical intensity and different proportions / productivity, but no additional goods. |
| `artillery_mobile` — Self-Propelled Artillery Integration | Steel + Machinery + Electronic Components + Vehicles + **Electricity** | Artillery | OPTIONAL / PENDING; add Vehicles only if final assembly of an entire self-propelled system should require a vehicle chassis as a separate finished good. |

**Explicit rule — no direct Copper, Tin, Iron:** These do *not* appear in modern Artillery final-assembly recipe tables. Iron is represented through **Steel**; Copper/Tin and similar components are represented in **Machinery** and **Electronic Components** upstream when their own chains are developed. This is not a claim that every machinery recipe necessarily contains Copper or Tin; merely that no extra final-assembly Copper/Tin should be forced. The mandatory modern final recipe is Steel + Machinery + Electricity; advanced variants additionally require Electronic Components. **Ammunition** and **Explosives** remain distinct consumption chains and are not automatic permanent inputs to artillery manufacturing. No balance coefficients or unit-equipment requirements fixed.

### 4. Cloth [CHAIN APPROVED]

**Vanilla reference.** Vanilla `cloth` uses Cotton, Wool and Fiber Crops in distinct routes. EU5DB lists **Rural Clothmaker**, **Spinners' Guild**, **Cloth Workshop**, **Textile Manufactory**, and **Textile Mill**; for rural/guild/workshop/manufactory/mill tiers, the output varies between cotton, wool and fiber-crop/linen methods. Source: [EU5DB Cloth production-method list](https://eu5db.com/goods/cloth).

**Modern production methods — same `Cloth` output:**

| Method / candidate implementation ID | Material inputs | Output | Design intention / status |
| --- | --- | --- | --- |
| `cloth_cotton` — Cotton Textiles | Cotton + **Electricity** | Cloth | CORE; direct spinning/weaving/knitting. |
| `cloth_wool` — Wool Textiles | Wool + **Electricity** | Cloth | CORE; woollen products. |
| `cloth_fiber_crops` — Linen/Hemp/Jute Textiles | Fiber Crops + **Electricity** | Cloth | CORE; existing aggregated fiber crop family. |
| `cloth_silk` — Silk Textiles | Silk + **Electricity** | Cloth | CORE; standard silk fabric (higher-value applications via Fine Cloth). |
| `cloth_synthetic` — Synthetic Textiles | Synthetic Fibers + **Electricity** | Cloth | CORE; polyester/nylon/acrylic and related fabrics within single good. |
| `cloth_cotton_synthetic` — Cotton–Synthetic Blends | Cotton + Synthetic Fibers + **Electricity** | Cloth | CORE; realistic mixtures with fixed per-method coefficients. |
| `cloth_wool_synthetic` — Wool–Synthetic Blends | Wool + Synthetic Fibers + **Electricity** | Cloth | CORE; durable wool blends. |
| `cloth_fiber_synthetic` — Fiber Crop–Synthetic Blends | Fiber Crops + Synthetic Fibers + **Electricity** | Cloth | CORE; technical/hemp/linen blends. |
| `cloth_silk_synthetic` — Silk–Synthetic Blends | Silk + Synthetic Fibers + **Electricity** | Cloth | CORE; specialist blends; final value/quality expressed through method. |

**Explicit rules:** Every route uses Electricity. Yarn manufacture, weaving/knitting and finishing can be abstracted into the relevant method instead of mandatory separate traded yarn. Material mixing is explicitly allowed through production methods; recipes should be specific rational combinations, not unrestricted interchangeability. **Cloth remains one good, separate from Fine Cloth.** Coefficients, production efficiency and electricity amounts vary by method but are still pending.

### 5. Fine Cloth [CHAIN APPROVED]

**Vanilla reference.** Both converting ordinary **Cloth → Fine Cloth** and methods using direct Wool or Silk exist. Reference tiers: **Tailors' Guild**, **Fine Cloth Workshop**, **Fine Cloth Manufactory**, **Fine Cloth Mill**. Certain methods consume Dyes: notably the verified **Fine Cloth Mill** method uses Cloth + Dyes, whereas the **Fine Cloth Manufactory** method uses Cloth as its primary good. Sources: [Fine Cloth Mill recipe](https://eu5db.com/production_method/fine_cloth_mill_maintenance), [Fine Cloth Manufactory](https://eu5db.com/production_method/fine_cloth_manufactory_maintenance), [Fine Cloth Workshop methods](https://paradoxpedia.com/eu5/buildings/fine_cloth_workshop/).

**Modern production methods — same `Fine Cloth` output:**

| Method / candidate implementation ID | Material inputs | Output | Design intention / status |
| --- | --- | --- | --- |
| `fine_cloth_finished` — Textile Finishing | Cloth + Dyes + **Electricity** | Fine Cloth | CORE; further finishing/preparation of lower-tier fabrics. |
| `fine_cloth_silk` — Premium Silk Weaving | Silk + Dyes + **Electricity** | Fine Cloth | CORE; direct raw-fiber route without mandatory intermediary Cloth. |
| `fine_cloth_wool` — Premium Wool Weaving | Wool + Dyes + **Electricity** | Fine Cloth | CORE; direct fine wool processing. |
| `fine_cloth_synthetic` — Fine Technical/Synthetic Textiles | Synthetic Fibers + Dyes + **Electricity** | Fine Cloth | CORE; high-grade synthetic fiber textiles. |
| `fine_cloth_silk_blend` — Premium Blended Textile | Silk + Synthetic Fibers + Dyes + **Electricity** | Fine Cloth | CORE; realistic silk–synthetic combination. |
| `fine_cloth_wool_blend` — Fine Wool Blend | Wool + Synthetic Fibers + Dyes + **Electricity** | Fine Cloth | CORE; blended high-grade fabric. |
| `fine_cloth_cotton_blend` — Premium Cotton Blend | Cotton + Synthetic Fibers + Dyes + **Electricity** | Fine Cloth | CORE; high-thread-count/premium textile blend. |

**Explicit rules:** Both the ordinary Cloth-finishing route and direct raw-fiber routes are permitted, without automatically needing Cloth as a first stage. Every method consumes Electricity. Dyes is used here as a shared finishing input in the candidate modern routes, in line with the agreed basic Fine Cloth + Dyes method; its exact quantity may be very small depending on color/finish. Different qualities and raw material combinations must not create additional trade goods. No quantities approved.

## Round 2 — Goods 6–10

> **Status: Goods 6–10 CHAIN APPROVED; numeric coefficients pending.** All methods use compulsory Electricity and follow the new approved additional-input → increased-output rule. The listed chain concepts are approved where marked; **all numerical amounts and balance coefficients remain pending**. The Base-EU5 column describes existing methods and is not permission to reuse their historic recipes in 1993. Exact vanilla numeric values below are examples from the linked EU5DB edition, not a full audited dump for every historical building tier.

| # | Produced good | Base-EU5 reference | Modern-Mod design proposal — NOT YET APPROVED |
| --- | --- | --- | --- |
| 6 | **Small Arms** (Vanilla equivalent: **Firearms**, separate from `Weaponry`) | Gunsmith and Guns Workshop: Iron + Tools, or Copper + Tin + Tools, with alternative lead/iron shot methods requiring Saltpeter. Later Firearms Manufactory and Firearms Factory. | **APPROVED:** primitive hunter-gun route Steel + Lumber + Electricity, WITHOUT Machinery and with exceptionally low output; standard Steel + Machinery + Electricity; electronic upgrade with Electronic Components. No Plastics. |
| 7 | **Furniture** | Carpenters' Guild / Furniture Workshop / Furniture Manufactory / Furniture Mill; a verified manufactory recipe is Lumber + Dyes + Tools → Furniture. | **APPROVED:** Several method routes with Lumber, Plastics, Steel or Aluminium and appropriate Cloth, Leather or Dyes; every route consumes Electricity. Additional inputs increase Furniture output over a comparable simpler route. |
| 8 | **Glass** | Glass Guild / Glass Workshop / Glassworks / Glass Mill; Sand + Lumber + Tools, sometimes Alum and Lead, and higher-tier fuel/heat sources. | **APPROVED:** Sand + Electricity base; specialised Basic Chemicals, Lead and Alum methods produce higher Glass output where they add inputs. |
| 9 | **Jewelry** | Jewelers' Guild with separate methods for Gold, Silver, Copper, Gems, Pearls, Amber and Ivory. | **APPROVED:** Single Jewelry good with multiple material-method routes including Platinum-Group Metals; additional gem/pearl settings raise output. Ivory restricted, implementation details pending. |
| 10 | **Leather** | Tannery and Tanning Workshop: Livestock or Wild Game with Sand + Tar + Tools. | **APPROVED:** Livestock/Wild Game + Electricity, industrial alternatives with Basic Chemicals, finished route with Dyes; additional inputs raise Leather output. Tar absent from modern catalogue. |

### 6. Small Arms [CHAIN APPROVED; balance pending]

**Base-EU5 reference, not our Mod:** The relevant Vanilla good is `Firearms` rather than `Weaponry`, which in Vanilla covers a different wider class of arms. The **Gunsmith** (`gun_smith`) offers **Wrought Iron Barrels** (0.521 Iron + 0.313 Tools → 1 Firearms), **Cast Bronze Barrels** (0.48 Copper + 0.096 Tin + 0.289 Tools → 1 Firearms) and smaller **Iron Shot**, **Lead Shot** and **Wooden Barrels** methods. The **Guns Workshop** (`guns_workshop`) has equivalent barrel methods: 0.493 Iron + 0.307 Tools → 1 Firearms, or 0.501 Copper + 0.1 Tin + 0.313 Tools → 1.1 Firearms; its separate shot methods use Iron/Lead + Saltpeter. The chain then progresses to **Firearms Manufactory** and **Firearms Factory**. Vanilla shot-method outputs are historic abstractions and do not make our distinct `Ammunition` production good redundant.

Sources: [Gunsmith](https://eu5db.com/building/gun_smith), [Guns Workshop](https://eu5db.com/building/guns_workshop), [Firearms-specific industries in the building index](https://eu5db.com/building). These amounts are vanilla references only; no modern balance amounts decided.

**Modern candidate production methods — each produces the same `Small Arms` good:**

| Candidate ID / method | Market inputs (all including Electricity) | Output | Rationale / decision |
| --- | --- | --- | --- |
| `small_arms_standard` — Standard Metallic Firearms | Steel + Machinery + **Electricity** | Small Arms | **APPROVED CORE:** 1993-era industrial firearm manufacture; barrel, receiver, mechanisms, assembly. |
| `small_arms_wood` — Primitive Hunting Rifles / Cottage Gunsmith | Steel + Lumber + **Electricity**; explicitly **NO Machinery** | Small Arms | **APPROVED PRIMITIVE ROUTE:** very small output, materially below the standard industrial route. Rural/small artisanal production of simple hunting rifles. Lumber replaces industrial Machinery in this route rather than adding another input. No numeric output locked. |
| `small_arms_electronic` — Electronically Equipped Small Arms | Steel + Machinery + Electronic Components + **Electricity** | Small Arms | **APPROVED UPGRADE:** fire-control/optical aids, electronics and more efficient manufacture. Must have higher Small Arms output than `small_arms_standard`, but the extra input can make it uneconomic if costly or scarce. |

**Approved / excluded:** **No direct Plastics consumption** in any approved Small Arms route (the former `small_arms_polymer` method was **REJECTED**). Ammunition and Explosives are distinct goods and are not automatically deducted to manufacture Small Arms. Direct Copper, Tin or Iron is not required after Steel/Machinery already account for upstream metals. Gunpowder, surface coatings and tooling attrition are abstracted.

**Owner decision (2026-10-22):** Primitive Small Arms use **Steel + Lumber + Electricity**, **without Machinery**, to represent small gunsmith workshops building simple hunting rifles. Output is **very low** compared with industrial production. Modern standard/electronic routes remain as approved; Plastics is not used. Exact output and balancing amounts remain unset.

### 7. Furniture [CHAIN APPROVED; quantities pending]

**Base-EU5 reference:** Guild and industrial progression includes **Carpenters' Guild**, **Furniture Workshop**, **Furniture Manufactory**, and **Furniture Mill**. At the **Furniture Manufactory**, the published `furniture_manufactory_maintenance` method explicitly uses **2.027 Lumber + 0.225 Dyes + 0.225 Tools → 2 Furniture**. This does not prove other Vanilla tiers have identical proportions or recipes. Furniture remains one trade good rather than independent wooden, upholstered, or metal furniture goods.

Sources: [Manufactory exact method](https://eu5db.com/production_method/furniture_manufactory_maintenance), [Furniture building tiers](https://eu5db.com/building), [Carpenters' Guild](https://paradoxpedia.com/eu5/buildings/furniture_guild/).

**Modern candidate production methods — all produce the same `Furniture` good:**

| Candidate ID / method | Market inputs (all including Electricity) | Output | Rationale / decision |
| --- | --- | --- | --- |
| `furniture_wood` — Basic Wooden Furniture | Lumber + **Electricity** | Furniture | **APPROVED BASE:** timber/board supply and assembly; processing lumber already encapsulated in `Lumber`. |
| `furniture_upholstered` — Fabric Upholstery | Lumber + Cloth + **Electricity** | Furniture | **APPROVED:** sofas, chairs, fabric-covered interior furniture. |
| `furniture_leather` — Leather Upholstery | Lumber + Leather + **Electricity** | Furniture | **APPROVED:** leather-covered furniture. |
| `furniture_plastic` — Molded Plastic Furniture | Plastics + **Electricity** | Furniture | **APPROVED:** mass-produced plastic furnishings. |
| `furniture_steel` — Steel Furniture | Steel + **Electricity** | Furniture | **APPROVED:** lockers, steel desks, shelves and frames. |
| `furniture_aluminium` — Aluminium/Polymer Furniture | Aluminium + Plastics + **Electricity** | Furniture | **APPROVED:** lightweight office/outdoor furniture. |
| `furniture_mixed_frame` — Metal-Frame Upholstery | Steel + Cloth + **Electricity** | Furniture | **APPROVED SPECIALISED METHOD:** mixed steel/textile frame and seating. |
| `furniture_decorated` — Decorated Wood Furniture | Lumber + Dyes + **Electricity** | Furniture | **APPROVED SPECIALISED METHOD:** retain separate finishing or painted furniture method. |

**Scope:** No separate furniture goods by quality or use. Dyes can be included in finishing methods without making it compulsory for unfinished wooden or plastic furniture. `Tools` and `Machinery` could be capacity/maintenance rather than consumed every production cycle; direct consumption is not approved. The intended existing catalogue inputs are the only explicitly tradable components.

**Owner decision:** All listed Furniture methods **APPROVED**, including fabric/leather upholstery, plastic and metal alternatives, mixed-frame methods and the Dyes-finished wood method. Additional inputs versus a comparable base must increase Furniture output. No extra Machinery/Tools per-cycle input was approved beyond the table; if industrial equipment is represented as production capacity or maintenance, that will be designed separately.

### 8. Glass [CHAIN APPROVED; quantities pending]

**Base-EU5 reference:** **Glass Guild**, **Glass Workshop**, **Glassworks**, and **Glass Mill** produce `Glass`. Verified **Glass Guilds** method uses 0.193 Lumber + 0.966 Sand + 0.367 Tools → 0.75 Glass; **Alum & Lead Glass Guilds** uses 0.313 Lumber + 1.01 Sand + 0.414 Tools + 0.041 Alum + 0.081 Lead → 1 Glass. Later tiers and production methods can use coal/heating inputs; for example, the Glass Mill uses Sand and other fuel/material goods. The separate special lead/alum method is a genuinely existing Vanilla production method, not a modern invention.

Sources: [Glass Guild methods and quantities](https://eu5db.com/de/building/glass_guild), [Glass Mill method](https://eu5db.com/pl/building/glass_mill), [Glass good and building list](https://eu5db.com/goods/glass).

**Modern candidate production methods — same output `Glass`:**

| Candidate ID / method | Market inputs (all including Electricity) | Output | Rationale / decision |
| --- | --- | --- | --- |
| `glass_standard` — Standard Glass Production | Sand + **Electricity** | Glass | **APPROVED BASE:** normal sheet/container glass; soda/limestone components abstracted unless Basic Chemicals explicitly required. |
| `glass_chemical` — Industrial Float/Container Glass | Sand + Basic Chemicals + **Electricity** | Glass | **APPROVED:** refining additives and industrial glass compositions. |
| `glass_lead` — Lead Crystal | Sand + Lead + **Electricity** | Glass | **APPROVED:** specialty crystal, not the general glass default. |
| `glass_special` — Technical/Alum Glass | Sand + Alum + Basic Chemicals + **Electricity** | Glass | **APPROVED:** chemical strengthening or specialty glass-making; does not introduce a separate glass grade. |

**Scope:** `Silicon` is not needed as a mandatory glass raw material when `Sand` already represents silica feedstock. Natural Gas, Coal and Fuel are not universal direct glass inputs just because older furnaces used combustion heat; electrical process heating is sufficient for the default model. Technology/efficiency can vary by production method. Specialty glass is still the single `Glass` trade good.

**Owner decision:** All four listed Glass methods **APPROVED**. Baseline Sand + Electricity is sufficient as an abstract route; Basic Chemicals, Lead and Alum appear in their respective specialized production methods. Increased input intensity should increase Glass output compared with the comparable simpler route; particular input/output values remain to be balanced.

### 9. Jewelry [CHAIN APPROVED; quantities pending]

**Base-EU5 reference:** The **Jewelers' Guild** (`jewelry_guild`) has **seven** alternative production methods producing `Jewelry`: **Amber Enhancements**, **Copper Based Jewelry**, **Gems Enhancements**, **Gold Based Jewelry**, **Ivory Enhancements**, **Pearl Enhancements**, **Silver Based Jewelry**. In the published vanilla example, Gold Based Jewelry consumes 0.521 Gold → 1 Jewelry; Silver Based Jewelry consumes 0.694 Silver → 1 Jewelry; Copper Based Jewelry consumes 1.389 Copper → 1 Jewelry. The single-good design can therefore represent drastically different material values and method outputs. Actual decorative metal settings may be abstracted by base Vanilla methods rather than required as additional inputs.

Source: [Jewelers' Guild methods and quantities](https://eu5db.com/building/jewelry_guild).

**Modern candidate production methods — same output `Jewelry`:**

| Candidate ID / method | Market inputs (all including Electricity) | Output | Rationale / decision |
| --- | --- | --- | --- |
| `jewelry_gold` — Gold Jewelry | Gold + **Electricity** | Jewelry | **APPROVED BASE:** precious metal jewelry. |
| `jewelry_silver` — Silver Jewelry | Silver + **Electricity** | Jewelry | **APPROVED BASE:** silver jewelry. |
| `jewelry_copper` — Copper/Fashion Jewelry | Copper + **Electricity** | Jewelry | **APPROVED:** low-price fashion jewelry. |
| `jewelry_gold_gems` — Gem-set Gold Jewelry | Gold + Gems + **Electricity** | Jewelry | **APPROVED:** combine settings and stones. |
| `jewelry_silver_gems` — Gem-set Silver Jewelry | Silver + Gems + **Electricity** | Jewelry | **APPROVED:** second metal choice. |
| `jewelry_gold_pearls` — Gold/Pearl Jewelry | Gold + Pearls + **Electricity** | Jewelry | **APPROVED:** pearl-mounted jewelry. |
| `jewelry_silver_pearls` — Silver/Pearl Jewelry | Silver + Pearls + **Electricity** | Jewelry | **APPROVED:** alternative pearl setting. |
| `jewelry_platinum` — Platinum-Group Precious Jewelry | Platinum-Group Metals + **Electricity** | Jewelry | **APPROVED:** modern precious-metal addition. |
| `jewelry_amber` — Amber Jewelry | Amber + **Electricity** | Jewelry | **APPROVED:** simple amber set/artisan output. |
| `jewelry_gems` — Gem-Focused Jewelry | Gems + **Electricity** | Jewelry | **APPROVED:** preserve separate gem/cutting route. |
| `jewelry_ivory` — Ivory Jewelry | Ivory + **Electricity** | Jewelry | **APPROVED ONLY AS A RESTRICTED ROUTE:** potential historical material method. Availability must reflect 1993+ bans and wildlife protection; never assume legal unrestricted trade. |

**Scope:** No new separate `Luxury Jewelry` or `Costume Jewelry` good. `Pearls`, `Amber`, `Gems`, `Ivory`, and Platinum-Group Metals all already exist in the approved raw-goods catalogue. Quality/price/production efficiency and legal restrictions are parameters or modifiers, not additional goods.

**Owner decision:** All listed Jewelry method concepts **APPROVED**, including precious metal + Gems and + Pearls, platinum-group metal, Gems-only and Amber routes. Additional gemstones or pearls in an otherwise comparable precious-metal method increase Jewelry output; base Gold, Silver, Copper, Amber and Platinum methods need not all have the same efficiency. Ivory is approved only as a **restricted historical material option**, not as permission for unrestricted 1993+ trade. Detailed legal bans/sanctions remain to be designed.

### 10. Leather [CHAIN APPROVED; quantities pending]

**Base-EU5 reference:** **Tannery** and **Tanning Workshop**, later **Tanning Manufactory** and **Tanning Mill**, produce `Leather` by alternative hide sources. At the **Tannery**, one reported method uses **1.087 Livestock + 0.435 Sand + 0.082 Tar + 0.163 Tools → 1 Leather**. The Wild Game tannery option instead uses **1.631 Wild Game + 0.435 Sand + 0.082 Tar + 0.163 Tools → 1 Leather**. At the **Tanning Workshop** the methods use Livestock + Sand + Tar + Tools or Wild Game + Sand + Tar + Tools, with higher output. `Tar` is **not** in the cleaned Modern-Mod raw/produced goods catalogue, so it is only a Vanilla comparison input here.

Sources: [Tannery inputs and output](https://eu5db.com/building/tannery), [Tanning Workshop methods](https://eu5db.com/building/tanning_workshop).

**Modern candidate production methods — all produce the same `Leather`:**

| Candidate ID / method | Market inputs (all including Electricity) | Output | Rationale / decision |
| --- | --- | --- | --- |
| `leather_livestock` — Traditional Livestock Tanning | Livestock + **Electricity** | Leather | **APPROVED BASE:** hides from cattle/other farm stock; vegetable tannins and routine chemicals abstracted. |
| `leather_game` — Regulated Wild-Game Tanning | Wild Game + **Electricity** | Leather | **APPROVED:** game hides; access/volume may be constrained by legal hunting and wildlife rules. |
| `leather_industrial` — Chemical Livestock Tanning | Livestock + Basic Chemicals + **Electricity** | Leather | **APPROVED:** modern industrial treatment, chemistry abstracted into the broad Basic Chemicals good. |
| `leather_game_industrial` — Chemical Wild-Game Tanning | Wild Game + Basic Chemicals + **Electricity** | Leather | **APPROVED:** similar treatment for wild hides, with realistic scale limitations. |
| `leather_finished` — Dyed/Finished Leather | Livestock + Basic Chemicals + Dyes + **Electricity** | Leather | **APPROVED SPECIALISED METHOD:** finishing method using existing goods; not a new quality/grade. |

**Scope:** Leather represents leather and not all synthetic leather substitutes; the latter can appear as Plastics/Cloth/Synthetic Fibers in final-goods methods instead of changing `Leather` into a plastic input good. Do not require obsolete `Tar` just because Vanilla used it. `Sand` and `Tools` are not automatically mandatory unless deliberately justified. Raw hides are not separate goods: Livestock/Wild Game already abstract access to hides. Electricity is mandatory everywhere.

**Owner decision:** All listed Leather methods **APPROVED**, including Livestock and Wild Game sources, Basic Chemicals as extra input of industrial variants, and a Dyes-finishing route. Compared with the matched basic route, the chemical-treated route must produce more Leather; finished/dyed with still more inputs must also yield additional output. Coefficients, legality and availability remain later balance/implementation questions.

### Round 2 decision checkpoint [2026-10-22]

**Approved chain concepts:** Goods **6–10**. Small Arms methods include the primitive hunter-gun variant (Steel + Lumber + Electricity, no Machinery, very low output), standard industrial variant and Electronics upgrade. Plastics for Small Arms is rejected. Furniture, Glass, Jewelry and Leather methods are approved as reviewed.

**Global production-efficiency principle approved:** Adding economically relevant market inputs to an otherwise comparable production method yields **more output units** and a potentially better operating return **if supply and prices allow**. This does not establish numerical bonuses or guarantee profitability at high input prices.

**Still pending:** all input/output coefficients, worker requirements, costs, tech requirements, building assignments and policy restrictions for Ivory. Don't interpret generic method labels as game-ready script keys.

---

## Round 3 — Goods 11–15

> **Status: CHAIN APPROVED for Goods 11–15 (owner confirmation: 22 October 2026).** All proposed production-route concepts and alternative methods in this round are accepted, including previously marked optional/specialised variants as **available method choices, not universal compulsory inputs**. Every method consumes **Electricity**, and a comparable method with additional inputs must have higher output where economically viable. Exact numeric inputs, output values, costs, technologies, buildings and supply-demand coefficients remain **PENDING**. Base-EU5 scripts and their historical numerical quantities are reference information only, not our mod balance.

| # | Produced good | Base-EU5 / Vanilla | Modern Mod — approved design direction (coefficients pending) |
| --- | --- | --- | --- |
| 11 | Liquor | Distillers' Guild, Distillers Workshop, Liquor Manufactory, Distiller Mill. Methods distil Sugar, Rice, Potatoes, Wheat, Beer or Wine, generally with Pottery and Glass for vessels/bottles. | **APPROVED:** Multiple feedstock routes; optional Glass/Ceramics packaging upgrades increase Liquor output without requiring packaging for every method. |
| 12 | Masonry | Mason has at least two separate methods: Stone Bricks (`Stone → Masonry`) and Clay Bricks (`Clay → Masonry`). | **APPROVED:** Stone or Clay + Electricity, optional Cement-based higher-output masonry method; avoid counting the same Cement again downstream. |
| 13 | Naval Supplies | Naval Supplies Guild/Workshop/Manufactory/Mill use Lumber, Fiber Crops, Tar and Cloth. Coastal boatyards also make Naval Supplies. | **APPROVED MODERN ROLE:** marine fittings, rigging, ship/port maintenance consumables, **not** ship hulls/engines. Methods use Lumber, Cloth, Synthetic Fibers, Rubber, Steel and Lubricants. Shipbuilding still uses direct construction materials. |
| 14 | Paper | Papermakers' Guild, Paper Workshop, Paper Manufactory, Paper Mill; alternative routes include rag/Cloth, Fiber Crops, animal-parchment/Leather and wood pulp. | **APPROVED:** Lumber, Fiber Crops or specialty Cotton base methods; Basic Chemicals and mixing methods increase output. Recycling modeled as efficiency, not a compulsory Paper→Paper circular input. |
| 15 | Porcelain | Porcelain Kiln and Porcelain Manufactory; a verified manufactory uses Clay + Coal + Tools to make Porcelain. | **APPROVED:** Clay + Electricity base, with Sand, Basic Chemicals and/or Dyes as higher-output alternatives. Porcelain remains distinct from Ceramics. |

### 11. Liquor [CHAIN APPROVED; coefficients pending]

**Base-EU5 reference:** **Distillers' Guild** offers six published methods: distilling Sugar, Rice, Potatoes, Wheat, Beer, or Wine. Besides the selected alcoholic/starch/sugar feedstock, these methods also consume both **Pottery** and **Glass**. **Distillers Workshop** offers the same six feedstock choices at a different tier; **Liquor Manufactory** and **Distiller Mill** represent higher output scales. Published example, Guild Sugar Distilling: approximately 0.584 Sugar + 0.097 Pottery + 0.078 Glass → 1 Liquor; workshop Sugar route: approximately 0.626 Sugar + 0.104 Pottery + 0.073 Glass → 1.1 Liquor. These are **Vanilla quantities only**. Vanilla `Pottery` is not a distinct modern catalogue good (our catalogue includes Ceramics and Porcelain, but not Pottery).

References: [Distillers' Guild, six methods and script](https://eu5db.com/es/building/distillers_guild), [Distillers Workshop scripts](https://eu5db.com/zh-hans/building/distillers_workshop), [Liquor Manufactory wheat method](https://eu5db.com/fr/production_method/wheat_distillery_maintenance).

**Approved modern method concepts — all yield the single `Liquor` good:**

| Candidate production method | Inputs including compulsory Electricity | Output | Status / intent |
| --- | --- | --- | --- |
| `liquor_sugar` — Sugar Distillation | Sugar + **Electricity** | Liquor | **APPROVED:** spirit derived from sugar/molasses, rum-type route. |
| `liquor_potatoes` — Potato Spirit | Potatoes + **Electricity** | Liquor | **APPROVED:** vodka/other potato spirits. |
| `liquor_wheat` — Wheat Spirit | Wheat + **Electricity** | Liquor | **APPROVED:** grain distillation. |
| `liquor_rice` — Rice Spirit | Rice + **Electricity** | Liquor | **APPROVED:** rice-based distilled spirits. |
| `liquor_sturdy_grains` — Other Grain Distilling | Sturdy Grains + **Electricity** | Liquor | **APPROVED:** rye/barley-based distillation. |
| `liquor_maize` — Maize Distilling | Maize + **Electricity** | Liquor | **APPROVED:** corn/grain spirit. |
| `liquor_fruit` — Fruit Spirit | Fruit + **Electricity** | Liquor | **APPROVED:** brandy or schnapps from fruit. |
| `liquor_beer` — Beer Distillation | Beer + **Electricity** | Liquor | **APPROVED:** beer as an intermediate alcohol-containing good, as in Vanilla. |
| `liquor_wine` — Wine Distillation | Wine + **Electricity** | Liquor | **APPROVED:** wine spirit / brandy. |
| `liquor_glass_bottled` — Industrial Bottling Upgrade | One separately defined base spirit input (e.g. Wheat, Sugar, Potatoes, or Wine) + Glass + **Electricity** | Liquor | **APPROVED OPTIONAL UPGRADE:** glass packaging is a traded additional good, so for the *same* feedstock this recipe must increase output compared with the corresponding unbottled/distilled base method. Separate engine methods are required per chosen feedstock. |
| `liquor_ceramic_bottled` — Specialty Ceramic Bottling | One separately defined base spirit input + Ceramics + **Electricity** | Liquor | **APPROVED SPECIALISED OPTION:** historical/limited modern ceramic packaging, not necessarily common enough to justify a traded method. |

**Owner decision:** All listed Liquor feedstock methods approved. **Glass is an optional higher-output packaging method, not a mandatory input** in the basic Liquor route; similarly, specialty Ceramics bottling is approved as a niche method, not universal. One feedstock + one packing choice must be represented as a concrete method in the engine, not a runtime free-choice input. Styles and qualities stay methods of the single Liquor good. Packaging yield benefits, costs and exact quantities remain to be balanced.

### 12. Masonry [CHAIN APPROVED; four revised methods APPROVED 2026-10-23; coefficients pending]

**Current scope:** Masonry is the single market good for finished bricks, other building blocks and worked building stones. All methods produce interchangeable Masonry; route labels do not create separate grades or building-eligibility conditions. Stone remains a raw RGO good. Cement is the processed concrete good.

**Base-EU5 reference:** **Mason** uses separate production methods **Stone Bricks** and **Clay Bricks**. Published method `stone_bricks`: **0.417 Stone → 0.5 Masonry**; `clay_bricks`: **0.833 Clay → 0.5 Masonry**, both without Electricity. This is a directly verified example of replacing an input resource while producing the same output. It must not be confused with `Cement`, a separate good in our mod.

Sources: [Stone Bricks EU5 method](https://eu5db.com/pt-br/production_method/stone_bricks), [Clay Bricks EU5 method](https://eu5db.com/fr/production_method/clay_bricks), [Mason building](https://paradoxpedia.com/eu5/buildings/mason/).

**Current approved method list — supersedes the earlier mixed Stone/Cement and Clay/Cement variants:**

| Candidate method | Inputs | Output | Approved role |
| --- | --- | --- | --- |
| `masonry_stone` — Cut Natural Stone | Stone + **Electricity** | Masonry | APPROVED: cutting/finishing natural stone into building units. Not a kiln route; no compulsory Coal input. |
| `masonry_clay_coal` — Coal-Fired Bricks | Clay + Coal + **Electricity** | Masonry | APPROVED STARTING FIRED-CLAY ROUTE: Coal for process heat and Electricity for justified plant auxiliaries. |
| `masonry_clay` — Electrically Fired Bricks | Clay + **Electricity** | Masonry | APPROVED RESEARCH-GATED route: electric furnace heat replaces Coal; no Coal-for-heat input. Retains the earlier candidate ID with its revised unlock condition. |
| `masonry_concrete_blocks` — Concrete Building Blocks | Cement + **Electricity** | Masonry | APPROVED: shaping the purchased concrete good into building units; no repeat Stone/Sand purchase for the concrete already included. This is not a fired-clay kiln method. |

**Approved replacement / identifiers:** Retire `masonry_stone_cement` and `masonry_clay_cement` from the current method list, replacing their ambiguous binder/composite role with `masonry_concrete_blocks`. Add `masonry_clay_coal`; retain `masonry_clay` as the researched electric route. Four methods in total. Earlier approvals remain recorded in the historical decision log.

**Accounting and comparison:** Different raw sources and energy substitutions are not automatically ranked by named-input count. Concrete blocks buy concrete once; a construction site must not repurchase the same concrete or its aggregates for those blocks. Separate additional concrete for a foundation or other independent element is a distinct possible need. All actual construction recipes and input/output quantities remain pending.

### 13. Naval Supplies [CHAIN APPROVED; coefficients pending]

**Consumption decision — preserve Base-EU5 demand structure [APPROVED 2026-10-23]:** Owner sees no reason to redesign Naval Supplies consumers. Keep the Vanilla consumer/demand mechanisms as the starting structure instead of inventing new port/fleet/reparation consumption categories. Verified public game-data references show Naval Supplies in ship construction, ship maintenance and existing maritime building upkeep. The modern material-production methods remain as approved.

**Verified demand examples (public Vanilla definitions, not a local installed-build test):**
- Ship construction and ship maintenance: heavy/light ships, galleys and transports; the goods reference also lists fishing-boat construction and maintenance.
- Existing maritime building maintenance: Naval Base, Shipyard / Grand Shipyard, Dock, Dry Dock, Wharf, Admiralty and Port Authority, plus specialized/historical maritime buildings.
- Other existing demand entries include maritime building construction and preparation for sea exploration. Do not automatically invent modern duplicates or map every historical special building into a new mod building.
- [Naval Supplies consumer and demand index](https://eu5db.com/goods/naval_supplies); [Naval Base maintenance definition](https://eu5db.com/production_method/naval_base_maintenance), source path `in_game/common/building_types/port_buildings.txt`.
- Vanilla Naval Base maintenance buys Naval Supplies alongside Tar, Tools, Lumber and Cloth. Therefore overlapping named materials across upstream/downstream recipes are not automatically an engine restriction or proof of duplicate physical accounting. No obsolete Tar good is reintroduced into the modern catalogue by retaining demand mechanisms.

**Modern boundaries:** Naval Supplies can remain part of ship construction demand as fittings/outfitting without substituting for all direct hull/engine materials. Preserve the existing merchant-transport-cost design; no separate shipping commodity introduced. Exact modern ship/building mapping, compatible script keys and coefficients remain to be checked during implementation. No Vanilla numerical amount is newly approved as modern balance, and no new blanket consumer is added by this decision.



**Base-EU5 reference:** **Naval Supplies Guild**, **Naval Supplies Workshop**, **Naval Supplies Manufactory**, **Naval Supplies Mill**. A verified Guild method consumes **0.196 Lumber + 0.491 Fiber Crops + 0.539 Tar + 0.049 Cloth → 1 Naval Supplies**. Workshop and manufactory methods retain those four input groups at different quantities; a verified manufactory uses **0.879 Lumber + 0.660 Fiber Crops + 0.660 Tar + 0.219 Cloth → 2 Naval Supplies**. Some rural coastal boatyards also turn Lumber + Tar into Naval Supplies. **Tar** is not an existing modern catalogue good and must not accidentally re-enter the modern recipes.

Sources: [Naval Supplies Guild](https://eu5db.com/building/naval_supplies_guild?v=beta), [Naval Supplies Workshop](https://eu5db.com/building/naval_supplies_workshop?v=beta), [Naval Supplies Manufactory](https://eu5db.com/building/naval_supplies_manufactory?v=beta), [Coastal boatyard method](https://eu5db.com/building/fishing_village).

**Previously agreed Modern-Mod boundary, now reaffirmed:** The authoritative goods catalogue says **shipbuilding consumes its construction materials directly** and **merchant shipping is represented through transport costs**. The owner now **approves** the specific maritime supply/maintenance role below. Naval Supplies is **not** a substitute for the direct ship-construction inputs and must not duplicate full hull/engine material costs.

**Approved modern role:** Marine fittings, ropes, mooring/rigging supplies, seals, protective gear, repair and maintenance consumables for ships, ports, shipyards and maritime military facilities; **not** a general substitute for direct Steel, Machinery or other hull/engine construction inputs, and not a separate merchant-shipping tonnage good.

| Candidate method | Inputs | Output | Status / intent |
| --- | --- | --- | --- |
| `naval_supplies_basic` — Conventional Deck and Rigging Stores | Lumber + Cloth + **Electricity** | Naval Supplies | **APPROVED BASE:** ordinary decking/fabric/marine accessory materials. |
| `naval_supplies_fiber` — Synthetic Marine Gear | Synthetic Fibers + Rubber + **Electricity** | Naval Supplies | **APPROVED ALTERNATIVE:** polymer/synthetic rope, protective and sealing accessories. |
| `naval_supplies_hardware` — Industrial Marine Fittings | Steel + Rubber + **Electricity** | Naval Supplies | **APPROVED ALTERNATIVE:** marine fittings/fasteners and seals. |
| `naval_supplies_maintenance` — Expanded Maintenance Kits | Steel + Rubber + Lubricants + **Electricity** | Naval Supplies | **APPROVED HIGHER-OUTPUT UPGRADE** versus same-base `naval_supplies_hardware`; lubricant-backed maintenance consumables. |
| `naval_supplies_combined` — Large Marine Supply Assemblies | Lumber + Cloth + Synthetic Fibers + Rubber + **Electricity** | Naval Supplies | **APPROVED SPECIALISED OPTION:** additional inputs and output compared with a narrower comparable base route, if a mixed production method is desirable. |

**Owner decision:** **APPROVED**: Naval Supplies is the modern traded category for ship/port fittings, rigging, safety, servicing and maintenance consumables, **not the ship itself**. All five method concepts above are approved, including the combined route as a specialised higher-output alternative. **Updated 2026-10-23:** retain the existing Base-EU5 consumer/demand structure as specified above. Modern building/unit mapping, demand rates and method coefficients remain pending; do not add duplicate port/naval/repair demand on top of inherited mechanisms. Maritime freight remains represented through transport costs rather than a wholly new transport good.

### 14. Paper [CHAIN APPROVED; coefficients pending]

**Base-EU5 reference:** **Papermakers' Guild**, **Paper Workshop**, **Paper Manufactory**, and **Paper Mill** produce the same Paper good from alternative historical routes. Listed alternatives include **Rag Paper** using Cloth, **Fiber Pulp Paper** using Fiber Crops, **Animal Parchment** using Leather, and later **Wood-Pulp Paper** or industrial mills using wood. EU5DB explicitly lists Paper Mill Wood-Pulp Paper as a higher output method and the earlier fiber/cloth routes as distinct methods. These are historical Vanilla production options, not mandatory modern inputs.

Sources: [Paper goods / producing buildings and methods](https://eu5db.com/goods/paper), [Papermakers' Guild](https://eu5db.com/de/building/paper_guild), [Paper Manufactory advance](https://eu5db.com/advance/paper_manufactory_advance).

**Approved modern method concepts — all produce Paper:**

| Candidate method | Inputs | Output | Status / intent |
| --- | --- | --- | --- |
| `paper_wood` — Wood Pulp Paper | Lumber + **Electricity** | Paper | **APPROVED BASE:** mechanical pulp from wood; wood processing abstracted in Lumber and method. |
| `paper_fiber` — Fiber Crop Paper | Fiber Crops + **Electricity** | Paper | **APPROVED BASE ALTERNATIVE:** hemp/flax/jute and similar fibers. |
| `paper_chemical_wood` — Industrial Chemical Pulp | Lumber + Basic Chemicals + **Electricity** | Paper | **APPROVED UPGRADE:** more Paper output than `paper_wood`, subject to chemical input availability and costs. |
| `paper_chemical_fiber` — Chemical Fiber Pulp | Fiber Crops + Basic Chemicals + **Electricity** | Paper | **APPROVED UPGRADE:** more Paper output than `paper_fiber`. |
| `paper_mixed_fibers` — Blended Pulp | Lumber + Fiber Crops + **Electricity** | Paper | **APPROVED UPGRADE:** different input combination, compare with chosen base to derive higher output. |
| `paper_cotton` — Cotton Specialty Paper | Cotton + **Electricity** | Paper | **APPROVED SPECIALISED OPTION:** specialty cotton paper, banknote/security papers; may be niche. |
| `paper_cotton_chemicals` — Refined Cotton Paper | Cotton + Basic Chemicals + **Electricity** | Paper | **APPROVED SPECIALISED UPGRADE:** output exceeds `paper_cotton` if adopted. |

**Recycling:** A mere `Paper + Electricity → Paper` method would consume the SAME traded good as it produces, potentially creating a circular recipe without a meaningful external source. Until tested and approved, represent waste-paper recycling through method efficiency, resource reduction, or a tested net-output technique, **not** a mandatory circular Paper input. Recycled paper does not need to become a new separate good.

**Owner decision:** **APPROVED**: Lumber, Fiber Crops and Cotton base routes, chemical upgrades, and blended-fiber Paper methods as listed. Added inputs increase output versus a directly comparable simpler Paper route. **Recycling is represented by efficiency/resource reduction**, with no compulsory circular Paper input and no new Recycled Paper trade good. Coefficients, technology and method viability remain pending.

### 15. Porcelain [CHAIN APPROVED; coefficients pending]

**Base-EU5 reference:** **Porcelain Kiln** and **Porcelain Manufactory** use Clay and firing inputs. Verified Porcelain Manufactory method uses **4.923 Clay + 0.615 Coal + 0.308 Tools → 2 Porcelain**, with the kiln representing an earlier production tier. In the modern setting the original Coal/Tools dependence is not mandatory when Electricity supplies industrial power and heat.

Source: [Porcelain Manufactory methods and exact input quantities](https://eu5db.com/building/porcelain_manufactory), [EU5DB coal good links Porcelain Kiln](https://eu5db.com/goods/coal).

**Approved modern method concepts — all produce Porcelain:**

| Candidate method | Inputs | Output | Status / intent |
| --- | --- | --- | --- |
| `porcelain_basic` — Standard Porcelain | Clay + **Electricity** | Porcelain | **APPROVED BASE:** kaolin/clay/other common ceramic components abstracted in Clay for the simple method. |
| `porcelain_silica` — Industrial Hard Porcelain | Clay + Sand + **Electricity** | Porcelain | **APPROVED UPGRADE:** Sand represents silica/quartz source; higher Porcelain output than baseline. |
| `porcelain_chemical` — Engineered Glazed Porcelain | Clay + Basic Chemicals + **Electricity** | Porcelain | **APPROVED UPGRADE:** glazes/frit/industrial processing; higher output than baseline. |
| `porcelain_decorated` — Decorated Porcelain | Clay + Sand + Dyes + **Electricity** | Porcelain | **APPROVED UPGRADE:** designed/printed/decorated products; output higher than `porcelain_silica` under global rule. |
| `porcelain_advanced` — Industrial Composite Porcelain | Clay + Sand + Basic Chemicals + **Electricity** | Porcelain | **APPROVED SPECIALISED OPTION:** efficient industrial method, higher output than each otherwise comparable subset method. |

**Boundaries:** `Porcelain` remains distinct from `Ceramics` in the modern catalogue, with different usage/demand and no separate porcelain grade/luxury good. Sand is a realistic source of quartz for porcelain mixtures but not necessarily a mandatory traded good in every method. Increased input counts should translate to higher output for relevant same-base upgrades rather than merely saying 'better quality' without yield improvement. Exact amounts and technology/industrial building roles are not established.

**Owner decision:** **APPROVED**: Clay + Electricity basic route; Sand additive, Basic Chemicals glazing, Dyes decoration, and the combined Sand + Basic Chemicals advanced method. All produce the single Porcelain good; additional inputs provide higher output versus relevant comparable simpler methods. Decorative pigments are represented by the existing Dyes good and do not require another separate good.

### Round 3 approval checkpoint [2026-10-22]

**Owner approved all five goods and every suggested method concept in Round 3 (11–15).** Material routes and the modern Naval Supplies role are **CHAIN APPROVED**. Universal Electricity and the additional-input/higher-output rules continue. Previously labelled specialised or optional methods are approved choices **but are not mandatory inputs for every production method**. Still **PENDING**: exact numerical input/output coefficients, efficiencies, wages/workforce, technology unlocks, building assignments, and the precise demand/consumption implementation (especially maritime demand). These candidate method identifiers and historical Vanilla coefficients are not yet game-ready scripts.

---

## Round 4 — Goods 16–20

> **Status: ALL FIVE GOODS 16–20 CHAIN / CONCEPT APPROVED (22 October 2026).** The owner approved all discussed modern production-method variants for Ceramics, Steel, Bitumen and Tools. **Slaves remains a distinct good, using Base-EU5's special Slaves trade/population system as the starting model for forced labour**; it is NOT a factory-made physical commodity. The global Electricity rule applies to actual material production, not to the special demographic process represented by Slaves. Vanilla recipes remain comparisons, not mod recipes. All numerical coefficients, building/workforce assignments, technology and trade/legal implementation details remain pending. When a comparable method adds inputs, its output rises, subject to market profitability.

| # | Modern catalogue good | Verified Base-EU5 (Vanilla) comparison | Approved modern chain — numerical balancing pending |
| --- | --- | --- | --- |
| 16 | **Ceramics** | Vanilla **Pottery** (not `Ceramics`), built through Potters' Guild, Pottery Workshop, Pottery Manufactory and Pottery Mill; e.g. Clay + Lumber + Tools → Pottery. **Porcelain** is a separate existing Vanilla good. | Clay + Electricity → Ceramics; extra Sand, Basic Chemicals, Dyes and optionally Bauxite for specialised production methods. Ceramics remain separate from Porcelain and Masonry. |
| 17 | **Slaves** | Special `slaves_goods` marked `is_slaves=yes`. Slave Centers and Slave Markets represent the good; trading it moves enslaved POPs between markets. This is NOT an ordinary input–output manufacturing recipe. | **APPROVED:** retain the distinct Slaves good **as in Base EU5**, with the special trade/population mechanism used to represent modern forced labour. Exact handling of coerced POPs, markets, legal restrictions and anti-trafficking systems remains to be designed. No electricity-based human 'manufacturing' recipe. |
| 18 | **Steel** | Steel Mill consumes Iron + Coal → Steel; a verified vanilla example uses 2.963 Iron + 2.963 Coal → 4 Steel. | Iron + Electricity or Iron + Coal + Electricity; additional Manganese, Chromium, Nickel, Molybdenum and Tungsten in alternative higher-output steelmaking methods. Steel remains one good. |
| 19 | **Bitumen** | **No standalone Vanilla Bitumen good**, so there is no native Bitumen production recipe to preserve. Vanilla `Tar` is another good and should not be treated as equivalent. | Crude Oil + Electricity → Bitumen; optional mixing with Stone/Sand for asphalt and Rubber/Plastics for modified road/waterproofing materials. |
| 20 | **Tools** | Tools Guild includes Blacksmiths, Stone Tool Makers, Bronze Tool Makers, Copper Tool Makers; Tools Workshop includes Metalwork Workshops. Inputs depend on route; Blacksmiths/Metalwork consume Iron. Later factories/mills also produce Tools. | Steel + Electricity basic modern Tools; alternate Steel routes using Lumber, Plastics, Rubber, Tungsten, Chromium, Electronic Components; Aluminium-based lightweight tools. Machinery remains separate. |

### 16. Ceramics [CHAIN APPROVED; numerical balancing pending]

**Vanilla comparison — `Pottery`, not a good called `Ceramics`:** The relevant good for our modern Ceramics is the ordinary pottery category. A verified **Potters' Guild** production method (`pottery_maintenance`) consumes approximately **1.004 Clay + 0.120 Lumber + 0.050 Tools → 1 Pottery**. **Pottery Workshop** consumes 1.099 Clay + 0.110 Lumber + 0.055 Tools → 1.1 Pottery; **Pottery Manufactory** consumes 1.125 Clay + 0.168 Lumber + 0.113 Tools → 1.5 Pottery. Higher tiers include **Pottery Mill**. Base-EU5's distinct `Porcelain` stays distinct in the mod; it was handled in Round 3.

Vanilla sources: [Potters' Guild](https://eu5db.com/building/pottery_guild), [Pottery Workshop method](https://eu5db.com/fr/production_method/pottery_w_maintenance), [Pottery Manufactory method](https://eu5db.com/fr/production_method/pottery_manufactory_maintenance).

**Approved modern methods — all produce the single `Ceramics` good:**

| Candidate ID / method | All material inputs, including Electricity | Output | Purpose / approved scope |
| --- | --- | --- | --- |
| `ceramics_basic` — Ordinary Ceramics | Clay + **Electricity** | Ceramics | BASE: household pottery, dishes, simple industrial bodies. |
| `ceramics_silica` — Silica-Rich Industrial Ceramics | Clay + Sand + **Electricity** | Ceramics | UPGRADE: industrial ceramic composition; higher output than matched `ceramics_basic`. |
| `ceramics_glazed` — Chemically Glazed Ceramics | Clay + Basic Chemicals + **Electricity** | Ceramics | UPGRADE: glaze, modern additives and controlled processing; higher output than matched basic. |
| `ceramics_coloured` — Coloured / Decorated Ceramics | Clay + Dyes + **Electricity** | Ceramics | UPGRADE: paints/pigments and decoration; higher output than matched basic, if approved. |
| `ceramics_silica_glazed` — Industrial Glazed Ceramics | Clay + Sand + Basic Chemicals + **Electricity** | Ceramics | COMBINED UPGRADE: higher output than comparable two-input methods. |
| `ceramics_bauxite` — Technical Alumina Ceramics | Bauxite + Basic Chemicals + **Electricity** | Ceramics | OPTIONAL HIGH-TECH ALTERNATIVE: alumina/refractory ceramics; refining of Bauxite into ceramic-grade oxide is abstracted, NOT traded as a new good. |
| `ceramics_refractory` — Refractory/Composite Ceramics | Clay + Bauxite + Basic Chemicals + **Electricity** | Ceramics | OPTIONAL HIGH-TECH UPGRADE: refractory/advanced industrial ceramics; more output than basic Clay route. |

**Boundaries and economic logic:** `Porcelain` remains a separate good for its established role; `Masonry` captures brick and tile construction products, whereas `Ceramics` includes household wares and technical ceramic components. No quality-specific goods are created. More input-intensive routes must have higher output than **comparable** simpler routes but could lose money if Sand, Dyes or chemicals become expensive. An alternative clay-based and bauxite-based method cannot be automatically ranked by number of distinct ingredients alone.

**Owner decision:** All listed Ceramics methods approved, including Sand, Basic Chemicals, Dyes and Bauxite-based technical variants. All lead to one Ceramics good, distinct from Porcelain and Masonry. The exact increase in output for richer recipes, coefficients, costs, tech requirements and buildings are to be balanced later.

### 17. Slaves [SPECIAL GOODS MECHANIC APPROVED; exact implementation pending]

**Base-EU5 reference:** The Vanilla good is the distinct special `slaves_goods` carrying `is_slaves = yes`. Unlike ordinary goods, it represents enslaved POPs rather than material items manufactured from inputs. Vanilla **Slave Centers** and **Slave Markets** expose the special good and trade/transfer of that good changes the distribution of enslaved POPs and their labour availability between markets; do not mistake displayed good quantities or building references for an industrial recipe.

Vanilla source: [Slaves goods and special flag](https://eu5db.com/goods/slaves_goods). Technical details must ultimately be verified against the installed EU5 scripts before implementation.

**Owner decision — APPROVED 2026-10-22:** **Keep `Slaves` as a distinct goods category**, following the **Base-EU5 special good and population/trade mechanics**. In the 1993+ setting, its economic meaning includes **forced labour and modern slavery**, with trafficking and forced movement where represented by the engine system. Do not replace this traded special good with a mere generic modifier or delete it from the catalogue. The name `Slaves` is retained for now; no renaming was requested.

**Approved mechanical direction (NOT a normal material-production recipe):**

| System element | Required design direction | Approval / remaining work |
| --- | --- | --- |
| `slaves_goods` good identity | Preserve an independent Slaves good like Vanilla with special population semantics. | **APPROVED**. Exact mod asset keys/version compatibility to verify. |
| Forced labour representation | Use the presence/distribution of the special good and the corresponding coerced POP status/labour mechanics to portray forced work, rather than generating a synthetic labour product. | **APPROVED IN PRINCIPLE**; actual employment, workforce demand, and local population interactions still PENDING. |
| Supply/movement | Adapt the Vanilla slave centres/markets and special intermarket movement of enslaved persons as the reference implementation. | **APPROVED DIRECTION**; sources of forced labour, transfer eligibility, restrictions, enforcement and safeguards to design. |
| Electricity input | **Do not** apply the ordinary `+ Electricity → physical output` recipe to Slaves. The global Electricity rule still holds for actual producing industries, including facilities that employ forced labour; the Slaves trade/POP system itself is a population movement mechanic. | **Required special-category clarification**; not an exemption from electricity in factories. |
| Laws and consequences | Treat the modern legal context of slavery, forced labour and trafficking explicitly, including applicable prohibition/illegality, liberation and social effects. | **NOT YET SPECIFIED**; resolve when laws, POPs, crime and migration mechanics are designed. |

**Important scope limitation:** No industrial recipe transforms raw materials, Electricity or Machinery into people, and no artificial population creation is permitted. The additional-materials/higher-output production rule does **not** apply to the special Slaves good as if people were manufactured objects. The feature is meant to simulate coerced labour and the associated economic/social mechanisms within EU5, not describe forced labour as an ordinary production technique. Its detailed illegal-market operation, legal exposure, victim impacts, enforcement and interactions with buildings remain open for later design.

### 18. Steel [CHAIN APPROVED; numerical balancing pending]

**Vanilla comparison:** Base-EU5 contains a distinct produced `Steel` good. The published **Steel Mill** production method (`steel_mill_maintenance`) uses approximately **2.963 Iron + 2.963 Coal → 4 Steel** per specified building-level recipe; it does **not** consume Electricity. The mod's original catalogue has already established that Steel methods may consume Iron, Coal and/or Electricity and that Manganese is **not mandatory** in the basic recipe. The modern variants below are now approved in principle; numerical recipes remain open.

Sources: [Steel Mill production method with exact vanilla amounts](https://eu5db.com/es/production_method/steel_mill_maintenance), [EU5 raw Iron uses](https://eu5db.com/goods/iron?v=beta), [EU5 coal uses](https://eu5db.com/goods/coal).

**Approved modern methods — all produce one broad `Steel` good:**

| Candidate ID / method | Material inputs, including compulsory Electricity | Output | Purpose / approved scope |
| --- | --- | --- | --- |
| `steel_electric_basic` — Electric Steelmaking | Iron + **Electricity** | Steel | **CATALOGUE-COMPATIBLE CORE:** low-intermediate-input steel route; electric reduction/melting process abstracts preparation; no self-consuming Steel recycling recipe. |
| `steel_coal` — Integrated Coal-Based Steelmaking | Iron + Coal + **Electricity** | Steel | **CATALOGUE-COMPATIBLE CORE:** blast-furnace/basic-oxygen route; compared with same-base electric route, extra Coal must raise achievable Steel output when balanced. |
| `steel_manganese` — Manganese-Alloy Steel | Iron + Coal + Manganese + **Electricity** | Steel | UPGRADE: manganese-added commodity alloy steel; more output than same-base `steel_coal`. |
| `steel_stainless` — Stainless Steel Process | Iron + Chromium + Nickel + **Electricity** | Steel | UPGRADE ALTERNATIVE: chromium/nickel stainless route (compare to electric base); no separate stainless Steel good. |
| `steel_chromium` — Chromium-Alloy Steel | Iron + Coal + Chromium + **Electricity** | Steel | UPGRADE over Coal route; chrome-alloy family. |
| `steel_nickel` — Nickel-Alloy Steel | Iron + Coal + Nickel + **Electricity** | Steel | UPGRADE over Coal route; nickel-alloy family. |
| `steel_molybdenum` — High-Strength Alloy Steel | Iron + Coal + Molybdenum + **Electricity** | Steel | UPGRADE over Coal route; heat-resistant/high-strength steels. |
| `steel_tool_alloy` — Tool/High-Temperature Steel | Iron + Coal + Tungsten + **Electricity** | Steel | UPGRADE over Coal route; tool steel input for tools and machinery. |
| `steel_multi_alloy` — Modern Engineered Alloys | Iron + Coal + Manganese + Chromium + Nickel + **Electricity** | Steel | HIGH-INPUT UPGRADE: larger Steel output than narrower Coal+specific-alloy method, if economically supplied. |
| `steel_dri_gas` — Natural-Gas Direct Reduction | Iron + Natural Gas + **Electricity** | Steel | **APPROVED SPECIALISED VARIANT:** modern DRI route, distinct from Coal route. Natural Gas is NOT universally required, and in 1993 is geographically dependent. |

**Recycling, carbon and trade-good accounting:** Steel is deliberately **one** good. Do not add a separate Stainless Steel, Sheet Steel, Carbon Steel, Scrap Metal or Coke good without explicit catalogue revision. Modern scrap recovery can be modelled through input economy/efficiency and extraction-demand reductions once properly tested; avoid the naïve circular `Steel + Electricity → Steel` recipe. Manganese, Chromium, Nickel, Tungsten and Molybdenum appear as separate market inputs **only in their relevant selected alloy methods**. Extra inputs provide more in-game Steel output per comparable capacity; this is a **gameplay production-efficiency abstraction**, not a claim that a few alloying atoms physically create large mass of steel. Costs can offset added output.

**Owner decision:** All listed Steel methods approved, including electric and coal routes, Manganese/Chromium/Nickel/Molybdenum/Tungsten alloy variants and **Natural Gas direct-reduction (DRI)** as a location/technology-dependent alternative. Steel remains one good. No separate coke/scrap good is created. Numeric output improvements, access, labour, input shares and costs remain to be balanced.

### 19. Bitumen [CHAIN APPROVED; six revised asphalt methods APPROVED 2026-10-23; numerical balancing pending]

**Current scope:** Bitumen is the single market good representing finished asphalt. All six methods below produce that same good; names describe input/output routes, not separately traded grades or product-specific effects. Refining, mineral preparation and mixing are integrated within the production building.

**Vanilla comparison:** Base EU5 has no separate Bitumen/asphalt good. Historical Tar is a different good and is not reintroduced here. The earlier seven-method approval is preserved in the historical decision log; the following six-method revision supersedes the old recipe list.

| Candidate ID / method | Material inputs | Output | Purpose / approved scope |
| --- | --- | --- | --- |
| `bitumen_stone_asphalt` — Stone-Aggregate Asphalt | Crude Oil + Stone + **Electricity** | Bitumen | APPROVED BASE: integrated refining and asphalt mixing. Stone preparation abstracts suitable mineral grading within this route. |
| `bitumen_sand_asphalt` — Sand-Aggregate Asphalt | Crude Oil + Sand + **Electricity** | Bitumen | APPROVED MATERIAL ALTERNATIVE: simplified sand-based mineral route; substitution, not an automatic throughput hierarchy. |
| `bitumen_mixed_asphalt` — Mixed-Aggregate Asphalt | Crude Oil + Stone + Sand + **Electricity** | Bitumen | APPROVED HIGHER-INPUT route over the corresponding simpler mineral routes; output increase subject to later physically plausible balancing. |
| `bitumen_chemicals` — Chemically Assisted Asphalt | Crude Oil + Stone + Basic Chemicals + **Electricity** | Bitumen | APPROVED 2026-10-23: Stone added to the former binder-only chemical method; higher output than comparable stone base under the existing additional-input rule. |
| `bitumen_rubber_asphalt` — Rubber-Modified Asphalt | Crude Oil + Stone + Rubber + **Electricity** | Bitumen | APPROVED SPECIALISED INPUT/OUTPUT route; same output good, higher output than matched stone base. No separately tracked pavement quality. |
| `bitumen_polymer_asphalt` — Polymer-Modified Asphalt | Crude Oil + Stone + Plastics + **Electricity** | Bitumen | APPROVED SPECIALISED INPUT/OUTPUT route; same output good, higher output than matched stone base. No separately tracked pavement quality. |

**Approved consolidation:** `bitumen_refining` (formerly Crude Oil + Electricity) is **merged into `bitumen_stone_asphalt`**, not retained as an aggregate-free seventh method. These are candidate design identifiers, not claims that game scripts already exist. `bitumen_chemicals` keeps its identifier with the added Stone input.

**Construction accounting:** Purchased Bitumen already represents asphalt including its mineral content. Do not charge the same aggregate again for the same asphalt at a road/construction consumer. Distinct subbase or foundation material can still be a separate requirement. Market consumers do not inspect which production method supplied a unit.

**Still pending:** Input quantities, relative outputs, energy draw, workforce, exact buildings, unlocks and engine implementation. No numerical bonuses approved. No mandatory Fuel input or Fuel intermediate stage added; no refinery co-production with Lubricants/Fuel assumed. Technical sourcing for the aggregate/binder distinction: [FHWA asphalt-mixture overview](https://www.fhwa.dot.gov/innovation/everydaycounts/edc-1/wma-faqs.cfm).

### 20. Tools [CHAIN APPROVED; numerical balancing pending]

**Vanilla comparison:** `Tools` is an existing produced good. The **Tools Guild** has four historic alternative methods: **Blacksmiths** (Iron), **Stone Tool Makers** (Stone), **Bronze Tool Makers** (Copper + Tin), and **Copper Tool Makers** (Copper); some also use Lumber or other pre-industrial components. **Tools Workshop** includes **Metalwork Workshops** consuming Iron; later **Tools Manufactory/Tools Factory** tiers also make Tools with industrial materials (their exact complete ingredient lists are not independently verified here). This is a strong Vanilla precedent for material-substitution methods producing the *same Tools good*.

Sources: [Vanilla Tools Guild methods](https://paradoxpedia.com/eu5/buildings/tools_guild/), [Tools Workshop / Metalwork](https://paradoxpedia.com/eu5/buildings/tools_workshop/), [EU5 Iron consumption by Tools Guild and Tools Workshop](https://eu5db.com/goods/iron?v=beta), [Paradox development description of tooling buildings](https://store.steampowered.com/news/posts/?enddate=1757595632&feed=steam_community_announcements).

**Approved modern methods — all produce the same Tools good:**

| Candidate ID / method | Material inputs, including compulsory Electricity | Output | Purpose / approved scope |
| --- | --- | --- | --- |
| `tools_steel` — Standard Steel Tools | Steel + **Electricity** | Tools | BASE: hand tools, workshop equipment, agricultural tools; Iron already accounted for upstream in Steel. |
| `tools_wood_handles` — Wood-Handled Tools | Steel + Lumber + **Electricity** | Tools | UPGRADE: hammers, spades, axes, wooden-handled workshop tools; higher output than matched standard route. |
| `tools_plastic_handles` — Polymer/Composite Tools | Steel + Plastics + **Electricity** | Tools | UPGRADE: synthetic handles and casings; higher output than matched base. |
| `tools_rubber_grip` — Rubber-Insulated Tools | Steel + Rubber + **Electricity** | Tools | UPGRADE: industrial/electrical ergonomic or insulated tools. |
| `tools_carbide` — Tungsten Cutting Tools | Steel + Tungsten + **Electricity** | Tools | UPGRADE: higher-output cutting/drilling tools from tool steel and tungsten-carbide-family materials. |
| `tools_chromium` — Corrosion-Resistant Tools | Steel + Chromium + **Electricity** | Tools | UPGRADE: more advanced corrosion/wear resistant toolmaking. |
| `tools_electronic` — Precision Electronic Tools | Steel + Electronic Components + **Electricity** | Tools | UPGRADE: metering, measurement and other electronic tools; higher output per comparable capacity. |
| `tools_lightweight` — Light Alloy Tools | Aluminium + Steel + **Electricity** | Tools | ALTERNATIVE UPGRADE: mixed aluminium and steel tools; compare with the corresponding Steel base in balancing. |
| `tools_advanced` — High-Efficiency Tool Production | Steel + Plastics + Electronic Components + **Electricity** | Tools | HIGH-INPUT UPGRADE: larger output than Steel+Plastics or Steel+Electronics variant, market prices permitting. |

**Boundaries:** `Tools` is not the same as `Machinery`. Tools covers portable/hand and ordinary tooling and measurement devices; capital machinery, industrial vehicles and dedicated automated plant are a separate future goods chain. Direct Iron is not compulsory when Steel is consumed (prevent double counting). Legacy Copper + Tin, Stone and primitive forging are known from Vanilla but are **not** automatically approved for a 1993 economy. Their potential inclusion would need a specific low-output niche rationale, if desired. Every method includes Electricity; adding another suitable material boosts output compared with an otherwise comparable lower-input variant.

**Owner decision:** All proposed modern Tools methods approved, including Steel-only and variants with Lumber, Plastics, Rubber, Tungsten, Chromium, Electronic Components and Aluminium. **Primitive Vanilla stone, copper and bronze tools are NOT automatically added** to the 1993 routes; no such separate modern primitive Tools recipe was expressly proposed for approval. Exact technology progression, input quantities, output improvements and factory assignments remain pending.

### Round 4 decision checkpoint [APPROVED — 2026-10-22]

**All goods 16–20 have owner approval at the chain and method concept level:** Ceramics (including optional technical/Bauxite variants), Steel (including alloy methods and Natural Gas DRI), Bitumen (including asphalt mixes and modified forms), and Tools (including all listed modern alternatives) are approved production goods. For **Slaves**, the modern representation is deliberately the **retained special Vanilla-style trade good**, depicting forced labour via enslaved POPs/trade rather than a normal factory-made output. No new alternative renaming or nontraded-only representation was accepted.

**Still undecided:** exact unit inputs/outputs, workforce, buildings, technology unlocks and regional availability for material goods; Slaves special-game-script integration, illegal/legal market operation, forced-labour labour-market connections, law enforcement, harm, abolition and population protections; and final design of consumer demand and construction requirements. The **global Electricity rule applies to all actual physical production**, while its special handling in Slaves' non-production demographic transfer preserves a sensible engine model. Relative output for richer methods follows the already-approved rule, but profit is subject to prices and reliable supply.

---

## Round 5 — Goods 21–25

> **Status: CHAIN APPROVED FOR ALL GOODS 21–25 (owner confirmation 22 October 2026); numeric balancing and technical feasibility pending.** All five goods are *new modern goods* with **no equivalent individual good or production-method tree in unmodified Base EU5**. In particular Vanilla `Alum` is an historical raw material, **not** Aluminium metal. The 74-good Vanilla v1.2.1 list (52 raw, 22 produced) is the checkable baseline: [Paradoxpedia EU5 Goods](https://paradoxpedia.com/eu5/goods/). No invented Vanilla quantities or buildings are listed for these goods. All candidate production method concepts listed in this section were accepted; their identifier strings remain placeholders, **not verified game-script keys**. Detailed input/output amounts, technology requirements, building requirements, and physically questionable optional catalyst methods still require modelling and tests.

**Binding global context:** Electricity is a mandatory operating input for non-electricity-producing industrial methods; a power-generating building must not deadlock by consuming the very Electricity it generates. More market inputs must increase output compared with an otherwise comparable less-input-intensive method; profitability still depends on material/energy prices and reliable supply. Material and output ratios, labour, building levels and tech unlocks are not yet fixed.

| # | Modern good | Base-EU5 / Vanilla | Modern production-chain direction (APPROVED concepts; coefficients pending) |
| --- | --- | --- | --- |
| 21 | **Aluminium** | **No Aluminium metal good**, producer or PM. Vanilla `Alum` is a *different raw good*, not aluminium. | **Already-established core:** Bauxite + Electricity → Aluminium. Optional Basic Chemicals, Fluorspar and Coal process additions as higher-output upgrades. |
| 22 | **Rubber** | **No Rubber good**, producer or PM. | **Already-established dual route:** Natural Rubber → Rubber **or** Crude Oil → chemical processing → Rubber. Electricity is mandatory for each modern route; optional Sulfur and Basic Chemicals describe vulcanisation and compound processes. |
| 23 | **Electricity** | **No Electricity good**, producer or PM. | New electricity-generation plants: Coal, Natural Gas, Fuel, Nuclear Fuel or Hydrogen as fuels; hydro, wind, solar and potentially geothermal as site-dependent non-fuel power sources. **No self-consumption deadlock.** |
| 24 | **Fuel** | **No Fuel good**, producer or PM. Historical combustible inputs (Coal etc.) are not a Vanilla substitute for the modern processed good. | **Already-established single output:** Crude Oil refining and biogenic/fuel-synthesis routes all produce the one `Fuel` good; crop routes include **Rapeseed, Soybeans, Sunflowers, Oil Palm**, plus Maize and Sugar. Petrol/diesel/jet/marine/heating fuels NOT split. |
| 25 | **Nuclear Fuel (Brennstäbe)** | **No Nuclear Fuel good**, producer or PM; Uranium is also a modern added raw good. | **Already-established core:** Uranium + Electricity → Nuclear Fuel → Nuclear Power Plant → Electricity; processing-method alternatives with Basic Chemicals and Fluorspar. No additional traded enrichment intermediary by default. |

### 21. Aluminium [CHAIN APPROVED; numeric balance pending]

**Vanilla comparison:** There are *no* Aluminium-smelting buildings or Aluminium production methods in original EU5. Base-game **Alum** is a distinct historic mineral commodity and cannot serve as a substitute for **Bauxite** or finished **Aluminium**. The mod already explicitly approved `Bauxite + Electricity → Aluminium`. Real-world aluminium commonly uses chemical refining of bauxite to alumina and high-electricity electrolytic smelting; the project can abstract alumina into the method. Reference: [World Bank aluminium processing chain (bauxite, caustic soda, electricity and fluoride inputs)](https://documents1.worldbank.org/curated/en/314471468173339400/pdf/DWC8202000Baux0Developing0Countries.pdf).

**Approved modern production method concepts — each yields the single `Aluminium` good:**

| Candidate method ID | All operating market inputs | Output | Proposed role and comparative output |
| --- | --- | --- | --- |
| `aluminium_basic` — Basic Electrolytic Smelting | Bauxite + **Electricity** | Aluminium | **ESTABLISHED CORE**; deliberately compressed full bauxite-to-metal processing, very electricity-intensive. |
| `aluminium_chemical` — Chemically Refined Aluminium | Bauxite + Basic Chemicals + **Electricity** | Aluminium | **APPROVED UPGRADE CONCEPT:** modern bauxite refining/caustic reagent supply; more output than `aluminium_basic` for comparable capacity. |
| `aluminium_fluoride` — Improved Electrolytic Cells | Bauxite + Basic Chemicals + Fluorspar + **Electricity** | Aluminium | **APPROVED UPGRADE CONCEPT:** fluoride-bearing smelting chemistry and more productive cell operations; more output than `aluminium_chemical`. |
| `aluminium_carbon` — Carbon-Anode Refining | Bauxite + Basic Chemicals + Coal + **Electricity** | Aluminium | **APPROVED OPTIONAL ROUTE:** carbon-anode consumption approximated with Coal rather than creating a carbon-anode good; more output than `aluminium_chemical`, but competes for Coal. |
| `aluminium_full` — Integrated Efficient Smelter | Bauxite + Basic Chemicals + Fluorspar + Coal + **Electricity** | Aluminium | **APPROVED OPTIONAL ADVANCED ROUTE:** more output than each comparable smaller-input bauxite route; higher materials and energy bill. |

**Production-chain rules:** Aluminium is one traded good regardless of purity, foil, shapes or alloys. Do **not** create Alumina as a new traded intermediate unless separately approved. Aluminium recycling can lower virgin-bauxite demand through a method/efficiency mechanic, **not** by a naïve self-loop `Aluminium → Aluminium`. `Alum` (Vanilla RGO) is not a synonym for Bauxite. All normal methods consume Electricity; amounts may be high.

**Owner decision (2026-10-22):** The Bauxite + Electricity core and all documented Basic Chemicals, Fluorspar and Coal/carbon-anode alternatives are **APPROVED as production-method concepts**. Coal is a permitted optional route, not a universal smelter requirement. The integrated combined-input method is also approved as an optional route. Exact rates, comparative throughput and power draw remain open.

### 22. Rubber [CHAIN APPROVED; numeric balance pending]

**Vanilla comparison:** Base EU5 has **no traded Rubber good** and no factory methods producing it. Modern-mod raw **Natural Rubber** and produced **Rubber** are intentionally *separate*: tapping/harvesting supplies the raw RGO, while processing gives a standardised usable industrial good. The existing catalogue already establishes an alternate **synthetic route directly from Crude Oil via chemical processing**, with no mandatory intermediate synthetic-rubber good.

**Approved modern production method concepts — all yield the same `Rubber` output:**

| Candidate method ID | All operating market inputs | Output | Proposed role and comparative output |
| --- | --- | --- | --- |
| `rubber_natural` — Basic Natural Rubber | Natural Rubber + **Electricity** | Rubber | **ESTABLISHED NATURAL CORE:** preparation, processing and forming of latex-derived rubber. |
| `rubber_natural_sulfur` — Vulcanised Natural Rubber | Natural Rubber + Sulfur + **Electricity** | Rubber | **APPROVED UPGRADE CONCEPT:** vulcanisation and curing; more Rubber output than the basic natural route, not a new rubber good. |
| `rubber_natural_industrial` — Industrial Compounded Natural Rubber | Natural Rubber + Sulfur + Basic Chemicals + **Electricity** | Rubber | **APPROVED HIGHER-INPUT UPGRADE CONCEPT** compared with `rubber_natural_sulfur`. |
| `rubber_synthetic` — Petroleum-Based Synthetic Rubber | Crude Oil + Basic Chemicals + **Electricity** | Rubber | **ESTABLISHED SYNTHETIC CORE** in concept; petrochemical synthesis inside building PM, no separately traded monomer or synthetic-rubber good. |
| `rubber_synthetic_vulcanised` — Vulcanised Synthetic Rubber | Crude Oil + Basic Chemicals + Sulfur + **Electricity** | Rubber | **APPROVED UPGRADE CONCEPT:** larger output than `rubber_synthetic` if inputs available. |
| `rubber_synthetic_advanced` — Higher-Output Synthetic Compound | Crude Oil + Basic Chemicals + Sulfur + Specialty Minerals + **Electricity** | Rubber | ACCEPTED OPTIONAL CONCEPT; merged raw input can represent neodymium-bearing catalyst material. Preparation is inside the method; no separate Neodymium/catalyst good. Quantitative catalyst use, throughput benefit and era availability pending. |

**Boundaries:** Rubber includes tyres, seals, hoses and similar rubber component material uses; do not split Natural/Synthetic/Fine Rubber into separate goods. `Natural Rubber` continues to be a distinct raw resource, not the output of the factory. Sulfur is optional for selected methods, not a universal compulsory ingredient. Real-world additives don't justify a new trade category by themselves. More inputs must increase Rubber output for a comparable base route; *natural* versus *petroleum-derived* is a **substitution**, not automatically a hierarchy.

**Owner decision (2026-10-22):** Natural Rubber and petroleum-based synthetic Rubber routes, Sulfur vulcanisation and Basic Chemicals upgrades are **APPROVED**. The Specialty Minerals catalyst route remains **an accepted optional concept; the merged category includes neodymium-based catalyst material, with exact consumption and historical availability still pending**; it is not a mandatory catalyst/material requirement. No direct Natural Gas → Rubber route was added in this round. Natural Gas may still be reconsidered later if explicitly requested.

### 23. Electricity [CHAIN / GENERATION TYPES APPROVED; engineering pending]

**Vanilla comparison:** Vanilla has **no Electricity market good, power plants, nuclear fuel chains, or electricity-generating production-method tree**. Industrial demand and power-plant distribution are new design work. This good will have unusual gameplay dependencies because it is a compulsory input for almost every other modern good and raw-resource extraction.

**Already approved technical exception:** Do **not** give every electricity plant a mandatory operating input of the electricity it itself generates. This would create a bootstrap deadlock. Power plants consume their *actual source fuel* (when fuel-fired) or use site potential (renewable/hydro); net output can be reduced by station auxiliary use. Details need EU5 engine testing. 

**Owner-approved generation method concepts — all yield `Electricity`:**

| Candidate method ID | Ongoing consumed market good(s) | Site/plant requirements and design intent | Output | Status |
| --- | --- | --- | --- | --- |
| `electricity_coal` — Coal-Fired Power | Coal | Thermal power station; coal transport and pollution/cost mechanics later. | Electricity | APPROVED CONCEPT; valid in 1993. |
| `electricity_gas` — Gas-Fired Power | Natural Gas | Gas plant, efficient combined-cycle progression possible via technology and method changes. | Electricity | APPROVED CONCEPT; valid in 1993. |
| `electricity_oil` — Fuel-Oil Power | Fuel | Oil-based thermal generation; price/strategic dependence on refined Fuel. | Electricity | APPROVED CONCEPT; valid in 1993. |
| `electricity_nuclear` — Nuclear Power | Nuclear Fuel | Nuclear power plant; requires manufactured fuel rods, high construction / technical requirements. | Electricity | **CATALOGUE CORE ESTABLISHED.** |
| `electricity_hydro` — Hydroelectric | **None at point of generation** | Hydro potential and suitable river/dam infrastructure. No artificial `Water` trade good. | Electricity | APPROVED CONCEPT; site-restricted. |
| `electricity_wind` — Wind Turbines | **None at point of generation** | Wind potential, turbine construction, grid connection; availability/output limited by 1993+ tech and site. | Electricity | APPROVED CONCEPT; site/tech-restricted. |
| `electricity_solar` — Solar Photovoltaics | **None at point of generation** | Sunlight potential, construction costs, tech progression; initially limited 1993 capacity. | Electricity | APPROVED CONCEPT; site/tech-restricted. |
| `electricity_hydrogen` — Hydrogen-Fired Power | Hydrogen | Hydrogen is already an approved separate produced good; conversion back to electricity is **lossy** and must never yield net positive energy after H2 production. | Electricity | APPROVED CONCEPT; balance/technical proof required. |
| `electricity_geothermal` — Geothermal Power | **None at point of generation** | Rare suitable geothermal field with strong location potential and construction cost. | Electricity | APPROVED CONCEPT; geography/engine feasibility TBD. |
| `electricity_biomass` — Biomass Generator | Lumber | Optional small/thermal biomass power; consumes the existing Lumber raw good rather than a new biomass commodity. | Electricity | APPROVED OPTIONAL CONCEPT; compare with other methods on economics, not fuel-count. |

**Buildings vs operating inputs:** Coal, Natural Gas, Fuel, Hydrogen and Nuclear Fuel are consumed as ongoing generation inputs. **Machinery, Aluminium, Steel, Copper, Glass, Silicon, Electronic Components and Batteries** can be purchased for constructing/upgrading/maintaining stations and grids, **not automatically burned per power cycle**. Wind, solar, hydro and geothermal are allowed to have no tradable *operating* fuel; they need capacity investment and geographical potential, so they must not produce unlimited free energy. Pumped storage and Batteries shift/store electricity and incur losses; they do not create new primary energy.

**Safety/economic implementation constraints:** The existing compulsory-Electricity rule applies to every other *normal* industrial producer, but **electricity plants are the designed generation exception**. For plant parasitic consumption, use net-output calculation or a non-blocking on-site mechanic. Ensure `Electricity → Hydrogen → Electricity` yields **less** electricity on return than the electricity required to make and deliver the Hydrogen; likewise no guaranteed profitable `Electricity → Fuel → Electricity` loop. Electrical-grid coverage, local availability, losses, dispatch/curtailment, storage and demand are **not yet mechanically approved**. Engine support for fuel-free generators, location restrictions and net-output rules must be tested by Codex against installed EU5 data.

**Owner decision (2026-10-22):** All listed production technologies are **APPROVED as available generation concepts**: Coal, Natural Gas, Fuel, Nuclear Fuel, Hydro, Wind, Solar, Hydrogen, Geothermal and Biomass/Lumber. Geographic potential, plant construction, feedstock consumption, era/technology restrictions, realistic losses, dispatch and grids still require implementation design. This approval is **not** a claim that infinite fuel-free generation or electricity-positive conversion loops are acceptable.

### 24. Fuel [CHAIN APPROVED; numeric balance pending]

**Vanilla comparison:** Base-EU5 does not have a processed Fuel good, modern refineries, biorefineries or synthetic-fuel production methods. The mod has deliberately defined **one** Fuel good for petrol, diesel, aviation fuel, marine fuel, heating fuels and equivalent use; **Nuclear Fuel is completely separate**. **Natural Gas remains its own raw material for direct use** but may, if approved, be transformed into liquid Fuel in a specific conversion method.

**Approved source scope from the goods catalogue:** All four distinct oil crops (**Rapeseed, Soybeans, Sunflowers, Oil Palm**) have possible fuel-industry uses. Sugar and Maize may feed biofuel production. Crude Oil already supplies petroleum refineries. Oil-crop pressing, fermentation, chemical conversion, hydrogen treatment and distillation remain within production methods unless an intermediate good is separately justified. Different fuel types are not separate goods.

**Approved production method concepts — each creates one `Fuel` good:**

| Candidate method ID | All ongoing inputs including Electricity | Output | Proposed role / method relationship |
| --- | --- | --- | --- |
| `fuel_oil_basic` — Petroleum Refinery | Crude Oil + **Electricity** | Fuel | CORE: main petroleum route from crude. |
| `fuel_oil_chemical` — Advanced Chemical Refining | Crude Oil + Basic Chemicals + **Electricity** | Fuel | APPROVED HIGHER-OUTPUT upgrade to oil base; chemical processing/reforming abstracted. |
| `fuel_oil_hydrogen` — Hydrotreated Refinery | Crude Oil + Hydrogen + **Electricity** | Fuel | APPROVED HIGHER-OUTPUT upgrade to oil base; purchased Hydrogen accounts for hydrotreatment. |
| `fuel_oil_integrated` — Integrated High-Yield Refinery | Crude Oil + Basic Chemicals + Hydrogen + **Electricity** | Fuel | APPROVED OPTIONAL MAX-INPUT oil-route upgrade; more Fuel than comparable chemical or hydrogen alternatives, supply/cost permitting. |
| `fuel_rapeseed` — Rapeseed Biofuel | Rapeseed + **Electricity** | Fuel | **CATALOGUE-COMPATIBLE CORE:** canola/rapeseed oil to liquid biofuel. |
| `fuel_soybeans` — Soybean Biofuel | Soybeans + **Electricity** | Fuel | **CATALOGUE-COMPATIBLE CORE:** separate soybean feedstock production method. |
| `fuel_sunflowers` — Sunflower Biofuel | Sunflowers + **Electricity** | Fuel | **CATALOGUE-COMPATIBLE CORE:** sunflower-oil-derived route. |
| `fuel_oil_palm` — Palm Oil Biofuel | Oil Palm + **Electricity** | Fuel | **CATALOGUE-COMPATIBLE CORE:** palm-oil-derived route. |
| `fuel_maize` — Maize Bioethanol | Maize + **Electricity** | Fuel | APPROVED: fermentation and fuel blending represented inside the method. |
| `fuel_sugar` — Sugar Bioethanol | Sugar + **Electricity** | Fuel | APPROVED: sugar-based fuel route. |
| `fuel_crop_chemical_rapeseed` — Industrial Rapeseed Biodiesel | Rapeseed + Basic Chemicals + **Electricity** | Fuel | APPROVED UPGRADE relative to `fuel_rapeseed`; the same upgrade pattern could apply to the other three oil crops (explicit, separate EU5 methods). |
| `fuel_crop_chemical_soybeans` — Industrial Soybean Biodiesel | Soybeans + Basic Chemicals + **Electricity** | Fuel | APPROVED UPGRADE relative to `fuel_soybeans`. |
| `fuel_crop_chemical_sunflowers` — Industrial Sunflower Biodiesel | Sunflowers + Basic Chemicals + **Electricity** | Fuel | APPROVED UPGRADE relative to `fuel_sunflowers`. |
| `fuel_crop_chemical_oil_palm` — Industrial Palm Oil Biodiesel | Oil Palm + Basic Chemicals + **Electricity** | Fuel | APPROVED UPGRADE relative to `fuel_oil_palm`. |
| `fuel_gas_to_liquids` — Gas-to-Liquids | Natural Gas + Basic Chemicals + **Electricity** | Fuel | APPROVED OPTIONAL: industrial GTL conversion; direct Natural Gas use remains separately possible. |
| `fuel_coal_to_liquids` — Coal-to-Liquids | Coal + Basic Chemicals + **Electricity** | Fuel | APPROVED OPTIONAL: synthetic liquid fuel from Coal; usually high-cost / strategic and not equivalent to direct Coal heating. |

**Economic boundaries:** The output is always `Fuel`; there are no separate market goods for gasoline/diesel/kerosene/bioethanol/biodiesel. Processing of Rapeseed, Soybeans, Sunflowers and Oil Palm is not collapsed into a nonexistent generic `Oil Crops` material; each source retains its own separate EU5 method/input. The Sugar/Maize biofuel options do not force households to burn food: market demand, price and policy must determine competitiveness. `Hydrogen` is a separate good and can be purchased for some refineries, not mandatory for all. The commodity `Fuel` should be used by combustion power stations and transport as appropriate; do not force `Crude Oil → Fuel → Bitumen` when direct oil-to-bitumen is established.

**Owner decision (2026-10-22):** All listed Fuel method concepts are **APPROVED**: crude-oil refining, Basic Chemicals/Hydrogen upgrades, separate Rapeseed/Soybeans/Sunflowers/Oil Palm biofuel routes and their chemical upgrades, Maize and Sugar ethanol, Natural Gas–to-liquids and Coal–to-liquids. All produce **one Fuel good**, with no fuel-type splits. Any multi-output refinery co-production with Bitumen/Lubricants is **not yet designed** and needs game-engine evaluation; approval of Fuel methods does not establish co-production.

### 25. Nuclear Fuel (Brennstäbe) [CHAIN APPROVED; numeric balance pending]

**Vanilla comparison:** Base EU5 has **neither Uranium RGO nor Nuclear Fuel nor nuclear reactors**. These are all modern-mod additions. In the goods catalogue the following chain is already firmly established: **Uranium → Nuclear Fuel (Brennstäbe) → Nuclear Power Plant → Electricity**. Nuclear Fuel is a distinct fuel-rod good and must not be integrated into the general `Fuel` good. No other intermediate is necessary by default.

**Real-world reference:** Nuclear fuel fabrication encompasses uranium ore concentration, chemical conversion, enrichment for most light-water reactors, and fuel-rod/assembly fabrication; enriched uranium needs conversion to a fluoride compound at one stage. The details can stay within method variants while **Uranium** and **Nuclear Fuel** remain the only traded goods across this chain. Sources: [US NRC nuclear fuel-cycle stages](https://www.nrc.gov/facilities-safety/fuel-cycle-facilities/stages-of-the-nuclear-fuel-cycle), [NRC uranium conversion](https://www.nrc.gov/facilities-safety/fuel-cycle-facilities/uranium-conversion). Fluorspar's catalogue application already expressly covers nuclear-fuel processing.

**Approved modern production method concepts — each yields a single `Nuclear Fuel` good:**

| Candidate method ID | All ongoing inputs including Electricity | Output | Proposed role / relative output |
| --- | --- | --- | --- |
| `nuclear_fuel_basic` — Basic Uranium Fuel Fabrication | Uranium + **Electricity** | Nuclear Fuel | **CATALOGUE CORE:** enrichment and rod fabrication compressed; expensive electricity and technical infrastructure still required. |
| `nuclear_fuel_chemical` — Chemically Upgraded Fuel Cycle | Uranium + Basic Chemicals + **Electricity** | Nuclear Fuel | APPROVED UPGRADE: additional conversion/reprocessing reagents, more output than basic. |
| `nuclear_fuel_fluoride` — Fluorine-Based Conversion | Uranium + Fluorspar + **Electricity** | Nuclear Fuel | APPROVED OPTIONAL: alternative fluoride-only process without Basic Chemicals; more output than basic. |
| `nuclear_fuel_full` — Integrated Conversion / Enrichment | Uranium + Basic Chemicals + Fluorspar + **Electricity** | Nuclear Fuel | APPROVED ADVANCED UPGRADE: output greater than comparable subset methods, conditional on feasible supply. |

**Regulation and safety:** Rod production is a specialised, heavily regulated industry with technology/capacity constraints; do not treat a Uranium mine as capable of immediately selling finished Nuclear Fuel without factory investment. Spent fuel, radioactive waste, enrichment grades, dual-use restrictions and reprocessing are distinct **future policy/tech mechanics**, not newly added trade goods. Do not turn Nuclear Fuel into a renewable input or cycle electricity consumed by enrichment back from reactors with physically impossible net gains. **All fabrication methods consume Electricity**, but the **nuclear power plant using this fuel** is subject to the generator exemption and produces net Electricity.

**Owner decision (2026-10-22):** All listed Nuclear Fuel methods are **APPROVED as concepts**: Uranium + Electricity base; Basic Chemicals and Fluorspar individually as alternate upgrades; and the combined chemical/fluoride industrial fuel route. The output remains **Nuclear Fuel (Brennstäbe)** only. Reprocessing, waste, enriched-uranium levels and fuel-cycle regulation remain pending for a later separate system; no new intermediate has been authorised.

### Round 5 decision checkpoint [APPROVED 2026-10-22]

**Owner confirmation:** Goods **21–25** (Aluminium, Rubber, Electricity, Fuel and Nuclear Fuel) and all main methods and optional technology concepts reviewed in this round are accepted. This includes optional Coal-assisted Aluminium production, Sulfur and petrochemical Rubber routes, all discussed power-generation types, biofuel sources and Gas/Coal-to-liquids, and nuclear-fuel chemistry/fluoride variants.

**Standing rules:** All normal production methods consume **Electricity**. Generators must be able to start without depending on their own unavailable output; hydro/wind/solar/geothermal generation consumes site potential and plant capacity, not invented operating fuel. Input-richer *comparable* routes must have higher output potential, but profitability depends on the price and availability of materials. No Fuel subtypes are created; Nuclear Fuel is always separate.

**Technical / implementation reservations (NOT additional owner decisions):** No input or output numerical coefficients, labour requirements, plant capacity, construction methods, energy economics, technical feasibility or geographic restrictions have been fixed. In particular, the optional Specialty Minerals catalyst input for advanced Rubber **requires scientific/implementation validation** rather than silent treatment as a mandatory purchased consumable. Fuel/Bitumen/Lubricants refinery co-production, electricity networks/storage, nuclear spent-fuel mechanics, hydrogen conversion losses and realistic renewable resource potential are still to be specified. The listed candidate keys are not pre-existing EU5 game-script identifiers.

**Round outcome:** 25 of 42 modern processed/final goods have now been reviewed and approved at chain-concept level. Next review: Round 6, goods 26–30.

---

## Round 6 — Goods 26–30

> **Status: CHAIN APPROVED FOR ALL GOODS 26–30 (owner confirmation 22 October 2026); numeric and implementation details pending.** Goods 26–30 exist in the authoritative modern-goods catalogue. **All 50 discussed production method concepts, including optional and niche variants, have now been approved**; method IDs are implementation candidates rather than verified EU5 script identifiers. All five goods are absent as distinct produced goods from the Base-EU5 v1.2.1 catalogue (74 goods: 52 raw / 22 produced). [Vanilla EU5 goods catalogue](https://paradoxpedia.com/eu5/goods/). There are therefore **no direct Vanilla buildings or Vanilla recipes for any of the five**; do not claim otherwise. This section is an agreed chain-design specification, not yet implemented EU5 scripts or calibrated input/output quantities.

**Standing approved rules:** All industrial methods must consume **Electricity**; its amount can vary substantially. Comparable higher-input recipes should produce **more units of the same output** per comparable industrial capacity, but must only be used when the extra inputs are available at profitable prices. Distinct feedstocks (e.g., oil versus gas, maize versus sugar) represent *substitution* and are not automatically better simply because they have more named components. One good per agreed broad category. Processing stages are abstracted when there is no standalone market. Goods used in their own production cannot be mandatory unless a physically/economically sound recursion-proof design is tested. **No production quantities, building costs, efficiency bonuses, fuel efficiencies or technical unlock years have been approved.**

| # | Good | Actual Base EU5 | Modern-Mod APPROVED production-chain concepts |
| --- | --- | --- | --- |
| 26 | **Hydrogen** | Not present; no Vanilla Hydrogen factory. | Natural Gas or Coal reforming/gasification, Crude Oil conversion, and Electricity-intensive water electrolysis, plus niche biomass gasification. No separate 'green'/'grey' goods. |
| 27 | **Lubricants** | Not present; no Vanilla lubricant refinery. | Crude Oil mineral/synthetic refining, Natural Gas–based synthetic routes and alternative biolubricant routes from the four oil crops. All one Lubricants output good. |
| 28 | **Plastics** | Not present; no Vanilla plastic factory. | Crude Oil or Natural Gas petrochemistry, alternative Sugar/Maize bioplastics, and specialty oil-crop feedstock; reinforced/composite methods as variants of the same good. |
| 29 | **Synthetic Fibers** | Not present; no Vanilla synthetic-fibre factory. | Plastics → Synthetic Fibers (polymer to textile fibre) or an integrated Crude Oil / Natural Gas + Basic Chemicals petrochemical route. Dyeing/finishing upgrades. |
| 30 | **Basic Chemicals** | Not present; Vanilla Dyes, Alum, Salt etc. remain distinct existing resources, NOT an interchangeable all-purpose chemicals good. | Separate chemical-industry methods from Sulfur, Salt, Natural Gas, Crude Oil, Coal, Hydrogen, Fluorspar and Phosphate. Outputs represent sulfuric acid, ammonia, methanol, chlor-alkali, soda-ash/fluorochemistry, etc. |

### 26. Hydrogen [CHAIN APPROVED; balance pending]

**Base-EU5:** No Hydrogen trade good and no Hydrogen-producing building or production method. **Modern catalogue:** Hydrogen is already a distinct agreed good for industrial and possible energy/transport uses. Water is not a listed raw trade good; electrolysis can abstract locally available process water, but must draw substantial purchased Electricity. In the physical world, steam methane reforming, coal gasification and water electrolysis are established production paths, although cost, emissions and energy intensity differ substantially. Sources: [US DOE production processes](https://www.energy.gov/cmei/fuels/hydrogen-production-processes), [US EIA reforming and electrolysis](https://www.eia.gov/energyexplained/hydrogen/production-of-hydrogen.php), [IEA historical overview](https://www.iea.org/reports/hydrogen-production-and-storage).

**Approved method concepts — each outputs the same `Hydrogen` good:**

| Method / candidate key | Input goods | Output | Intended difference / provisional status |
| --- | --- | --- | --- |
| `hydrogen_gas_smr` — Natural-Gas Steam Reforming | Natural Gas + **Electricity** | Hydrogen | APPROVED BASE; major viable baseline in 1993. Steam/water and routine catalysts abstracted. |
| `hydrogen_gas_purified` — Enhanced Gas Reforming | Natural Gas + Basic Chemicals + **Electricity** | Hydrogen | APPROVED UPGRADE; purification/sorbents and chemical process assistance as traded consumables. Must yield more Hydrogen than matched gas baseline; verify that chemical consumption is material enough to justify a traded input. |
| `hydrogen_coal_gasification` — Coal Gasification | Coal + **Electricity** | Hydrogen | ALTERNATIVE; coal-based synthesis gas and hydrogen separation; carbon intensive, not a gas-technology upgrade. |
| `hydrogen_coal_purified` — Enhanced Coal Gasification | Coal + Basic Chemicals + **Electricity** | Hydrogen | UPGRADE; additional purification/cleanup, higher output than coal baseline if cost-effective. |
| `hydrogen_oil_reforming` — Heavy-Oil Reforming | Crude Oil + **Electricity** | Hydrogen | ALTERNATIVE; refinery and petroleum-residue hydrogen route. Avoid forcing Crude Oil to become Fuel first. |
| `hydrogen_electrolysis` — Water Electrolysis | **Electricity** (water abstracted) | Hydrogen | PRIMARY TECHNICAL ALTERNATIVE; energy-intensive; no mandatory Natural Gas. Available in 1993 but major scale expansion can be technology-dependent. |
| `hydrogen_electrolysis_improved` — High-Efficiency Electrolyser | **Electricity** (water abstracted) | Hydrogen | TECHNOLOGY UPGRADE; improved output/electricity efficiency from equipment/tech investment, not fabricated additional market consumables. Exact comparative output TBD. |
| `hydrogen_biomass` — Biomass Gasification | Lumber + **Electricity** | Hydrogen | APPROVED NICHE ROUTE; generic biomass source abstracted by Lumber; if adopted, apply scale/geographic/tech realism. |

**Requirements / safety against loops:** Hydrogen is an **energy carrier**, not a new primary source. If Round 5's `Hydrogen → Electricity` power-plant option is implemented, the complete `Electricity → Hydrogen → Electricity` cycle must **lose** net energy. Method efficiencies, conversion units, dispatch costs and hydrogen electricity generation capacity must prevent exploit loops. Environment/emissions may vary by method; colors like green/blue/grey Hydrogen are **not new goods**. Physical air/steam/water feedstocks do not require a newly traded Water good by this proposal. `Basic Chemicals` used for enhancement cannot be a mandatory starting input to every Basic Chemicals route.

**Owner decision (2026-10-22):** All eight Hydrogen methods are **APPROVED** at concept level, including fossil feedstocks, optional biomass, purchased Basic Chemicals for upgraded gas/coal reforming, and both Electricity-only electrolysis methods. Water remains abstracted. Realistic energy conversion losses, process chemistry, grid demand and tech/operating coefficients require separate modelling.

### 27. Lubricants [CHAIN APPROVED; balance pending]

**Base-EU5:** No lubricant trade good or refinery method. **Modern catalogue:** One `Lubricants` good for engines, machinery and factories, separate from Fuel. Industrial lubricants can derive from crude oil, synthetic base oils and vegetable oils; crude-derived lubricant stocks and additives are established routes. Sources: [OECD lubricant base-oil refining (PDF)](https://www.oecd.org/content/dam/oecd/en/publications/reports/2014/09/lubricants-and-lubricant-additives_g1g4855b/9789264221154-en.pdf), [Biolubricants review](https://staging.core.mdpi.com/2075-4442/10/4/70).

**Approved production method concepts — all yield `Lubricants`:**

| Method / candidate key | Input goods | Output | Intended use / status |
| --- | --- | --- | --- |
| `lubricants_mineral` — Mineral Base Oils | Crude Oil + **Electricity** | Lubricants | PRIMARY BASE; separate refinery method from Crude Oil → Fuel/Bitumen. |
| `lubricants_refined` — Industrial Additive Blending | Crude Oil + Basic Chemicals + **Electricity** | Lubricants | UPGRADE; more output than mineral base if additives are economically supplied. |
| `lubricants_hydrotreated` — Hydrogenated High-Performance Oils | Crude Oil + Basic Chemicals + Hydrogen + **Electricity** | Lubricants | HIGH-INPUT UPGRADE compared with refined mineral method. Distinct Hydrogen demand, quality encoded as method. |
| `lubricants_gas_synthetic` — Gas-Based Synthetic Oils | Natural Gas + Basic Chemicals + **Electricity** | Lubricants | SYNTHETIC ALTERNATIVE; natural-gas-derived synthetic base stocks, not Fuel. |
| `lubricants_rapeseed` — Rapeseed Biolubricant | Rapeseed + **Electricity** | Lubricants | BIOBASED ALTERNATIVE; crop-to-oil conversion abstracted. |
| `lubricants_soybeans` — Soybean Biolubricant | Soybeans + **Electricity** | Lubricants | BIOBASED ALTERNATIVE. |
| `lubricants_sunflowers` — Sunflower Biolubricant | Sunflowers + **Electricity** | Lubricants | BIOBASED ALTERNATIVE. |
| `lubricants_oil_palm` — Palm-Oil Biolubricant | Oil Palm + **Electricity** | Lubricants | BIOBASED ALTERNATIVE; trade/geography/policy may affect prices. |
| `lubricants_rapeseed_refined` — Upgraded Rapeseed Lubricant | Rapeseed + Basic Chemicals + **Electricity** | Lubricants | CROP-SPECIFIC UPGRADE; higher output than same crop simple route. |
| `lubricants_soybeans_refined` — Upgraded Soybean Lubricant | Soybeans + Basic Chemicals + **Electricity** | Lubricants | CROP-SPECIFIC UPGRADE; higher output than same crop simple route. |
| `lubricants_sunflowers_refined` — Upgraded Sunflower Lubricant | Sunflowers + Basic Chemicals + **Electricity** | Lubricants | CROP-SPECIFIC UPGRADE; higher output than same crop simple route. |
| `lubricants_oil_palm_refined` — Upgraded Palm-Oil Lubricant | Oil Palm + Basic Chemicals + **Electricity** | Lubricants | CROP-SPECIFIC UPGRADE; higher output than same crop simple route. |
| `lubricants_graphite_additive` — Graphite-Enhanced Grease | Crude Oil + Basic Chemicals + Graphite + **Electricity** | Lubricants | APPROVED SPECIALTY UPGRADE; adds valid modern Graphite demand and higher output, but may be too narrow for a national-scale commodity. |

**Cross-chain decisions:** Oil crops **Rapeseed, Soybeans, Sunflowers, Oil Palm** already have potential food/feed/fuel routes; their lubricant use is a **new proposal** justified by vegetable-oil chemistry, not a previously binding blanket rule. No dedicated biodiesel/oil extraction good is introduced. Refinery Fuel/Bitumen/Lubricants may be related but should not automatically be **joint outputs** until EU5 implementation rules and balance are tested. Recycling/used oil may lower input requirements via technology rather than a self-consuming Lubricants recipe. Extra inputs give more Lubricants for a comparable same-feedstock route; they do not guarantee profitability.

**Owner decision (2026-10-22):** All thirteen Lubricants methods are **APPROVED**: Crude Oil base, chemical and Hydrogen upgrades, Natural Gas-derived synthetics, separate Rapeseed/Soybeans/Sunflowers/Oil Palm routes plus their chemical upgrades, and specialty Graphite additives. Refineries must not automatically double-count Fuel or Bitumen co-products. Numerical output/availability remains pending.

### 28. Plastics [CHAIN APPROVED; balance pending]

**Base-EU5:** No traded Plastics and no polymer-production methods. **Modern catalogue:** One broad `Plastics` good; petrochemical and biobased production must use production methods rather than many additional trade goods (polyethylene, polypropylene, PET, nylon, etc.). Biobased polymer feedstocks include sugar/starch and certain plant oils; industrial viability varies with technology and historical period. Sources: [FNR German biobased material pathways](https://biowerkstoffe.fnr.de/biokunststoffe/nachwachsende-rohstoffquellen), [European Commission JRC on biobased plastics, March 2026](https://joint-research-centre.ec.europa.eu/jrc-news-and-updates/bio-based-plastics-technology-readiness-and-high-cost-key-barriers-wide-use-2026-03-03_en).

**Approved method concepts — all yield `Plastics`:**

| Method / candidate key | Input goods | Output | Intended role / status |
| --- | --- | --- | --- |
| `plastics_oil` — Basic Petrochemical Plastics | Crude Oil + **Electricity** | Plastics | PRIMARY BASE; feedstock cracking/polymerisation abstracted. |
| `plastics_oil_chemical` — Chemically Optimised Polymers | Crude Oil + Basic Chemicals + **Electricity** | Plastics | UPGRADE; more output than matched simple petroleum route. |
| `plastics_gas` — Natural-Gas-Derived Plastics | Natural Gas + Basic Chemicals + **Electricity** | Plastics | PETROCHEMICAL ALTERNATIVE; natural-gas-liquids/ethane abstraction, not requiring Gas → Fuel as a step. |
| `plastics_sugar` — Sugar-Based Bioplastics | Sugar + Basic Chemicals + **Electricity** | Plastics | BIOBASED ALTERNATIVE; technology and economics vary; especially biopolymer routes. |
| `plastics_maize` — Starch-Based Bioplastics | Maize + Basic Chemicals + **Electricity** | Plastics | BIOBASED ALTERNATIVE; e.g., maize starch pathways. |
| `plastics_rapeseed` — Rapeseed-Oil Biopolymers | Rapeseed + Basic Chemicals + **Electricity** | Plastics | SPECIALISED BIOBASED ROUTE; production method / tech limitation rather than a new plastic good. |
| `plastics_soybeans` — Soy-Based Biopolymers | Soybeans + Basic Chemicals + **Electricity** | Plastics | SPECIALISED BIOBASED ROUTE. |
| `plastics_sunflowers` — Sunflower-Based Biopolymers | Sunflowers + Basic Chemicals + **Electricity** | Plastics | SPECIALISED BIOBASED ROUTE; historically/technically more niche. |
| `plastics_oil_palm` — Palm-Oil Biopolymers | Oil Palm + Basic Chemicals + **Electricity** | Plastics | SPECIALISED BIOBASED ROUTE; may require later tech and be economically marginal. |
| `plastics_rubber_blend` — Impact-Modified Petrochemical Plastics | Crude Oil + Basic Chemicals + Rubber + **Electricity** | Plastics | HIGHER-INPUT SPECIALTY UPGRADE over oil/chemicals baseline. Rubber is an independent traded input; yield/output must increase per global rule. |
| `plastics_fiber_composite` — Fibre-Reinforced Polymers | Crude Oil + Basic Chemicals + Fiber Crops + **Electricity** | Plastics | HIGHER-INPUT SPECIALTY UPGRADE over petroleum chemical route; fibre-reinforced biocomposites. |

**Boundaries:** `Plastics` is distinct from `Rubber` and `Synthetic Fibers`; a plastic material can be used upstream of spun synthetic textiles without creating a separate Nylon/PET resin good. Bio-based does **not** imply biodegradable and does not automatically outperform petrochemical methods economically. **1993:** petrochemicals dominant; bio-plastics/plant-oil-derived polymer methods need realistic starting scale, technology unlocking and market restrictions. Do not introduce a recurring mandatory feedstock of `Fuel` when Crude Oil already supplies petrochemicals.

**Owner decision (2026-10-22):** All eleven Plastics methods are **APPROVED** at design level, including petroleum, gas, Sugar, Maize, all four distinct oil crops and Rubber/Fiber Crops speciality blends. Technology timing, niche market scale, input realism and input-to-output ratios remain to be assessed; biobased does not imply biodegradable or universally competitive.

### 29. Synthetic Fibers [CHAIN APPROVED; balance pending]

**Base-EU5:** No synthetic-fibre trade good, producer or method. Base-EU5 uses Wool, Cotton, Fiber Crops, Silk etc. to produce Cloth/Fine Cloth, not petrochemical polyester/nylon. **Modern catalogue:** `Synthetic Fibers` is a distinct, agreed intermediate for **polyester, nylon, acrylic and related synthetic textiles** used alongside natural fibre inputs. It has already been approved as an alternative input in Cloth and Fine Cloth methods, and is relevant to other suitable consumer and industrial-goods chains. Industrial polyester/polyamide pathways derive from petrochemicals and may include an independently traded polymer intermediate. Source: [Brazilian synthetic fibre industry production overview](https://www.abrafas.org.br/en/processes), [S&P Global polyester feedstock chain, April 2026](https://www.spglobal.com/market-intelligence/en/news-insights/research/2026/04/picture-this-polyester-problem-naphtha-shortage).

**Approved method concepts — all yield `Synthetic Fibers`:**

| Method / candidate key | Input goods | Output | Intended role / status |
| --- | --- | --- | --- |
| `synthetic_fibers_polymer_spinning` — Polymer Fibre Spinning | Plastics + **Electricity** | Synthetic Fibers | PRIMARY BASE: polymer resin converted into spun fibre; easiest cross-chain link, additional stage is meaningful because synthetic fibres have their own market. |
| `synthetic_fibers_integrated_oil` — Integrated Petrochemical Fibre | Crude Oil + Basic Chemicals + **Electricity** | Synthetic Fibers | ALTERNATIVE: integrated refinery/chemical/fibre processing without separately purchased Plastics; avoids unnecessary forced intermediate. |
| `synthetic_fibers_integrated_gas` — Gas-Based Synthetic Textile Fibre | Natural Gas + Basic Chemicals + **Electricity** | Synthetic Fibers | APPROVED ALTERNATIVE; gas/ethane as petrochemical precursor, chemistry abstracted. |
| `synthetic_fibers_dyed` — Mass-Coloured Synthetic Fibre | Plastics + Dyes + **Electricity** | Synthetic Fibers | UPGRADE over basic spinning; use of catalogue Dyes before Cloth/Fine Cloth stage, with increased output. Avoid double-counting if downstream textile method also has dyeing requirements. |
| `synthetic_fibers_finished` — Chemically Treated Fibre | Plastics + Basic Chemicals + **Electricity** | Synthetic Fibers | UPGRADE: fibre processing/functional finish for strength and durability; must increase output over basic. |
| `synthetic_fibers_advanced` — Integrated Functional Fibre | Plastics + Basic Chemicals + Dyes + **Electricity** | Synthetic Fibers | HIGH-INPUT UPGRADE: more output than either corresponding dyed or chemical-treated method at equivalent capacity. |
| `synthetic_fibers_oil_advanced` — Integrated Advanced Petrochemical Fibre | Crude Oil + Basic Chemicals + Dyes + **Electricity** | Synthetic Fibers | SPECIALISED UPGRADE over integrated-oil method, if industrial integration is economical. |

**Textile-wide implication:** Downstream `Cloth`, `Fine Cloth`, clothing and suitable ropes/geotextiles remain able to choose Synthetic Fibers alongside Cotton, Wool, Fiber Crops, Silk, etc. through distinct *fixed* production methods and combinations. **Do not** treat all cellulosic regenerated fibres (e.g. viscose/rayon from wood pulp) as synthetic polymer fibres without a later explicit naming/scope decision. `Synthetic Fibers` stays an intermediate, not a second type of Plastics or Cloth. A producer using purchased `Plastics` must not consume the underlying Crude Oil a second time unless genuinely buying additional feedstock. Bio-based Synthetic Fibers can be represented by purchasing `Plastics` produced through approved bio-plastics methods; no automatic extra trade good is needed.

**Owner decision (2026-10-22):** All seven Synthetic Fibers methods are **APPROVED**. Both purchased-Plastics fibre spinning and direct Crude Oil/Natural Gas integration coexist. Dyes/Basic Chemicals upgrades are accepted. A method purchasing Plastics does not also purchase the Crude Oil already included upstream; downstream finishing inputs should not be automatically charged twice.

### 30. Basic Chemicals [CHAIN APPROVED; balance pending]

**Base-EU5:** No broad `Basic Chemicals` traded good in Vanilla. EU5's existing **Dyes, Alum, Salt, and Saltpeter** are separate historic raw materials, but `Basic Chemicals` is **not** a name or alias for those trade goods. Our modern good represents multiple common industrial chemical classes including **sulfuric acid, ammonia, methanol, chlorine, soda ash and fluorochemicals**. The individual raw `Sulfur`, `Salt`, `Fluorspar`, `Phosphate` and existing Dyes continue as distinct goods. **Important Vanilla correction:** Sulfur is a **new modern raw good**, not one of EU5's 52 Vanilla RGOs. (Source: [EU5 goods list](https://paradoxpedia.com/eu5/goods/).)

**Chemical-chain reality:** Chlor-alkali uses salt brine and Electricity; sulfur chemistry draws on Sulfur; methanol may use Natural Gas or Coal; ammonia requires hydrogen and nitrogen (nitrogen from the atmosphere can be abstracted) and uses natural-gas-derived H2 in an integrated industrial route. [German Environment Agency on Haber–Bosch](https://www.umweltbundesamt.de/umweltatlas/reaktiver-stickstoff/verursacher/energiewirtschaft-industrie/was-ist-das-haber-bosch-verfahren), [IEA ammonia technology roadmap](https://www.iea.org/reports/ammonia-technology-roadmap/executive-summary).

**Approved method concepts — all yield the same broad `Basic Chemicals` good:**

| Method / candidate key | Input goods | Output | Intended chemistry / status |
| --- | --- | --- | --- |
| `basic_chemicals_sulfur` — Sulfur-Based Bulk Chemicals | Sulfur + **Electricity** | Basic Chemicals | PRIMARY BASE: sulfuric acid / sulfur chemistry; atmospheric oxygen and water abstracted. |
| `basic_chemicals_salt` — Chlor-Alkali Chemicals | Salt + **Electricity** | Basic Chemicals | PRIMARY BASE: chlorine and sodium hydroxide chemistry; water abstracted. |
| `basic_chemicals_gas` — Natural-Gas Chemicals | Natural Gas + **Electricity** | Basic Chemicals | PRIMARY BASE: integrated methanol/ammonia production with hydrogen generated on site. Requires no purchased Hydrogen to bootstrap. |
| `basic_chemicals_oil` — Petroleum Chemical Feedstocks | Crude Oil + **Electricity** | Basic Chemicals | PRIMARY ALTERNATIVE: petrochemical aromatics/solvents and base intermediates; do not force Fuel as input. |
| `basic_chemicals_coal` — Coal-Based Chemical Industry | Coal + **Electricity** | Basic Chemicals | ALTERNATIVE: gasification/coal chemistry with higher emissions. |
| `basic_chemicals_hydrogen` — External-Hydrogen Ammonia Synthesis | Hydrogen + **Electricity** | Basic Chemicals | ALTERNATIVE: Haber–Bosch ammonia using traded Hydrogen; nitrogen abstracted from air. Not a strict upgrade to gas route because this substitutes one feedstock. |
| `basic_chemicals_fluorspar` — Fluorine Chemistry | Fluorspar + **Electricity** | Basic Chemicals | SPECIALISED ALTERNATIVE: hydrofluoric acid/fluorochemicals for industrial purposes. |
| `basic_chemicals_phosphate` — Phosphoric Acid | Phosphate + Sulfur + **Electricity** | Basic Chemicals | SPECIALISED ROUTE: chemical phosphate processing; different from directly producing the separate Fertilizers good. |
| `basic_chemicals_gas_sulfur` — Integrated Gas/Sulfur Chemicals | Natural Gas + Sulfur + **Electricity** | Basic Chemicals | COMBINED HIGHER-OUTPUT ROUTE than simple gas base: multi-product chemical plant represented as more units of the **same broad chemicals good**. |
| `basic_chemicals_salt_sulfur` — Integrated Chlor/Sulfur Complex | Salt + Sulfur + **Electricity** | Basic Chemicals | COMBINED HIGHER-OUTPUT ROUTE than either Salt or Sulfur base where feasible. |
| `basic_chemicals_hydrogen_sulfur` — Advanced Chemical Complex | Hydrogen + Sulfur + **Electricity** | Basic Chemicals | APPROVED OPTIONAL HIGHER-OUTPUT COMBINATION: diversified chemical processing, not literal mixing Hydrogen with Sulfur to make all basic chemicals. |

**Bootstrap and double counting:** Some methods for Hydrogen, Rubber, Plastics, Lubricants, Synthetic Fibers, Fuel, Nuclear Fuel and Fertilizers consume `Basic Chemicals`, but **the chemical-industry base recipes themselves must not require purchased Basic Chemicals**. Thus `Sulfur + Electricity`, `Salt + Electricity`, `Natural Gas + Electricity`, etc. can start the chemical economy without circular deadlock. A purchased `Hydrogen` input can replace the upstream on-site reforming stage for a particular ammonia method, but should not count the same hydrogen again through Natural Gas. Dyes and Alum stay distinct raw goods. `Fertilizers`, `Explosives` and `Synthetic Fibers` are still distinct produced goods; do not collapse them into Basic Chemicals. The broad-output abstraction represents economic units, **not literally equal physical tonnes** of every chemical category.

**Owner decision (2026-10-22):** All eleven Basic Chemicals methods are **APPROVED**: Sulfur, Salt, Natural Gas, Crude Oil, Coal, Hydrogen, Fluorspar, Phosphate/Sulfur and the three integrated multi-input chemical complexes. Integrated methods represent co-located/diverse operations, not a literal single reaction of all inputs. Independent starting routes prevent chemical-input circular deadlocks; purchasing Hydrogen replaces rather than duplicates internally produced hydrogen from Natural Gas.

### Round 6 decision checkpoint [APPROVED 2026-10-22]

**Owner confirmation:** All five goods **26–30** and all **50 described production method concepts** were accepted without changes. Hydrogen (8), Lubricants (13), Plastics (11), Synthetic Fibers (7) and Basic Chemicals (11) retain every discussed route, including additional-input/higher-output upgrades and optional specialist routes. This completes chain-level review of **30 out of 42** produced goods.

**Already approved global rules remain binding:** Electricity required in all normal industrial processes, with the previously approved non-deadlocking exception for electricity generators; material-intensive upgrades must produce more output than otherwise comparable simpler routes, though higher costs can make them unprofitable. Material substitutes need not be uniformly ranked.

**Still PENDING / explicitly not yet decided:** Exact input and output amounts, workforce, technology unlocks, building placement, energy/chemical feasibility checks, emission/pollution impacts, refinery co-production, upstream double counting, and final EU5 script keys. Hydrogen conversion must not create net energy. Alternative niche production pathways are approved as concepts, not guaranteed large-scale economically viable methods in 1993. Preserve the method-by-method Vanilla comparison and the accepted recipes for eventual Codex implementation.

---

## Round 7 — Goods 31–35

> **Status: CHAIN APPROVED for all goods 31–35 (owner confirmation 22 October 2026); numeric / implementation balancing pending.** The goods `Fertilizers`, `Explosives`, `Silicon`, `Cement` and `Cosmetics and Fragrances` already exist in the modern catalogue. **All 43 presented Round 7 method concepts, including optional alternatives, are approved.** All five lack an individually matching traded good in Vanilla EU5 v1.2.1 (74 goods: 52 raw / 22 produced). Vanilla `Saltpeter`, `Sand`, `Stone`, `Clay`, `Incense`, `Dyes` etc. are upstream comparators, NOT equivalent modern finished goods. EU5 reference: [Paradoxpedia Vanilla goods list](https://paradoxpedia.com/eu5/goods/). Candidate IDs are implementation proposals, not installed Vanilla script keys. Exact numerical coefficients, tech/building assignments and regulated-use details are still pending.

**Standing APPROVED principles:** Modern industrial output **always consumes Electricity**. Alternative raw-material choices make different methods of the **same** good; more inputs in otherwise comparable methods should increase output per production capacity, though extra inputs can make the method less profitable. Avoid duplicate raw materials already present in bought intermediate goods, and avoid accidental circular input dependencies. Numeric quantities, timing, building tiers, labour, per-good demand and availability restrictions remain **unapproved**.

| # | Modern produced good | Base-EU5 / Vanilla verified comparison | Proposed modern production chain (UNAPPROVED) |
| --- | --- | --- | --- |
| 31 | **Fertilizers** | No distinct Fertilizers traded good; precursor `Saltpeter` does exist in Vanilla. | Natural Gas / Coal / bought Hydrogen nitrogen routes; Phosphate + process chemicals and Potash routes; mixed NPK processes. All output `Fertilizers`. |
| 32 | **Explosives** | No standalone modern `Explosives` good; Vanilla has `Saltpeter`, but that is a separate precursor, and weapon-related goods differ. | Industrial energetic-material manufacturing grouped in `Explosives` from Saltpeter / Basic Chemicals and specialised material options, all with Electricity. Separate from `Ammunition`. |
| 33 | **Silicon** | No finished Silicon traded good; `Sand` is a Vanilla raw input, NOT refined silicon metal. | Sand + Coal (or biomass carbon from Lumber) + Electricity for metallurgical silicon; optional Basic Chemicals and Hydrogen for purer industrial grades. |
| 34 | **Cement** | No separate Cement good; Vanilla has `Stone`, `Clay`, `Sand` and manufactured `Masonry`. | Stone (including limestone) + Clay + Electricity as clinker/binder baseline; fuel-fired, additive/aggregate and ready-mix concrete methods. ONE `Cement` good includes cement and concrete per catalogue. |
| 35 | **Cosmetics and Fragrances** | No such finished consumer good; Vanilla `Incense`, `Olives`, `Fruit`, `Beeswax`, `Saffron`, `Dyes` are relevant input goods. | Botanical, oil/wax, chemical and mixed perfumes/cosmetics, with optional Glass/Plastics packaging routes yielding more final goods. |

### 31. Fertilizers [CHAIN APPROVED; numeric balance pending]

**Base-EU5 comparison:** `Fertilizers` does not exist as a distinct good or as a Vanilla factory-output tree. Vanilla `Saltpeter` is a different raw commodity, not equivalent to all modern industrial fertilizer. **Modern scope:** one fertiliser good covers N-, P-, K-, NP-, PK- and NPK-rich products; composition is expressed through production methods, not new categories. In practice industrial nitrogen fertilizers use ammonia from Natural Gas, Coal or externally produced Hydrogen, phosphate fertilizer derives from Phosphate rock and acid processing, and potash fertilizer derives from Potash ores. [Fertilizers Europe — how fertilizer is made](https://www.fertilizerseurope.com/fertilizers-in-europe/how-fertilizers-are-made/), [IEA ammonia roadmap](https://www.iea.org/reports/ammonia-technology-roadmap/executive-summary), [USDA fertilizer markets](https://ers.usda.gov/sites/default/files/_laserfiche/publications/113324/ERR-354.pdf?v=42889).

| Candidate method / concept | Inputs incl. mandatory Electricity | Output | Distinction / approval status |
| --- | --- | --- | --- |
| `fertilizers_natural_gas` — Gas-Based Nitrogen Fertilizer | Natural Gas + **Electricity** | Fertilizers | APPROVED CORE: integrated reforming/ammonia/urea family; air and process water abstracted. Does NOT double-buy Hydrogen already obtained from Natural Gas. |
| `fertilizers_coal` — Coal-Based Nitrogen Fertilizer | Coal + **Electricity** | Fertilizers | APPROVED ALTERNATIVE: coal gasification used instead of gas. |
| `fertilizers_hydrogen` — Bought-Hydrogen Nitrogen Fertilizer | Hydrogen + **Electricity** | Fertilizers | APPROVED ALTERNATIVE: existing traded Hydrogen used for ammonia synthesis without a second compulsory Natural Gas input. |
| `fertilizers_phosphate` — Phosphate Fertilizer | Phosphate + Basic Chemicals + **Electricity** | Fertilizers | APPROVED PHOSPHORUS BASE: acid treatment/processing supplied through broad Basic Chemicals. |
| `fertilizers_phosphate_sulfur` — Integrated Phosphate/Sulfur Fertilizer | Phosphate + Sulfur + **Electricity** | Fertilizers | APPROVED SUBSTITUTION: sulfur processing/acid chemistry within the fertilizer plant rather than bought Basic Chemicals. |
| `fertilizers_potash` — Potash Fertilizer | Potash + **Electricity** | Fertilizers | APPROVED POTASSIUM BASE: processing/granulation of potash into agricultural products. |
| `fertilizers_pk` — PK Blended Fertilizer | Phosphate + Potash + Basic Chemicals + **Electricity** | Fertilizers | APPROVED UPGRADE: multiple mineral inputs, higher output than a comparable simpler Phosphate + Chemicals route. |
| `fertilizers_npk_gas` — Integrated Gas-Based NPK | Natural Gas + Phosphate + Potash + Basic Chemicals + **Electricity** | Fertilizers | APPROVED ADVANCED BLEND: bigger throughput than matched Natural Gas or PK route, if multiple goods available at acceptable prices. |
| `fertilizers_npk_hydrogen` — Hydrogen-Based NPK | Hydrogen + Phosphate + Potash + Basic Chemicals + **Electricity** | Fertilizers | APPROVED ALTERNATIVE ADVANCED: uses bought Hydrogen instead of Natural Gas, can be powered by low-carbon electricity. |

**Design boundaries:** Fertilizers are not a food good. `Phosphate` and `Potash` remain distinct raw goods, `Hydrogen` and `Basic Chemicals` remain intermediate industrial goods; no duplicate `Ammonia`, `Urea`, or `Phosphoric Acid` goods. The atmospheric nitrogen and water used in synthesis are process abstractions. Organic nutrient recovery from agricultural manure could later be implemented through recycling/efficiency rather than charging market `Livestock` as if every unit of manure required slaughtering livestock; such a distinct method is **NOT yet proposed for approval**. Price/availability of natural gas, phosphate and potash should drive national specialisation. **Owner decision (2026-10-22):** All nine methods APPROVED, including the separate N, P, K and combined PK/NPK feedstock routes. Their comparative outputs, resource requirements and production-scale ratios remain to be balanced.

### 32. Explosives [CHAIN APPROVED; numeric balance pending]

**Base-EU5 comparison:** No separate `Explosives` commodity exists in Vanilla EU5. `Saltpeter` exists but is not the same output. Vanilla artillery, gun and military production is not a full modern explosives industrial sector. **Modern scope:** `Explosives` is a regulated intermediate for mining, quarrying, construction/demolition, industrial applications and military supply chains. It is **different from Ammunition**, which is the finished consumable good (#42), and from Small Arms and Artillery (finished equipment). Do not insert separately sold gunpowder goods. For safety and abstraction, recipes below are **high-level economic input categories**, never formulations, procedures, ratios or technical manufacturing instructions.

| Candidate method / concept | Market goods consumed, including Electricity | Output | Distinction / approval status |
| --- | --- | --- | --- |
| `explosives_basic_industrial` — General Industrial Explosives | Fertilizers + Basic Chemicals + **Electricity** | Explosives | APPROVED BASE: broad chemical-sector origin; actual reactive materials safely abstracted within bought Basic Chemicals. **APPROVED 2026-10-23:** Fertilizers required in this and every Explosives method; input/output coefficients pending. |
| `explosives_nitrate_industrial` — Nitrate-Based Industrial Explosives | Fertilizers + Saltpeter + Basic Chemicals + **Electricity** | Explosives | APPROVED UPGRADE: additional dedicated nitrate-resource dependence, higher output than comparable Basic Chemicals base. No mixture/formulation detail. **APPROVED 2026-10-23:** Fertilizers required in this and every Explosives method; input/output coefficients pending. |
| `explosives_specialised_mining` — Industrial Mining Charges | Fertilizers + Basic Chemicals + Plastics + **Electricity** | Explosives | APPROVED UPGRADE: binders/packaging and industrial charge formats; more output than matched base, not an instruction on composition. **APPROVED 2026-10-23:** Fertilizers required in this and every Explosives method; input/output coefficients pending. |
| `explosives_high_output` — Integrated Large-Scale Energetics | Fertilizers + Saltpeter + Basic Chemicals + Plastics + **Electricity** | Explosives | APPROVED MULTI-INPUT UPGRADE: higher industrial throughput than either nitrate or polymer-support route if all resources are affordable. **APPROVED 2026-10-23:** Fertilizers required in this and every Explosives method; input/output coefficients pending. |
| `explosives_advanced_military` — Advanced Explosives Processing | Fertilizers + Basic Chemicals + **Electricity** | Explosives | **APPROVED CORRECTION 2026-10-22:** Electronic Components removed by owner decision. Retained as a method identity with the same input categories as the basic route; any distinct input coefficients/output remain pending. No numerical output bonus has been approved. Fertilizers subsequently added as a universal input on 2026-10-23. **APPROVED 2026-10-23:** Fertilizers required in this and every Explosives method; input/output coefficients pending. |

**Boundary and regulation — current owner decision (2026-10-22):** Explosives remains a single industrial intermediate separate from Ammunition. **Electronic Components is removed from Explosives production and retained in the existing Ammunition methods that use it.** The original five method concepts were approved earlier; the current correction supersedes the electronics input of `explosives_advanced_military`. **Updated 2026-10-23:** Fertilizers is additionally required in all Explosives methods; numerical input/output coefficients remain pending. The retained advanced method now shares the basic route's named input categories; differentiate or consolidate it only during a later agreed method/balancing review. Non-RGO industrial uses and military supply remain possible consumers; RGOs themselves consume no goods under the later personnel-only rule. No explosive composition or manufacturing formula is specified.

### 33. Silicon [CHAIN APPROVED; numeric balance pending]

**Base-EU5 comparison:** `Sand` exists, but Silicon metal and semiconductor-grade silicon do not. **Modern scope:** one `Silicon` traded good for metallurgy, semiconductor processing and possible solar manufacturing; purity and grade through production methods. Industrial Silicon production reduces silica/quartz with a **carbon reductant** in high-temperature electric furnaces; simply listing `Sand + Electricity → Silicon` would omit an important chemical input. [Journal of Sustainable Metallurgy on silicon carbothermic smelting](https://link.springer.com/article/10.1007/s40831-021-00429-0), [silicon production and refinement overview](https://en.institut-seltene-erden.de/seltene-erden-und-metalle/strategische-metalle-2/silizium/).

| Candidate method / concept | Inputs incl. mandatory Electricity | Output | Distinction / approval status |
| --- | --- | --- | --- |
| `silicon_coal` — Metallurgical Silicon | Sand + Coal + **Electricity** | Silicon | APPROVED CORE: silica carbon reduction via electrical furnace; Coal represents the consumed reductant. |
| `silicon_lumber` — Bio-Carbon Silicon | Sand + Lumber + **Electricity** | Silicon | APPROVED ALTERNATIVE: wood-based bio-carbon/charcoal is abstracted in the method, without a separate Charcoal good; not a claim that untreated lumber is fed directly. |
| `silicon_coal_chemicals` — Refined Industrial Silicon | Sand + Coal + Basic Chemicals + **Electricity** | Silicon | APPROVED UPGRADE over coal baseline; chemical purification/cleaning yields more usable silicon at equivalent plant capacity. |
| `silicon_coal_graphite` — Optimised Smelting | Sand + Coal + Graphite + **Electricity** | Silicon | APPROVED UPGRADE: graphite-electrode/process-carbon inputs where justified, higher output than basic coal process; electrode maintenance vs market consumables to be checked. |
| `silicon_electronic` — Electronics-Grade Silicon | Sand + Coal + Basic Chemicals + Hydrogen + **Electricity** | Silicon | APPROVED ADVANCED UPGRADE over chemical refinement; further purification and silicon deposition/completion abstracted, tech/cost restricted. |
| `silicon_biocarbon_refined` — Refined Bio-Carbon Silicon | Sand + Lumber + Basic Chemicals + **Electricity** | Silicon | APPROVED ALTERNATIVE UPGRADE over lumber route. |

**Boundary:** `Silicon` is distinct from `Sand` and later `Electronic Components` — an electronics factory should use Silicon as its processed feedstock and not also be required to buy the original Sand for that same silicon. Metallurgical, solar and semiconductor grades remain methods, not new goods. Efficiency gains from Basic Chemicals/Hydrogen represent more **usable market output**, not a claim of physically creating extra silicon mass from purification. **Owner decision (2026-10-22):** All six methods APPROVED. The Graphite/electrode input remains an optional specialist method; exact continuous graphite consumption and replacement rate must be validated at balancing. Keep Coal- and Lumber-based routes distinct.

### 34. Cement [CHAIN APPROVED; eight concrete methods APPROVED 2026-10-23; numerical balancing pending]

**Current scope:** Cement is the one market good representing concrete (Beton). All methods below produce that same good. Binder manufacture and concrete mixing are integrated within one production method; no separately traded cement-binder good is introduced.

**Vanilla comparison:** Base EU5 has no separate Cement/concrete good. Masonry is distinct. No Vanilla recipe is claimed for this modern good.

**Material accounting:** Stone abstracts limestone for binder production and coarse mineral aggregate, Clay supplies the binder's mineral feedstock, and Sand is fine aggregate. Their eventual input amounts must cover those respective uses without treating the same purchased quantity as available twice. Water is abstracted. The plant buys its raw materials; RGOs producing them still consume only personnel.

| Candidate method / ID | Inputs | Output | Approved role |
| --- | --- | --- | --- |
| `cement_coal_kiln` — Coal-Based Concrete | Stone + Clay + Sand + Coal + **Electricity** | Cement | START STANDARD: integrated binder production and concrete mixing; Coal is process heat, Electricity is justified plant electricity. |
| `cement_gas_kiln` — Gas-Based Concrete | Stone + Clay + Sand + Natural Gas + **Electricity** | Cement | APPROVED ENERGY ALTERNATIVE: Natural Gas replaces Coal as process heat. |
| `cement_fuel_kiln` — Liquid-Fuel-Based Concrete | Stone + Clay + Sand + Fuel + **Electricity** | Cement | APPROVED ENERGY ALTERNATIVE: Fuel replaces Coal as process heat. |
| `cement_electric` — Electric Concrete | Stone + Clay + Sand + **Electricity** | Cement | RESEARCH-GATED: electric process heat replaces the kiln fuel; no Coal-for-heat input. |
| `cement_coal_chemicals` — Chemically Assisted Coal-Based Concrete | Stone + Clay + Sand + Coal + Basic Chemicals + **Electricity** | Cement | UPGRADE to cement_coal_kiln with additional Basic Chemicals; higher output per comparable capacity, numerical bonus pending. |
| `cement_gas_chemicals` — Chemically Assisted Gas-Based Concrete | Stone + Clay + Sand + Natural Gas + Basic Chemicals + **Electricity** | Cement | UPGRADE to cement_gas_kiln with additional Basic Chemicals; higher comparable output, coefficients pending. |
| `cement_fuel_chemicals` — Chemically Assisted Liquid-Fuel Concrete | Stone + Clay + Sand + Fuel + Basic Chemicals + **Electricity** | Cement | UPGRADE to cement_fuel_kiln with additional Basic Chemicals; higher comparable output, coefficients pending. |
| `cement_electric_chemicals` — Chemically Assisted Electric Concrete | Stone + Clay + Sand + Basic Chemicals + **Electricity** | Cement | RESEARCH-GATED UPGRADE to cement_electric with additional Basic Chemicals; higher comparable output, coefficients pending. |

**Approved structure:** Four base energy routes, each with an additional Basic Chemicals variant: eight methods in total. Coal is the starting standard. Gas and liquid-fuel routes remain available alternatives subject to later plant/technology mapping. Both entirely electric routes require the relevant electric-kiln research. Changing the energy source is substitution, not an automatic input-count productivity ranking. Chemicals variants follow the existing higher-output rule at comparable capacity; profit depends on supply/prices.

**Candidate-ID consolidation:** Former `cement_mineral_blend` is merged into `cement_electric`; `cement_coal_blend` into `cement_coal_kiln`; `cement_chemical_additives` and `cement_composite` into `cement_electric_chemicals`. `cement_coal_chemicals`, `cement_gas_chemicals` and `cement_fuel_chemicals` explicitly represent the approved chemical variant of each fuel route. These are design identifiers, not implemented engine keys. Earlier eight-method concepts are preserved in the historical log, superseded by this current eight-method structure.

**Construction accounting:** Purchased Cement is concrete, including its mineral content. Do not charge its contained Stone/Sand again for the same concrete at a construction site. Additional Steel for reinforcement or materials for distinct structural elements remain separate possible construction needs; no new building recipe is approved here.

**Still pending:** exact input/output amounts, electricity/fuel intensities, workforce, building design, research identifiers, capacity, concrete-equivalent normalization and engine implementation. No new numerical values or compulsory Steel input introduced.

### 35. Cosmetics and Fragrances [CHAIN APPROVED; numeric balance pending]

**Base-EU5 comparison:** This modern consumer good has **no exact Vanilla equivalent**, although Vanilla `Incense`, `Saffron`, `Fruit`, `Olives`, `Beeswax`, `Dyes` and other trade goods can serve as upstream sources. Modern fragrance ingredients combine **natural extracts** and **synthetic aroma chemicals**, and the final cosmetic/perfume sector includes blending and packaging. [IFRA fragrance ingredients](https://ifrafragrance.org/about-fragrance/how-is-fragrance-made), [Paris Region cosmetic/perfumery value chain](https://en.institutparisregion.fr/fileadmin/NewEtudes/000pack3/Etude_2835/ChaineEN.pdf). The catalogue **already established exactly one** `Cosmetics and Fragrances` output good.

| Candidate method / concept | Inputs incl. mandatory Electricity | Output | Distinction / approval status |
| --- | --- | --- | --- |
| `cosmetics_olive` — Olive-Based Skincare | Olives + **Electricity** | Cosmetics and Fragrances | APPROVED BOTANICAL BASE: olive-derived oils and formulations, water/auxiliaries abstracted. |
| `cosmetics_beeswax` — Wax-Based Cosmetics | Beeswax + **Electricity** | Cosmetics and Fragrances | APPROVED BOTANICAL BASE: balms, creams and wax-based products. |
| `cosmetics_fruit` — Fruit-Based Cosmetics | Fruit + **Electricity** | Cosmetics and Fragrances | APPROVED ALTERNATIVE: fruit aromatic/extract cosmetics and fragrance components. |
| `cosmetics_incense` — Botanical Fragrances | Incense + **Electricity** | Cosmetics and Fragrances | APPROVED NATURAL PERFUMERY BASE: aromatic resins and botanicals abstracted in `Incense`. |
| `cosmetics_saffron` — Specialty Botanical Fragrance | Saffron + **Electricity** | Cosmetics and Fragrances | APPROVED NICHE: costly aromatic and colouring use; lower economic scale, no unique luxury good. |
| `cosmetics_synthetic` — Synthetic Cosmetics & Fragrances | Basic Chemicals + **Electricity** | Cosmetics and Fragrances | APPROVED CHEMICAL BASE: modern scents, emulsifiers and formulations; no special new intermediate. |
| `cosmetics_oil_palm` — Palm-Oil-Based Cosmetics | Oil Palm + **Electricity** | Cosmetics and Fragrances | APPROVED ALTERNATIVE: plant oils/fatty materials for soaps and skincare. |
| `cosmetics_sunflowers` — Sunflower Cosmetics | Sunflowers + **Electricity** | Cosmetics and Fragrances | APPROVED ALTERNATIVE: refined oils and emollient products. |
| `cosmetics_soybeans` — Soybean Cosmetics | Soybeans + **Electricity** | Cosmetics and Fragrances | APPROVED ALTERNATIVE: plant lipid ingredients. |
| `cosmetics_olive_wax` — Premium Olive/Wax Skincare | Olives + Beeswax + **Electricity** | Cosmetics and Fragrances | APPROVED UPGRADE: more output than olive or wax base at comparable factory capacity. |
| `cosmetics_mixed_fragrance` — Hybrid Natural/Synthetic Perfume | Incense + Basic Chemicals + **Electricity** | Cosmetics and Fragrances | APPROVED UPGRADE: additional natural/synthetic aromatic materials, higher output than Incense or chemicals only base. |
| `cosmetics_coloured` — Coloured Cosmetics | Basic Chemicals + Dyes + **Electricity** | Cosmetics and Fragrances | APPROVED UPGRADE: pigmented makeup; more output than chemicals base. |
| `cosmetics_glass_packaging` — Bottled Perfumes | Incense + Basic Chemicals + Glass + **Electricity** | Cosmetics and Fragrances | APPROVED HIGHER-INPUT UPGRADE over mixed fragrance method; Glass is packaging; no extra bottle good. |
| `cosmetics_plastic_packaging` — Packaged Synthetic Cosmetics | Basic Chemicals + Plastics + **Electricity** | Cosmetics and Fragrances | APPROVED UPGRADE: consumer packaging made with purchased Plastics, higher output than chemicals base. |
| `cosmetics_saffron_luxury` — Specialty Premium Formulation | Saffron + Beeswax + Glass + **Electricity** | Cosmetics and Fragrances | APPROVED NICHE UPGRADE: premium cosmetics/fragrance and packaging in one route; may be marginal with high Saffron prices. |

**Owner decision (2026-10-22):** All fifteen methods APPROVED, retaining every plant-oil alternative, Incense/Saffron specialties, synthetic chemistry, Dyes and Glass/Plastics packaging upgrades as **different methods of the same good**. Glass and Plastics packaging could raise the output of the same base cosmetic route under the global rule; these are not separate finished products. `Dyes` remain a real separate resource for colour cosmetics. `Olives`, `Oil Palm`, `Soybeans`, `Sunflowers` are individual eligible raw goods (no generic `Vegetable Oil` good), maintaining raw-goods demand variety. Not every perfume product must consume Glass and not every skincare product must consume Plastics. Specific commodity prices and demand can later balance the sector.

### Round 7 decision checkpoint [APPROVED 2026-10-22]

**Owner confirmation:** The full set of **43 production methods for goods 31–35** is accepted, including all optional variants: (31) separate N/P/K/PK/NPK Fertilizers; (32) industrial, nitrate, Plastics-enhanced and the specialised electronic Explosives methods; (33) Coal, Lumber, Basic Chemicals, Hydrogen and Graphite Silicon variants; (34) electric and fuel-fired Cement plus aggregate/concrete methods; (35) natural, synthetic and mixed Cosmetics and Fragrances, individual oil crops, Saffron, Dyes and packaging alternatives.

**Design preference explicitly reinforced:** The owner values having **many materially plausible alternative feedstocks and differentiated industrial methods** within one broad market good. Maintain meaningful method diversity for subsequent goods, including realistic substitutions, mixtures and technological upgrades. Do not split an output good merely to reflect grades/recipes or introduce inputs without physical/economic justification. Added inputs in comparable routes must increase output; profitability remains market-dependent.

**Still pending only:** Per-method input/output quantities, relative productivity, costs, buildings and technology gates, construction/demand assignment, and special licensing/compliance. The electronic Explosives and Graphite Silicon alternatives require careful non-duplicative input accounting and appropriate consumption coefficients. All current method IDs are candidate code names, not confirmed game scripts. Existing goods catalogue remains unchanged.

---

## Round 8 — Goods 36–42 (Final goods review, expanded on owner request)

> **Status: CHAIN APPROVED FOR ALL SEVEN GOODS 36–42 (owner confirmation 22 October 2026).** The final review combines goods **36–42** instead of the original five-good batching at the owner's request. **All 61 method concepts and material alternatives below are approved**, maintaining the deliberate raw-resource and technological variety of earlier rounds. Numeric input/output coefficients, building types, production technology, worker counts, energy consumption, technology unlock years, operating demand, and other balance details remain **PENDING**. Method IDs are proposed implementation keys rather than game-verified identifiers.

**Base-EU5 reference:** There are **no separately traded goods named Machinery, Electronic Components, Consumer Electronics, Batteries, Vehicles, Aircraft or Ammunition** in the referenced Base-EU5 goods list. Vanilla `Tools` is the nearest limited precursor of Machinery, not an equivalent machinery-capital category. Vanilla **Gunsmith / Guns Workshop** has `Iron Shot`, `Lead Shot` and other shot/barrel methods using Saltpeter/Lead/Iron, but outputs `Firearms`; **Cannon Maker / Cannon Workshop** also have historic shot methods. They are **NOT separate Ammunition goods**. Sources: [EU5 goods index](https://paradoxpedia.com/eu5/goods/), [Gunsmith methods, including Iron Shot and Lead Shot](https://eu5db.com/building/gun_smith), [Saltpeter connections to gun/cannon shot methods](https://eu5db.com/goods/saltpeter), [Vanilla Tools Guild](https://paradoxpedia.com/eu5/buildings/tools_guild/).

**Binding cross-chain principles:** Every normal industrial process includes **Electricity**, including all Round 8 methods. When *adding* materials to a comparable base method, output must increase enough to provide a potential productivity improvement, although actual profitability depends on costs and shortages. Completely different vehicle/aircraft classes and battery chemistries are **alternative recipes**, not automatically ranked just by the number of inputs; exact economic equivalence of one produced unit is an implementation/balance decision. Upstream components should not be charged again in final assembly: Copper, Silicon, Gold, Specialty Minerals, etc. can enter via `Electronic Components`; Lithium/Nickel/Graphite/Cobalt enter via `Batteries`; engine and motor components enter via `Machinery` unless there is a separately justified direct material requirement. Fuel and Hydrogen used to **operate** vehicles or aircraft are not automatically consumed merely to **build** one. `Tools`, `Machinery`, `Electronic Components`, `Consumer Electronics`, `Vehicles`, `Aircraft`, `Explosives` and `Ammunition` remain different goods.

| # | Produced good | Base-EU5 / Vanilla | EU5 Modern World Mod — approved production role |
| --- | --- | --- | --- |
| 36 | **Machinery** | No separately traded modern Machinery; historical Tools buildings are closest precursors, but not equivalents. | Industrial machines, motors, capital equipment from Steel/Tools/Aluminium/Rubber, and higher-output automation variants using Electronic Components. |
| 37 | **Electronic Components** | No good for modern chips and electrical equipment. | Copper-and-steel electrical products or Silicon/Copper electronics; specialty metals (Tin, Gold, Silver, Specialty Minerals) make further methods. |
| 38 | **Consumer Electronics** | No finished electronic consumer-device good. | Assembly from Electronic Components plus Plastics, Glass, Batteries, steel/aluminium casings; no mandatory extra raw Copper/Silicon from upstream component factories. |
| 39 | **Batteries** | No battery good. | Distinct lead-acid, alkaline, nickel, and lithium chemistries within one good; pack/BMS methods use Electronics and Aluminium where relevant. |
| 40 | **Vehicles** | No modern vehicle good. | Cars and commercial vehicles in **one** good, including combustion, hybrid and battery-electric routes via optional Batteries and Electronic Components. |
| 41 | **Aircraft** | No aircraft good. | One trade good for civilian and military powered aircraft as appropriate; alternative aluminium, composite, titanium and high-performance routes. Scope for drones and balancing of radically different airframes undecided. |
| 42 | **Ammunition** | Historic shot production is folded into Firearms/Cannons output, not its own good. | Independent military consumable from Metals + Explosives, higher-input technical and guided variants with Electronic Components, Tungsten or Machinery. |

### 36. Machinery [CHAIN APPROVED; numerical balance pending]

**Vanilla:** Historical Tools is an existing good with separate toolmaking buildings, but there is no modern distinct `Machinery` industrial capital/plant good. **Mod:** Machines and industrial equipment are an independent final/intermediate capital good from `Tools`. Engine/equipment content inside Machinery must not be duplicated when consumed by Vehicles/Aircraft, unless a final good genuinely buys additional components.

| Candidate modern method / ID | Input goods | Output | Purpose and relative productivity |
| --- | --- | --- | --- |
| `machinery_mechanical` — Basic Mechanical Machinery | Steel + Tools + **Electricity** | Machinery | BASE: mechanical machinery, pumps, basic engines and capital equipment. |
| `machinery_rubber` — Sealed/Heavy Duty Machinery | Steel + Tools + Rubber + **Electricity** | Machinery | UPGRADE: seals, belts, hose materials; higher output than matched mechanical base. |
| `machinery_aluminium` — Light/Precision Machinery | Steel + Tools + Aluminium + **Electricity** | Machinery | UPGRADE: weight-efficient parts and industrial casting; higher output than base where reasonable. |
| `machinery_automated` — Electronically Controlled Machinery | Steel + Tools + Electronic Components + **Electricity** | Machinery | UPGRADE: electrical/electronic control; higher output than mechanical base. |
| `machinery_electric_motor` — Electrified Machinery | Steel + Tools + Copper + Electronic Components + **Electricity** | Machinery | UPGRADE over automation with **additional Copper for actual motor windings** beyond purchased control electronics; not an automatic requirement on all methods. |
| `machinery_chemical` — Chemically Finished Equipment | Steel + Tools + Rubber + Basic Chemicals + **Electricity** | Machinery | SPECIALISED UPGRADE: coatings/process treatment; higher output than the `machinery_rubber` method. |
| `machinery_light_automated` — Automated Light Machinery | Steel + Tools + Aluminium + Electronic Components + **Electricity** | Machinery | HIGHER-INPUT UPGRADE vs corresponding aluminium/automation routes. |
| `machinery_titanium` — High-Performance Machinery | Steel + Tools + Titanium Minerals + Electronic Components + **Electricity** | Machinery | ADVANCED ALTERNATIVE: titanium-related specialist machinery; refining from ores abstracted as established in resource catalogue; tech and output balancing pending. |

**Limits / choices:** Machinery is **not Tools**, and does not have to require a self-input `Machinery → Machinery`. The only direct Copper method is for incremental motor copper above what's already in Electronic Components. Should all eight methods remain, including titanium specialists and direct motor copper? Precision/technology and numeric levels later.

### 37. Electronic Components [CHAIN APPROVED; numerical balance pending]

**Vanilla:** There is no trade good for modern semiconductors, integrated circuits and broad electrical equipment. **Modern catalogue requirement:** `Specialty Minerals` must be usable as a direct production-method input for `Electronic Components`, with its refining abstracted; this is already an established resource-application rule. `Silicon` is a separate upstream trade good, produced in Round 7; it must have genuine downstream use. `Copper` is important for conductors, while various precious and critical materials enable alternate production methods. Do not require every valuable raw input for every electronic product.

| Candidate modern method / ID | Input goods | Output | Purpose and relative productivity |
| --- | --- | --- | --- |
| `electronic_components_electrical` — Basic Electrical Apparatus | Copper + Steel + **Electricity** | Electronic Components | BASE ALTERNATIVE: wiring and electromechanical electrical equipment. |
| `electronic_components_silicon` — Standard Semiconductor Components | Silicon + Copper + **Electricity** | Electronic Components | BASE: chips and electronic component boards. |
| `electronic_components_solder` — Soldered Electronics | Silicon + Copper + Tin + **Electricity** | Electronic Components | UPGRADE vs silicon base: solder/material for electronic assembly. |
| `electronic_components_legacy_solder` — Legacy Soldering | Silicon + Copper + Tin + Lead + **Electricity** | Electronic Components | SPECIALISED 1993-compatible route, higher output than Tin version if economically supplied; lead restrictions/technology developments can later affect use. |
| `electronic_components_gold` — Gold-Contact Electronics | Silicon + Copper + Gold + **Electricity** | Electronic Components | PRECISION UPGRADE: gold contact/plating; higher output than silicon base. |
| `electronic_components_silver` — Silver-Contact Electronics | Silicon + Copper + Silver + **Electricity** | Electronic Components | MATERIAL ALTERNATIVE: silver-based conductors/contact elements; higher output than silicon base. |
| `electronic_components_specialty_minerals` — Specialty-Mineral Electronics | Silicon + Copper + Specialty Minerals + **Electricity** | Electronic Components | APPROVED MERGE 2026-10-23: combines the former specialty, rare-earth and combined high-end input routes. One Specialty Minerals requirement; no double charge or automatic double-input output bonus. Coefficients/technology pending. |
| `electronic_components_opto` — Optoelectronic Components | Silicon + Copper + Glass + **Electricity** | Electronic Components | UPGRADE: optical/sensor elements, where Glass is a genuine extra purchased input. |

**No double counting:** The Silicon/Copper/rare-metal costs of bought `Electronic Components` are **already reflected upstream** when assembling Consumer Electronics, Vehicles and Aircraft. Additional direct versions of these materials are justified only for separate genuine parts, not routinely on all final goods. The `Specialty Minerals` route is essential for realizing already-approved catalogue relevance. No new circuit-board/solder/chip categories. Numeric balance, late-1990s tech and environmental rules pending.

### 38. Consumer Electronics [CHAIN APPROVED; numerical balance pending]

**Vanilla:** No trade good or manufacturing buildings for contemporary finished electronics. **Modern:** TVs, radios, computers, home electronics, portable devices and similar finished consumer electronics are combined in one good. Different devices use different production methods of the same `Consumer Electronics` output.

| Candidate modern method / ID | Input goods | Output | Purpose and relative productivity |
| --- | --- | --- | --- |
| `consumer_electronics_basic` — Basic Consumer Devices | Electronic Components + Plastics + **Electricity** | Consumer Electronics | BASE: simple radios, calculators, entry consumer electrical devices. |
| `consumer_electronics_display` — Display Consumer Electronics | Electronic Components + Plastics + Glass + **Electricity** | Consumer Electronics | UPGRADE: televisions and equipment with significant displays, higher output than base. |
| `consumer_electronics_portable` — Portable Electronic Devices | Electronic Components + Plastics + Batteries + **Electricity** | Consumer Electronics | UPGRADE: battery-powered portable consumer devices, higher output than base. |
| `consumer_electronics_portable_display` — Portable Display Devices | Electronic Components + Plastics + Glass + Batteries + **Electricity** | Consumer Electronics | HIGHER-INPUT UPGRADE vs display and portable variants. |
| `consumer_electronics_metal_case` — Durable Metal-Cased Electronics | Electronic Components + Plastics + Steel + **Electricity** | Consumer Electronics | MATERIAL UPGRADE: durable housings, higher output than basic device route. |
| `consumer_electronics_aluminium` — Premium Light Electronics | Electronic Components + Plastics + Glass + Aluminium + **Electricity** | Consumer Electronics | SPECIALISED UPGRADE: premium/compact casings; higher output than display route. |
| `consumer_electronics_advanced_portable` — Advanced Portable Electronics | Electronic Components + Plastics + Glass + Batteries + Aluminium + **Electricity** | Consumer Electronics | HIGH-INPUT UPGRADE vs corresponding portable-display route; 1993+ diffusion/tech to balance. |

**Limits:** No direct **Silicon**, Copper, Gold or Specialty Minerals input merely for chip content—already bought in `Electronic Components`. Bought Batteries already contain Lithium/Lead/etc., so no second direct Lithium/Graphite input at device assembly. Device classes are not separate market goods. The more-input/higher-output principle is a modeling rule for **comparable manufacturing capacity**, not a statement that a laptop literally weighs more/exists in greater numbers than an equal-cost portable radio; unit normalization and prices remain balance decisions.

### 39. Batteries [CHAIN APPROVED; numerical balance pending]

**Vanilla:** No Batteries good. **Modern:** One Batteries category covers disposable and rechargeable cells as well as assembled modules/packs. Distinct chemistries vary inputs rather than becoming separate goods; do not require Lithium in lead-acid or alkaline technology, or Lead in lithium-ion technology.

| Candidate modern method / ID | Input goods | Output | Purpose and relative productivity |
| --- | --- | --- | --- |
| `batteries_lead_acid` — Lead-Acid Batteries | Lead + Basic Chemicals + **Electricity** | Batteries | CORE ALTERNATIVE: starter and backup batteries; chemically distinct from Lithium routes. |
| `batteries_sealed_lead` — Sealed Lead-Acid | Lead + Basic Chemicals + Plastics + **Electricity** | Batteries | UPGRADE compared with lead-acid base; polymer casing/sealed housing. |
| `batteries_alkaline` — Zinc/Manganese Alkaline | Zinc + Manganese + Basic Chemicals + **Electricity** | Batteries | ALTERNATIVE: ordinary disposable cells; no Lithium. |
| `batteries_nickel` — Nickel Rechargeables | Nickel + Basic Chemicals + **Electricity** | Batteries | ALTERNATIVE: nickel-based secondary batteries, additional chemical subtypes abstracted (e.g. cadmium not a traded good). |
| `batteries_nimh` — Nickel-Metal Hydride Batteries | Nickel + Specialty Minerals + Basic Chemicals + **Electricity** | Batteries | UPGRADE compared with nickel base; substantial role in pre-/early hybrid era. |
| `batteries_lithium_cobalt` — Lithium-Cobalt Batteries | Lithium + Cobalt + Graphite + Basic Chemicals + **Electricity** | Batteries | RECHARGEABLE ALTERNATIVE: cobalt-based lithium-ion cathode route, developed around 1991. |
| `batteries_lfp` — Lithium-Iron-Phosphate | Lithium + Iron + Phosphate + Graphite + Basic Chemicals + **Electricity** | Batteries | OPTIONAL LATER-TECH ALTERNATIVE: phosphate+iron-based lithium packs; commercial timing needs research; not assumed present across the 1993 economy. |
| `batteries_nmc` — Nickel-Manganese-Cobalt Lithium Batteries | Lithium + Nickel + Manganese + Cobalt + Graphite + Basic Chemicals + **Electricity** | Batteries | ADVANCED ALTERNATIVE: later commercial rollout; different inputs and higher output vs some lithium routes only after proper era tech balancing. |
| `batteries_lithium_pack` — Managed Lithium Battery Packs | Lithium + Cobalt + Graphite + Basic Chemicals + Electronic Components + Aluminium + **Electricity** | Batteries | PACK/UPSCALE UPGRADE: cell manufacture plus management electronics and housing; higher output than comparable Lithium-Cobalt core route. |
| `batteries_silicon_anode` — Advanced Silicon Anode Batteries | Lithium + Graphite + Silicon + Basic Chemicals + **Electricity** | Batteries | **FUTURE-TECH OPTION:** advanced silicon-enhanced cells; later unlock, not assumed standard in 1993. |

**Limits:** Chemical and materials differences should affect technology access, cost and suitability for downstream use. Some precursor chemistry is abstracted in Basic Chemicals. A battery *pack* can consume purchased Electronic Components for management, but a basic lead-acid or disposable cell does not. Battery output units are a broad market abstraction, not literally equal kWh for all chemistries; balancing capacities/price and 1993 availability will be necessary. **Question:** all ten methods, with LFP/NMC/silicon gated by historically appropriate tech?

### 40. Vehicles [CHAIN APPROVED; numerical balance pending]

**Vanilla:** No modern Vehicles good. **Modern catalogue already settled:** Cars and commercial vehicles remain **one** good, with propulsion/vehicle classes modeled via production methods. `Batteries`, `Machinery`, `Electronic Components`, and other downstream parts are independent tradable inputs. Fuel/Hydrogen may be used in **operation** rather than consumed simply to manufacture a vehicle.

| Candidate modern method / ID | Input goods | Output | Purpose and relative productivity |
| --- | --- | --- | --- |
| `vehicles_utility` — Basic Utility Vehicles | Steel + Machinery + Rubber + Glass + **Electricity** | Vehicles | SIMPLE BASE: utilitarian fleet/commercial vehicles. Engine and drivetrain represented in purchased Machinery. |
| `vehicles_mass_market` — Standard Passenger Vehicles | Steel + Machinery + Rubber + Glass + Plastics + **Electricity** | Vehicles | UPGRADE: plastics interior/body parts, higher output than utility base by global rule. |
| `vehicles_modern` — Electronic-Control Combustion Vehicles | Steel + Machinery + Rubber + Glass + Plastics + Electronic Components + **Electricity** | Vehicles | UPGRADE: onboard electronic control, higher output than mass-market method. |
| `vehicles_aluminium` — Lightweight Aluminium Vehicles | Aluminium + Machinery + Rubber + Glass + Plastics + Electronic Components + **Electricity** | Vehicles | ALTERNATIVE material substitution of Steel by Aluminium, not automatically a simple cumulative upgrade. |
| `vehicles_commercial` — Heavy Commercial Vehicles | Steel + Machinery + Rubber + Glass + Electronic Components + **Electricity** | Vehicles | ALTERNATIVE: trucks/buses, different input ratios and tech balance; compare with base only if same vehicle-equivalent capacity. |
| `vehicles_hybrid` — Hybrid Vehicles | Steel + Machinery + Rubber + Glass + Plastics + Electronic Components + Batteries + **Electricity** | Vehicles | ADVANCED UPGRADE over modern combustion route; Batteries is additional real bought good. Hybrid powertrain via Machinery. |
| `vehicles_electric` — Electric Vehicles | Aluminium + Machinery + Rubber + Glass + Plastics + Electronic Components + Batteries + **Electricity** | Vehicles | ALTERNATIVE battery-electric production; Steel↔Aluminium is material substitution, NOT a mandatory EV restriction. Optional Steel-based EV method may also be implemented. |
| `vehicles_electric_steel` — Steel-Body Electric Vehicles | Steel + Machinery + Rubber + Glass + Plastics + Electronic Components + Batteries + **Electricity** | Vehicles | ALTERNATIVE EV body route; same input categories as hybrid but distinct ratios and technology. |
| `vehicles_advanced_electric` — Advanced Mixed-Metal EV Assembly | Steel + Aluminium + Machinery + Rubber + Glass + Plastics + Electronic Components + Batteries + **Electricity** | Vehicles | HIGH-INPUT UPGRADE over comparable Steel or Aluminium EV route, economically viable only if extra material available. |

**Limits:** No extra direct Lithium, Nickel, Cobalt, Graphite (included in purchased Batteries) or Copper/Silicon (included in Electronic Components) unless another genuinely distinct assembly part is intentionally bought. Fuel is an **operational** consumption demand for combustion vehicles and must **not** be an automatic vehicle-factory input. Electric vehicles should later add Electricity demand during operation (not directly build-stage fuel); a single broad Vehicles good means propulsion-specific operating demands may require modifiers, technology or vehicle-fleet systems to avoid assuming every produced Vehicle burns Fuel. **Owner questions:** retain all combustion/hybrid/EV methods and both Steel/Aluminium EV body options? Distinguish vehicles of dramatically different sizes only through recipes/technology, not extra goods?

### 41. Aircraft [CHAIN APPROVED; numerical balance pending]

**Owner decision — purchased produced goods only / fungible Machinery [APPROVED 2026-10-23]:** The Aircraft Factory consumes **only produced catalogue goods**, never raw RGO goods directly. Machinery is one interchangeable market good: its upstream recipe, subtype, quality or manufacturer does not matter to the aircraft recipe. All Machinery-producing methods supply the same acceptable input. No aerospace-specific Machinery good, provenance condition or hidden component-quality requirement is introduced. Aircraft methods determine inputs and output of the same Aircraft good; their descriptive names do not create separately tracked aircraft types or combat effects.

**Approved material relocation:** Remove direct Titanium Minerals from `aircraft_titanium` and `aircraft_advanced_composite`, and direct Nickel/Chromium from `aircraft_jet_alloy`. Existing upstream methods retain those RGOs: Titanium Minerals in `machinery_titanium`; Nickel/Chromium in relevant Steel methods, with Steel feeding Machinery/Tools. These are alternative upstream routes, not mandatory provenance requirements. Do not charge those materials again in final aircraft assembly. No new raw-input recipe or quantitative coefficient is implied.

**Vanilla:** No aircraft trade good or aircraft manufacturing. **Modern catalogue / owner decision:** `Aircraft` is a separate good and **one approved shared output for civilian fixed-wing aircraft, helicopters, and military powered aircraft**, with aircraft type and materials differentiated through production methods. **Small unmanned drones are not automatically included** until a future scope/relative-unit decision; do not equate a small consumer drone to a transport aircraft.

| Candidate modern method / ID | Input goods | Output | Purpose and relative productivity |
| --- | --- | --- | --- |
| `aircraft_basic` — Light Aircraft/Airframe | Aluminium + Machinery + Rubber + Glass + **Electricity** | Aircraft | BASE ALTERNATIVE: general aviation and basic airframe/engine equipment. |
| `aircraft_avionics` — Modern Civilian Aircraft | Aluminium + Machinery + Rubber + Glass + Electronic Components + **Electricity** | Aircraft | UPGRADE: instrument/avionics integration, greater output than same-type simple route in game model. |
| `aircraft_steel_frame` — Steel/Aluminium Airframe | Aluminium + Steel + Machinery + Rubber + Glass + Electronic Components + **Electricity** | Aircraft | ALTERNATIVE structurally mixed aircraft; extra Steel supplies distinct frame elements, but vehicle-class unit normalization required. |
| `aircraft_composites` — Composite Airframe Aircraft | Aluminium + Machinery + Plastics + Rubber + Glass + Electronic Components + **Electricity** | Aircraft | UPGRADE over comparable avionics aircraft with purchased advanced polymer/composite material. |
| `aircraft_titanium` — Aircraft Assembly Variant | Aluminium + Machinery + Rubber + Glass + Electronic Components + **Electricity** | Aircraft | APPROVED 2026-10-23: direct Titanium Minerals removed; processed components purchased as ordinary Machinery. Same named inputs as avionics route; coefficient differentiation or later consolidation pending. No titanium provenance condition. |
| `aircraft_jet_alloy` — Jet Aircraft Assembly Variant | Aluminium + Machinery + Rubber + Glass + Electronic Components + **Electricity** | Aircraft | APPROVED 2026-10-23: direct Nickel and Chromium removed; upstream production provides purchased materials/components. All Machinery is interchangeable. Same named inputs as avionics route; coefficients or consolidation pending, no new automatic output bonus. |
| `aircraft_advanced_composite` — Advanced Composite Assembly Variant | Aluminium + Machinery + Plastics + Rubber + Glass + Electronic Components + **Electricity** | Aircraft | APPROVED 2026-10-23: direct Titanium Minerals removed; same named inputs as composites route. Upstream Machinery route unrestricted; numerical differentiation or later consolidation pending. |
| `aircraft_rotorcraft` — Helicopters/Rotorcraft | Aluminium + Steel + Machinery + Rubber + Glass + **Electricity** | Aircraft | ALTERNATIVE helicopter route; may optionally add Electronic Components in advanced rotorcraft method, with higher output per comparable capacity. |

**Limits:** Aerospace-grade materials and substantial purchased Machinery/Electronic Components already encapsulate many upstream metal/electronic costs. No mandatory direct Crude Oil or Fuel in factory assembly merely because finished aircraft use jet fuel. Fuel enters their **operation**. **Approved scope:** Civilian and military aircraft and helicopters share the **single Aircraft good**. Drones are **not automatically included** until their economic unit/balance is agreed. Precise aviation lifecycle, size/value normalization and new aerospace factories pending.

### 42. Ammunition [CHAIN APPROVED; numerical balance pending]

**Owner clarification — single market good and input/output-only methods [CONFIRMED 2026-10-22]:** There is **only one Ammunition good**. Every method in this section outputs that same market good. Method names such as conventional, electronic, rocket or guided are explanatory labels for input/output recipes, not separately traded ammunition types, quality grades or independently tracked products. Methods determine purchased input goods/amounts and the amount of the common Ammunition output; no special combat, guidance, accuracy, damage or unit-eligibility effect follows from the chosen manufacturing method. A unit buying Ammunition does not distinguish the upstream recipe. Any future such mechanic would require a separate owner decision. Numerical coefficients remain pending. Subsequent owner decision approved removal of Electronic Components from Explosives and retention in the existing Ammunition methods that use it; the single-good and input/output-only rule remains unchanged.



**Vanilla:** Historical `Iron Shot` and `Lead Shot` recipes at **Gunsmith / Guns Workshop** and equivalent **cannon-shot** methods use Iron/Lead/Saltpeter and output **Firearms/Cannons**; no separate good for Ammunition. The modern catalogue has already decided `Ammunition` must be distinct from Small Arms, Artillery and Explosives. Therefore these recipes are *historical examples only*, not methods that we copy verbatim. Source: [Gunsmith vanilla methods](https://eu5db.com/building/gun_smith), [EU5 Saltpeter in historic shots](https://eu5db.com/goods/saltpeter).

| Candidate modern method / ID | Input goods | Output | Purpose and relative productivity |
| --- | --- | --- | --- |
| `ammunition_lead_copper` — Standard Small-Arms Ammunition | Lead + Copper + Explosives + **Electricity** | Ammunition | BASE ALTERNATIVE: jacketed lead-core cartridges and propellant purchased as separate Explosives good. |
| `ammunition_steel_case` — Steel-Case Ammunition | Lead + Steel + Explosives + **Electricity** | Ammunition | MATERIAL ALTERNATIVE: steel cases versus copper/brass approximated by Copper input. |
| `ammunition_copper_solid` — Lead-Free Ammunition | Copper + Explosives + **Electricity** | Ammunition | MATERIAL ALTERNATIVE: solid copper/lead-free projectiles, different output/price. |
| `ammunition_artillery` — Conventional Artillery Shells | Steel + Explosives + **Electricity** | Ammunition | CORE ALTERNATIVE: shells for the independent Artillery weapons good; cartridges/rounds are consumables, not an Artillery assembly input. |
| `ammunition_tungsten` — Hard-Penetrator Ammunition | Steel + Tungsten + Explosives + **Electricity** | Ammunition | UPGRADE for specialised kinetic penetrators, higher output than matched steel shell method under global rule; may be high-cost. |
| `ammunition_guided_shell` — Precision-Guided Shells | Steel + Explosives + Electronic Components + **Electricity** | Ammunition | UPGRADE over conventional artillery; electronics are genuine purchased guidance components. |
| `ammunition_rocket` — Rocket Ammunition | Steel + Explosives + Machinery + **Electricity** | Ammunition | UPGRADE: larger rocket-propelled ordnance; Machinery stands for propulsion/precision-mechanical subassemblies rather than full rocket launch platform. |
| `ammunition_guided_missile` — Guided Missiles | Steel + Explosives + Machinery + Electronic Components + **Electricity** | Ammunition | HIGHER-INPUT UPGRADE over rocket and electronic-guided shell routes for comparable market-output capacity. |
| `ammunition_guided_copper` — Precision Copper-Component Rounds | Steel + Copper + Explosives + Electronic Components + **Electricity** | Ammunition | SPECIALISED UPGRADE: additional conductive/mechanical Copper **only if beyond the purchased Electronic Components**; verify realistic direct Copper demand at balancing. |

**Boundaries:** Explosives is a separately purchased industrial military raw/intermediate good; do not also charge upstream Saltpeter/Basic Chemicals without an additional genuine material need. `Ammunition` does not itself represent guns, cannons, aircraft, armoured vehicles or launch systems: those are Small Arms, Artillery, Aircraft or Vehicles. Once built, those equipment goods **consume Ammunition through military use**, not through mandatory equipment manufacturing. Ammunition method names describe high-level resource categories only, not real-world chemical formulations, propellant compositions or assembly procedures. Relative output rates and guided-weapon equivalence will need later balance.

### Round 8 decision checkpoint [APPROVED 2026-10-22]

**Owner decision:** All **seven goods 36–42 and all 61 documented method concepts** are **APPROVED** without requested deletions. This completes the design-level review of the entire **42 / 42 produced goods** catalogue, while keeping the diverse resource options and specialized upgrades established throughout earlier rounds.

**Specific binding scope:** (36) Machinery remains distinct from Tools, including the copper-motor and titanium routes. (37) Electronic Components retain specialized metal and Specialty Minerals variants. (38) Consumer Electronics may buy batteries and finished materials without buying upstream chip/metal ingredients again. (39) All ten battery types are conceptually accepted, subject to historically plausible technology years. (40) Vehicles includes both cars and commercial vehicles; internal-combustion, hybrid and electric variants remain production methods; **Fuel is consumed in operation, not in vehicle assembly**. (41) **Civilian aircraft, military aircraft and helicopters share the one Aircraft good**; very small drones are **not automatically included** and may be separately reconsidered. (42) Ammunition includes small-arms rounds, shells, rockets and guided missiles; Explosives is a distinct upstream good and must not be double-counted.

**Still pending for every round:** Specific per-method inputs/outputs and Electricity coefficients, profitable cost and yield balancing, capacity and building tiers, technology gating, market demand, transport and emissions, implementation script keys and actual engine constraints. An approval at the concept level does not claim the recipes are already scripted, tested or physically interchangeable unit-for-unit.

**Next phase:** audit method-to-method input/output links, detect circular dependencies/double counting and identify technology-era and building assignments before numeric balance and EU5 script implementation.

---

## Implementation schema for Codex (this round only)

These tables list **method identities and input categories**, not game-ready scripts. When implementing in EU5, Codex should map names to the actual mod's goods and `production_method` keys and follow the installed game version's script conventions. The proposed IDs are *candidate names*, not verified EU5 engine-defined identifiers. Each method needs eventual per-building numeric input coefficients, output value, building tier, workforce, efficiency and available technology; **all such values remain PENDING**. The global Electricity input must be applied consistently when converting these candidate methods into game script, not just inserted in explanatory prose. Potential risk: all raw-input extraction and electricity-generation chains must be considered together to avoid impossible starting supply or market-lock problems. The attached Vanilla sources are references, not substitutes for checking the installed game's actual script files.

## Round register

| Round | Goods (catalogue order) | Status |
| --- | --- | --- |
| 1 | 1–5: Beer, Books, Artillery, Cloth, Fine Cloth | CHAIN APPROVED; method coefficients pending |
| 2 | 6–10: Small Arms, Furniture, Glass, Jewelry, Leather | CHAIN APPROVED; numerical balance pending |
| 3 | 11–15: Liquor, Masonry, Naval Supplies, Paper, Porcelain | CHAIN APPROVED; exact coefficients, maritime demand and implementation details pending |
| 4 | 16–20: Ceramics, Slaves, Steel, Bitumen, Tools | CHAIN / SPECIAL-GOOD CONCEPT APPROVED; numeric/implementation details pending |
| 5 | 21–25: Aluminium, Rubber, Electricity, Fuel, Nuclear Fuel (Brennstäbe) | CHAIN APPROVED; numeric/technical balancing pending |
| 6 | 26–30: Hydrogen, Lubricants, Plastics, Synthetic Fibers, Basic Chemicals | CHAIN APPROVED; numerical/technical details pending |
| 7 | 31–35: Fertilizers, Explosives, Silicon, Cement, Cosmetics and Fragrances | CHAIN APPROVED; numerical/implementation details pending |
| 8 | 36–42: Machinery, Electronic Components, Consumer Electronics, Batteries, Vehicles, Aircraft, Ammunition | CHAIN APPROVED — 42/42 goods reviewed; coefficients and implementation pending |
| 9 | 41–42: Aircraft, Ammunition | MERGED INTO ROUND 8 at owner request |


## Decision log

- **2026-10-22:** Created working document from the current goods catalogue and economy foundations. Round 1 chains recorded as non-binding proposals. No new recipes approved yet.
- **2026-10-22:** Updated mandatory review format: every chain is shown side-by-side with its verified Base-EU5/Vanilla equivalent; added Vanilla sources and production-method alternatives for goods 1–5. No proposals were approved or rewritten as final decisions.
- **2026-10-22:** Owner confirmed Beer must always consume Electricity; Natural Gas is not an intrinsic brewing requirement. Books, Artillery, Cloth, Fine Cloth accepted as discussed; baseline chain design approved. Owner then confirmed compulsory Electricity for **all** production methods across the mod, with electricity generation to avoid a self-dependency deadlock. Modern Artillery uses Steel + Machinery + Electricity; Copper, Tin and Iron are not separately added to final assembly, but are represented upstream. Added detailed candidate production-method tables for goods 1–5. No numeric recipe coefficients or optional package/self-propelled variants have been independently approved.

- **2026-10-22:** Round 2 proposals for goods 6–10 added with Base-EU5 comparisons, detailed candidate methods, existing-Goods-only inputs and unapproved status. All modern variants include compulsory Electricity. No round 2 choices or recipe quantities approved yet.

- **2026-10-22:** Owner approved a global **additional-input → higher-output** rule, with actual profitability dependent on supply and prices. Approved all proposed production-method concepts for Goods 7–10. Approved Small Arms standard and Electronic Components methods, **rejected Plastics** for Small Arms, and held the optional wooden-stock / Lumber route pending owner clarification. Numeric method input and output amounts remain unset.

- **2026-10-22:** Round 2 closed: primitive Small Arms made from Steel + Lumber + Electricity, no Machinery, with very low output, as explicitly approved by the owner. Round 3 (Liquor, Masonry, Naval Supplies, Paper, Porcelain) added as detailed unapproved production-method proposals with verified Vanilla comparison, respecting global Electricity and enhanced-output rules. Shipbuilding's previously agreed direct-material rule retained; modern Naval Supplies role awaiting confirmation.

- **2026-10-22:** Owner explicitly approved all Round 3 goods **11–15** (Liquor, Masonry, Naval Supplies, Paper, Porcelain) and their discussed alternative production methods, including specialised variants. Naval Supplies role as modern ship/port supply and maintenance consumables is settled; direct hull/shipbuilding-material accounting and merchant shipping via transport costs remain unchanged. Electricity remains compulsory and comparable additional-input methods must yield more output. Method numbers, buildings, technology and detailed consumption/demand remain pending.

- **2026-10-22:** Round 4 (Ceramics, Slaves, Steel, Bitumen, Tools) added as detailed proposals with explicit Vanilla comparisons and method variants. Slaves retain unresolved status as a special population/legal mechanic rather than an ordinary factory recipe. Mod values and decisions remain unapproved until owner review.

- **2026-10-22:** Owner explicitly approved all five Round 4 goods (16–20). Ceramics, Steel, Bitumen and Tools gain all discussed alternative material production methods, subject to later numeric balancing. **Slaves is deliberately retained as a distinct Vanilla-style special traded good** to represent modern forced labour and population movement; it is not a physical manufacturing recipe or ordinary Electricity-consuming output. Modern illegality, enforcement, POP and labour implementation details remain pending.

- **2026-10-22:** Added Round 5 detailed **proposals only** for goods 21–25: Aluminium, Rubber, Electricity, Fuel and Nuclear Fuel (Brennstäbe). All five goods have no direct Vanilla EU5 production method; this comparison is documented explicitly. Existing catalogue base chains retained. Electricity generation is exempt from compulsory self-consumption to avoid deadlock. All method coefficients, optional inputs, new generation types and full fuel-supply choices pending owner review.

- **2026-10-22:** The owner approved **all five Round 5 goods 21–25** and their presented alternative production/generation method concepts. Aluminium permits optional Coal/carbon-anode variants; Rubber retains Natural Rubber and Crude Oil synthesis, with Sulfur/Basic Chemicals upgrades (Specialty Ores catalyst subject to plausibility testing; no Gas→Rubber route newly authorized); Electricity retains all proposed fuel-fired/renewable/geothermal/hydrogen/biomass sources; Fuel includes petroleum, four oil crops, Maize/Sugar and GTL/CTL; Nuclear Fuel retains uranium conversion/fluoride/chemical alternatives. All numbers, building/tech details, grid systems, and technical feasibility checks remain PENDING.

- **2026-10-22:** Round 6 (26–30) added with full Vanilla-good status and detailed alternative method proposals for Hydrogen, Lubricants, Plastics, Synthetic Fibers and Basic Chemicals. **None of the new Round 6 method recipes approved yet.** All variants use Electricity; higher additional-input method output and no chemical-bootstrap/self-loop requirements retained. Four oil crops examined for Lubricants and Plastics; downstream textile/material uses retained. Numeric coefficients and era/technical limits not set.

- **2026-10-22:** Owner explicitly approved **all five Round 6 goods (26–30)** and all **50 discussed production method concepts**. Hydrogen, Lubricants, Plastics, Synthetic Fibers, and Basic Chemicals retain their raw-input alternatives and optional higher-output upgrades. No numeric balancing or final implementation details are approved. For future conversations, continue the concise Rounds 1–5 presentation style (Base-EU5 alongside mod chains, clear method tables and short decision points; expand only on request).

- **2026-10-22:** Round 7 goods 31–35 added as **PROPOSED** alternatives with Vanilla comparison and individual production-method tables. Industrial Electricity requirement and higher-output rule retained. Fertilizers N/P/K/NPK, Explosives separated from Ammunition, Silicon carbon reduction/refining, Cement including concrete and Cosmetics/Fragrances alternatives recorded. No numeric balancing or Round 7 approvals.

- **2026-10-22:** The owner approved **all Round 7 goods 31–35 and all 43 method concepts**, including optional electronic-input Explosives, Graphite-aided Silicon, all Cement process energies and varied agricultural/botanical, petrochemical and mixed production methods. The owner explicitly welcomed the material and process variety; maintain this breadth when it is economically/technically plausible, as alternatives and higher-output comparable upgrades. Numeric coefficients, specialist consumption validation, licensing, building/tech implementation remain pending.

- **2026-10-22:** Owner explicitly requested folding last two goods **Aircraft (41)** and **Ammunition (42)** into Round 8 (originally 36–40), now seven goods 36–42 in one final design review. Added detailed **proposals only** for Machinery, Electronic Components, Consumer Electronics, Batteries, Vehicles, Aircraft and Ammunition with actual Base-EU5 comparisons and method variations. Kept all Electricity and more-input/higher-output rules, material accounting, separation of Explosives from Ammunition, battery technology-era constraints and no aircraft-operation Fuel in construction. Detailed methods await approval and balancing.

- **2026-10-22:** Owner approved **all seven goods 36–42 and all 61 Round 8 production-method concepts** (Machinery, Electronic Components, Consumer Electronics, Batteries, Vehicles, Aircraft and Ammunition) without changes. The entire **42-of-42 produced goods** catalogue is now **CHAIN APPROVED**. Aircraft combines civilian/military fixed-wing and helicopters; drones not automatically included. Existing principles of Electricity inputs, useful production-method variation, non-duplication of purchased intermediates and realistic technology gates remain binding. Numeric balance, factory/tech implementation and engine testing are still pending.

- **2026-10-22 — Gesamtaudit:** Owner defined Electricity supply per trade zone/market, power plants in every starting country and 90-day starting reserves of the actual generation inputs in every market. Owner selected coal-fired kiln → researched electric-kiln progression, replacing Coal as process heat. Agriculture's blanket Electricity input was questioned and remains UNDER REVIEW pending the requested justification. Added a precedence section; no new input/output coefficients, country placements, automatic stock replenishment or agriculture exemption approved.


- **2026-10-22 — Furnace scope clarification:** Owner explicitly included Steel furnaces in the coal-to-researched-electric furnace progression, beyond Cement and Ceramics. Added a precedence clarification for steel_coal / steel_electric_basic and retained the unresolved distinction between ore reduction and furnace heating. No new goods or coefficients approved.


- **2026-10-22 — RGO / Electricity scope [APPROVED]:** Owner confirmed field-crop RGOs require no Electricity and restricted direct Electricity inputs to justified non-RGO production. Replaced agriculture UNDER REVIEW with the approved scope and marked the former universal rule superseded. No automatic Fuel replacement, industrial-input purge or numerical coefficients approved. The old universal fuel-RGO/electricity startup deadlock is no longer a current assumption.


- **2026-10-22 — RGO operating costs [APPROVED]:** Owner clarified all RGOs use personnel only and consume no operating market goods. This excludes even formerly proposed RGO Fuel, Fertilizers and mining consumables; separate non-RGO production remains eligible for justified inputs. Flagged the resulting Fertilizers demand gap for reassessment. Vanilla equivalence remains unverified against installed scripts; no new wage mechanics or expansion costs set.


- **2026-10-22 — Iron / Steel structure [CONFIRMED]:** Owner reaffirmed Iron is an RGO output and Steel is manufactured in Steel buildings using Iron plus the selected method's other inputs, following the familiar Base-EU5 structural model. No separate refining good or new structural approval needed; the prior assistant framing overstated that question. Detailed method checks remain within the agreed production building.


- **2026-10-22 — Ammunition single-good clarification [CONFIRMED]:** Owner emphasized that Munition/Ammunition is the sole ammunition market good; production methods determine only inputs and output. Conventional/electronic/guided labels do not create separate goods or method-specific combat effects. No recipe coefficients or change to the Explosives electronics method approved in this clarification.


- **2026-10-22 — Explosives electronics correction [APPROVED]:** Owner approved removing Electronic Components from Explosives while retaining it in Ammunition. Corrected explosives_advanced_military and the current Explosives boundary paragraph; preserved method identity and earlier decision history. No new good, replacement input, ammunition-specific effect or numerical output bonus introduced.


- **2026-10-23 — Aircraft final assembly / Machinery fungibility [APPROVED]:** Owner accepted produced-goods-only Aircraft Factory inputs and explicitly confirmed Machinery is Machinery regardless of subtype or origin. Removed direct Titanium Minerals, Nickel and Chromium from the affected Aircraft methods. Existing upstream Steel/Machinery alternatives retain resource uses; no provenance lock, new good, method deletion or numerical output bonus introduced. Several retained candidate IDs now share input categories; coefficient review or consolidation remains pending.


- **2026-10-23 — Fertilizers demand and universal Explosives input [APPROVED]:** Owner reaffirmed personnel-only RGOs and explicitly distinguished non-RGO buildings producing the same good, which may consume inputs including Fertilizers when appropriate. Added Fertilizers to all five Explosives recipes while retaining their other inputs and the exclusion of Electronic Components. Conceptual demand gap assigned; quantities and specific agricultural buildings remain pending. Independent Fertilizers routes prevent a new mandatory Explosives/Fertilizers cycle.


- **2026-10-23 — Construction goods scope [APPROVED]:** Owner clarified Cement means concrete, Bitumen means asphalt and Masonry means finished bricks/other building blocks. Added current scope notes and a precedence rule; existing market keys preserved. Aggregate/binder production and concrete-using Masonry variants require targeted recipe follow-up. No new goods, automatic input additions or numerical coefficients approved.


- **2026-10-23 — Asphalt recipes [APPROVED]:** Owner approved the six-method revision: Stone-, Sand-, mixed-aggregate, chemical, Rubber and Plastics routes. Merged bitumen_refining into bitumen_stone_asphalt and added Stone to bitumen_chemicals. Every route outputs the single Bitumen/asphalt good. Existing additional-input output rule retained; all quantities and actual scripts pending. No other good's recipe changed by this approval.


- **2026-10-23 — Concrete methods [APPROVED]:** Owner approved four integrated Stone + Clay + Sand concrete routes (Coal, Natural Gas, Fuel, and researched electric heat), each with a Basic Chemicals upgrade: eight methods total. Coal is start standard; fuel substitution and chemical throughput improvements are distinguished. Consolidated overlapping prior candidate IDs, retained one Cement/concrete output and no new goods. Numeric balance and implementation pending.


- **2026-10-23 — Masonry recipes [APPROVED]:** Owner approved four methods: Stone + Electricity; Clay + Coal + Electricity; researched Clay + Electricity; Cement + Electricity. Replaced masonry_stone_cement / masonry_clay_cement with masonry_concrete_blocks and added masonry_clay_coal; all output the same Masonry good. Preserved no-double-accounting and energy-substitution rules. Numeric coefficients, exact buildings and scripts pending.


- **2026-10-23 — Naval Supplies consumers [APPROVED]:** Owner requested preserving Base-EU5 demand rather than redesigning it. Public game-data reference confirms ship construction/maintenance and existing maritime building maintenance consumers. Recorded this baseline and sources, kept modern production recipes and direct hull/engine material accounting, and left numeric balance/building-unit mapping pending. No new demand categories or obsolete Tar good introduced.



- **2026-10-23 — Specialty Minerals merge [APPROVED]:** Owner merged Rare Earth Elements and Specialty Ores into one raw good, Specialty Minerals / Spezialminerale. Updated every current recipe and reference; merged three now-identical electronics routes into electronic_components_specialty_minerals, with old candidate IDs retained only as migration aliases. Batteries and optional Rubber use the unified input. Catalogue now 77 raw + 42 produced = 119. No new good, double ingredient, numeric coefficient, duplicated deposit or automatic output bonus introduced.
