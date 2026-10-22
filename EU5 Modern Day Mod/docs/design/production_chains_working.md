# Production Chains — Working Decisions

**Project:** EU5 Modern World Mod  
**Campaign start:** 1 January 1993  
**Created:** 22 October 2026  
**Status:** Working document. New proposals must be explicitly approved before being incorporated into the authoritative design documentation.

## Purpose and source of authority

This working document records discussions on individual production chains for the 42 produced, intermediate, and final goods catalogued in [Goods and Ressources](<Goods and Ressources.md>). The authoritative catalogue, goods definitions, and previously approved design principles remain in that file. General economic flows are governed by [EU5 Modern World Mod – Economic System Foundations](<EU5 Modern World Mod – Economic System Foundations.md>).

**Workflow:** Discuss at most five goods per review round. Record proposed chains as `PROPOSED` until the project owner approves or amends them; then change to `APPROVED`. Once a round is agreed, transfer the finalized decisions into the appropriate design documentation using Codex/VS Code. Do not silently elevate suggestions into locked rules.

**Already established:** Use only catalogue goods as market-traded production inputs/outputs unless a new good is explicitly approved. Different materials, recipes, qualities, energy requirements, efficiencies, and technologies should wherever practical be represented by production methods, not new goods. Additional processing stages are created only when they have independent economic or strategic importance. Labour, water, logistics, land, production equipment capacity, and non-catalogue auxiliary inputs need not automatically become traded goods. No numeric inputs, output quantities or building assignments have yet been approved for the proposals below.

## Round 1 — Goods 1–5

> **State of this round: PROPOSED — awaiting owner decisions.** The goods and their descriptions are already approved in the catalogue, but the following recipe suggestions are not yet approved.

### 1. Beer — PROPOSED

**Catalogue role (established):** A single consumer good for households and hospitality; differences in style and quality are expressed through production methods.

- **Proposed basic route:** Sturdy Grains → Beer, with Electricity or Natural Gas as an industrial energy input if applicable to the selected method.
- **Proposed material alternatives:** Wheat, Maize or Rice can replace or supplement Sturdy Grains in suitable brewing production methods. Sugar may be used in some variants.
- **Abstracted processes:** Brewing water, yeast, hops, fermentation and routine bottling/packaging do not automatically become separate market goods; packaging material consumption (e.g. Glass or Aluminium) is an optional future design choice.
- **Open decision:** Which grain alternatives should be allowed, whether energy and packaging are explicit traded inputs, and whether all methods use the same final good.

### 2. Books — PROPOSED

**Catalogue role (established):** Printed/finished good for education, information and household consumption, separate from Paper.

- **Proposed basic route:** Paper + Dyes → Books, with Electricity for modern print methods where needed.
- **Proposed production methods:** Conventional and industrial printing vary costs, labour, efficiency and optional material usage; all produce Books.
- **Abstracted processes:** Binding glue, printing machinery depreciation and distribution are not separate goods by default. Whether printing machinery requires Machinery as an ongoing consumed input is undecided.
- **Open decision:** Whether Dyes and Electricity are mandatory physical goods for all printing methods, or whether only Paper is essential and other costs are abstracted.

### 3. Artillery — PROPOSED

**Catalogue role (established):** A distinct military equipment good; Ammunition, Explosives and Small Arms are separate goods.

- **Proposed basic route:** Steel + Machinery → Artillery.
- **Proposed modern route:** Steel + Machinery + Electronic Components → Artillery, representing fire-control and advanced systems; alternatives may include Aluminium and other suitable established materials.
- **Important separation:** Ammunition and Explosives are not automatically consumed in manufacturing each gun or artillery system; operational ammunition consumption is a separate use case.
- **Open decision:** Whether Machinery represents a consumed material input or only industrial production capacity; which electronic/metal substitutions are allowed, and how advanced systems differ.

### 4. Cloth — PROPOSED

**Catalogue role (established):** Intermediate textile good for clothing and technical textiles; alternative material inputs through production methods.

- **Proposed basic routes:** Cotton → Cloth; Wool → Cloth; Fiber Crops → Cloth.
- **Proposed additional routes:** Silk → Cloth; Synthetic Fibers → Cloth, with suitable energy and process requirements.
- **Proposed method principle:** Spinning and weaving are normally internal processing steps, not separate trade goods. Each route produces the same Cloth good.
- **Open decision:** Which fibers should be valid direct alternatives and whether methods can blend multiple natural/synthetic inputs.

### 5. Fine Cloth — PROPOSED

**Catalogue role (established):** Separate textile good alongside Cloth; quality/material alternatives use production methods.

- **Proposed finishing route:** Cloth + Dyes → Fine Cloth, optionally with Electricity depending on the method.
- **Proposed specialist routes:** Silk and other high-grade textile feedstocks may be processed directly into Fine Cloth under dedicated methods, avoiding a compulsory Cloth intermediate; Synthetic Fibers may also participate in suitable premium fabric production.
- **Open decision:** Should every Fine Cloth route consume ordinary Cloth first, or are direct raw-fiber-to-Fine-Cloth routes allowed? Is Dyes always required?

## Round register

| Round | Goods (catalogue order) | Status |
| --- | --- | --- |
| 1 | 1–5: Beer, Books, Artillery, Cloth, Fine Cloth | PROPOSED |
| 2 | 6–10: Small Arms, Furniture, Glass, Jewelry, Leather | NOT STARTED |
| 3 | 11–15: Liquor, Masonry, Naval Supplies, Paper, Porcelain | NOT STARTED |
| 4 | 16–20: Ceramics, Slaves, Steel, Bitumen, Tools | NOT STARTED |
| 5 | 21–25: Aluminium, Rubber, Electricity, Fuel, Nuclear Fuel (Brennstäbe) | NOT STARTED |
| 6 | 26–30: Hydrogen, Lubricants, Plastics, Synthetic Fibers, Basic Chemicals | NOT STARTED |
| 7 | 31–35: Fertilizers, Explosives, Silicon, Cement, Cosmetics and Fragrances | NOT STARTED |
| 8 | 36–40: Machinery, Electronic Components, Consumer Electronics, Batteries, Vehicles | NOT STARTED |
| 9 | 41–42: Aircraft, Ammunition | NOT STARTED |

## Decision log

- **2026-10-22:** Created working document from the current goods catalogue and economy foundations. Round 1 chains recorded as non-binding proposals. No new recipes approved yet.
