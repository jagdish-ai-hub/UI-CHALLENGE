# Gaming, hobby, creator and event-driven tool/calculator opportunities (2024-2026)

Method note: research was capped at roughly 20 tool calls (web search + page fetches). No paid keyword database (Ahrefs/Semrush), Google Trends, or Similarweb numbers were reachable, so NO search-volume figures are given anywhere below. "Candidate keywords" are phrases taken from page titles/queries seen in results and must be validated with a keyword tool before building. Reddit pages were not directly reachable; demand evidence is therefore indirect (the number of competing tools, forum/spreadsheet workarounds, official-rule changes). The all3dp.com page returned HTTP 403, so its content is known only via search snippets.

## 1. Gaming: which games/communities have constantly-searched tools, and are the incumbents weak or outdated?

### Takeaway
Gacha pity/pull calculators, Roblox "value/mutation" calculators and build planners are all crowded with small fan sites, GitHub-hosted pages and AI-generated clones, but the sampled incumbents show real accuracy, depth and freshness gaps (thin coverage of newer games, unsourced claims, version drift). The best-served games (Path of Exile, Last Epoch, Palworld) already have active dedicated tools; the gap is mostly in newer/second-tier games and in per-version accuracy.

### Cited Findings
- MiniWebTool's Gacha Pity Calculator covers Genshin, Honkai: Star Rail, Wuthering Waves and Zenless Zone Zero. It uses 0.6%/74/90 for Genshin and HSR character banners, and 0.8%/66/80 for HSR Light Cone, WuWa and (listed one line each) ZZZ at 0.6%/74/90. Features: 50/50 vs guaranteed toggle, C0-C6 planning, curves, embeddable widget, developer API, 3 free uses/day without sign-up. Weaknesses on the page itself: FAQ text admits the 50/50 is modeled as a pure coin flip ignoring Capturing Radiance (~55%), "within a fraction of a percent" accuracy claim has no source, WuWa and ZZZ get only one rate line (no banner split/50-50 detail), page shows an ad-blocker wall with paid upgrade. — [MiniWebTool](https://www.miniwebtool.com/gacha-pity-calculator/)
- A search summary of the same MiniWebTool page claimed HSR has "80 hard pity", but the fetched page shows HSR character banner at 90 and only the Light Cone banner at 80; other guides list 90. Shows how easy it is for sources/tools to be wrong or inconsistent on HSR pity. — [MiniWebTool](https://www.miniwebtool.com/gacha-pity-calculator/); [PC Invasion pity guide result](https://pcinvasion.com/?p=380310)
- Other gacha calculators ranking for the same queries: West-Games HSR Pity Calculator, Hakaru's gacha guide/calculator, a GitHub open-source gacha pull calculator whose disclaimer assumes a flat 7% rate-increase for Genshin/HSR/ZZZ banners, and a community tool list (Warp Tracker, Fribbels Star Rail Optimizer, HotGames.GG, GachaHaven, Warp Calculator). — [West-Games](https://west-games.com/?p=30719); [Hakaru](https://hakaru.io/guides/gacha-probability-calculator-guide); [GitHub gacha-game-pull-calculator](https://awesome.ecosyste.ms/projects/github.com%2Fsakan811%2Fgacha-game-pull-calculator); [Sportsdunia HSR pity tools](https://www.sportsdunia.com/gaming/honkai-star-rail-best-pity-calculators)
- Wuthering Waves damage/DPS calculators are served by thin generic pages (west-games.com, everycalculators.com); ZZZ search returned nothing relevant. — [West-Games WuWa damage calc](https://west-games.com/wuthering-waves-damage-calculator/); [EveryCalculators WuWa](https://everycalculators.com/wuwa-dps-calculator.html)
- Roblox "Grow a Garden" has a swarm of calculators: github.io pages, Product Hunt/IndieHackers/Peerlist listings (many near-duplicates numbered "grow-a-garden-calculator-5/16/17/19..."), plus content-site versions (Gamezebo, Game.Guide, itemku, avergames, bloxodes). A sequel ("Grow a Garden 2") already has its own calculators. Pages say values are "community estimates" and shift with updates; the mutation formula cited is 1 + sum of mutation values - number of mutations (e.g. Astral 365x + Cosmic 240x = 604x). — [Gamezebo](https://www.gamezebo.com/walkthroughs/grow-a-garden-calculator/); [growagarden-calculator.github.io](https://growagarden-calculator.github.io); [Product Hunt listing](https://www.producthunt.com/products/grow-a-garden-calculator-17/reviews); [bloxodes GaG2](https://bloxodes.com/tools/grow-a-garden-2-crop-mutation-calculator); [avergames](https://avergames.com/games/grow-a-garden/mutation-calculator/)
- Palworld already has a maintained companion site with 7 calculators (capture chance, damage, work speed, stat planner, breeding pathfinder, breeding simulator, workforce planner), "Last updated 2026-05-12", with a privacy & affiliate disclosure; it self-describes tools as "decision helpers, not exact probability simulators" and its damage calculator has error from passive interactions/crit variance. — [Palworld Companion](https://palworldcompanion.com/calculators)
- A 2026 roundup of 22 game build planners lists Path of Building (PoE 1/2), Last Epoch Building/Planner/Tools, D4Planner, Genshin Optimizer, MH Wilds (AtlasForge, "no skill tree planner"), Elden Ring Build Planner ("stats-focused; no equipment or loadouts"), Dark & Darker, Enshrouded, Destiny 2 planners. Page notes vendors can pay for top positions, so rankings are not neutral. — [iTechGuides](https://www.itechguides.com/best/game-build-planners/)
- Last Epoch players use a community theorycrafting spreadsheet (forum post links a Reddit thread "Spreadsheet for theory-crafting items") despite several planner sites existing. — [Last Epoch forum](https://forum.lastepoch.com/t/tool-spreadsheet-for-theory-crafting-items/14465)
- No dedicated Monopoly GO dice calculator found; only generic dice-probability calculators (Omni, Hakaru, GigaCalculator) and a Prima Games "6-7-8 method" article. No relevant results for Pokemon TCG Pocket pull-rate or Marvel Rivals rank tools in this search (absence of results is not proof of absence). — [Prima Games](https://primagames.com/tips/what-is-the-6-7-8-method-in-monopoly-go); [Omni two-dice](https://omnicalculator.com/statistics/two-dice-probability)

### Inferences
- The gacha-calculator SERP is fragmented between generic "miniweb" sites and game-hub sites; accuracy errors (50/50 vs Capturing Radiance, per-banner rules for WuWa/ZZZ) are the opening for a per-game, version-pinned tool with a documented methodology and a visible "last verified for version X.Y" stamp.
- Roblox value calculators are extremely commoditized (duplicate launches daily); entry is easy but defensibility is near zero and the game's lifecycle (sequels, rotations) makes traffic volatile.
- Games with active obsessive communities and open data (PoE, Last Epoch, Palworld) already have good free tools; the better target is mid-tier games with no equivalent of Path of Building, but I did not verify which specific games qualify.

### Gaps
- No keyword volumes, Similarweb/Ahrefs traffic or Google Trends data obtained for any game tool.
- Tier-list maker, server/seed finder and name-generator niches were not researched (no evidence collected).
- No direct Reddit threads requesting a tool were retrieved; Fandom-hosted calculators were not audited.
- No evidence collected on abandoned wikis/Google Sheets beyond the Last Epoch spreadsheet.

## 2. Tools rebuilt after every patch/season, and who owns the results

### Takeaway
Patch-driven demand clearly exists (version-specific rates, 2024 D&D rule rewrite, "Grow a Garden 2", "updated for SISU 2026" labels), and many incumbents advertise being "updated" yet show internal inconsistencies, implying that a pinned, versioned, quickly updated tool can win. Ownership is split among small fan sites, big-game content sites and generic calculator networks rather than dominated by a single brand.

### Cited Findings
- MiniWebTool's page says "Updated: Mar 26, 2026" but its embedded video metadata is dated Oct 15, 2026, and it contradicts itself on the 50/50 mechanic - evidence that "updated" labels are unreliable. — [MiniWebTool](https://www.miniwebtool.com/gacha-pity-calculator/)
- D&D 5e (2024) replaced Easy/Medium/Hard/Deadly with Low/Moderate/High XP budget per character x party size and dropped the "adventuring day"; multi-monster encounters are harder than under 2014 math. An analysis (Sly Flourish) and forum threads (ENWorld, D&D Beyond forum) discuss it; a Foundry VTT add-on "Encounter Builder (2024 Rules)" exists; older tools using 2014 thresholds are now off-spec. — [Sly Flourish](https://slyflourish.com/2024_dmg_encounter_building_versus_the_lazy_benchmark.html); [Foundry package](https://foundryvtt.com/packages/encounter-builder-2024); [ENWorld thread](https://www.enworld.org/goto/post?id=9500238)
- Etsy fees changed in 2026 (UK Regulatory Operating Fee raised 0.32% to 0.48% from June 22, 2026; France 0.47% to 1.14%; offsite-ads 15%/12% with $100 cap, sources conflict on opt-out above $10k), creating an update cycle for fee calculators. — [SelfEmployed.com](https://www.selfemployed.com/news/etsy-seller-ai-disclosure-fees-2026/); [Beancount.io](https://beancount.io/uk/blog/2026/08/22/etsy-regulatory-operating-fee-increase-june-2026-seller-payout-bookkeeping-guide)
- Palworld Companion carries an explicit last-updated date, showing at least one fan site actively versions its tools. — [Palworld Companion](https://palworldcompanion.com/calculators)

### Inferences
- "Version stamp + changelog + banner/patch selector" is a cheap differentiator against competitors with stale or inconsistent update claims; the seasonal re-publish also creates repeat spikes each patch.
- Results are owned by many small fan sites and Google-Sheet-style tools; no single corporate brand dominates the sampled queries, but game publishers' trademarks remain an IP exposure.

### Gaps
- No patch-day traffic-spike data (Trends/Similarweb) was obtained; claims of spikes are plausible but unverified here.
- Did not verify who owns top results for specific "game + version" queries by actually viewing Google SERPs.

## 3. Hobby and creator tools (3D printing, aquarium, TTRPG, POD/Etsy, YouTube/TikTok)

### Takeaway
3D-print cost, Etsy/POD profit, creator earnings and D&D encounter tools all have many competitors but with identifiable gaps (resin, multi-material/failure/depreciation, offsite-ads and regional fees, 2024 rules, off-platform revenue). Creator-earnings calculators are the most saturated; Etsy/POD and 3D-print niches show clearer, concrete gaps. Fishing/hunting/hiking, lawn/gardening, cooking, fantasy-sports/lottery and photography/video-storage were NOT researched in this pass.

### Cited Findings
- 3D print cost: All3DP maintains a "best 3D printing cost calculators" roundup (one tool takes the slicer's filament-length estimate); Prusa has a price calculator accepting gcode or manual time/weight; Omni Calculator splits material and labor; Snapmaker's guide adds waste and nozzle-wear cost; Adafruit gives the minimal formula. A Bambu Lab forum user built a spreadsheet because the slicer lacked good cost data (filament, electricity, equipment depreciation); a paid Payhip Excel toolkit sells cost calculator + filament tracker + job log. Most guidance is FDM-focused; resin needs wash/cure stations, IPA and disposal costs. — [All3DP](https://all3dp.com/2/3d-printing-cost-calculator/); [Prusa blog](https://blog.prusa3d.com/3d-printing-price-calculator_38905); [Omni](https://www.omnicalculator.com/other/3d-printing); [Snapmaker](https://blog.snapmaker.com/blog/how-to-calculate-your-3d-printing-costs/); [Bambu forum](https://forum.bambulab.com/t/proposal-for-a-very-simple-cost-assessment-of-3d-printing/221025); [Payhip](https://payhip.com/b/2CzNG)
- Etsy/POD profit: Printful, Printify (US-order-only fees), ecomcalctools POD profit calculator (6.5% transaction + 3% + $0.25 payment), SalesHoo, Size.ly, Bench and others rank. Printify's page states fees listed are for US-based orders only. CraftyBase argues calculators ignore real POD COGS (design/testing, packaging; est. $3-10 per unit extra) and ad spend; offsite ads are the biggest swing. — [Printful](https://www.printful.com/etsy-calculator); [Printify](https://printify.com/etsy-calculator); [ecomcalctools](https://ecomcalctools.com/etsy/pod-profit-calculator/); [SalesHoo](https://www.salehoo.com/etsy-fee-calculator); [Size.ly](https://www.size.ly/tools/etsy-fee-calculator); [CraftyBase](https://craftybase.com/blog/print-on-demand-etsy-cogs)
- Creator earnings: vidIQ, ShortsIntel, Amra & Elma, ttcalculator.net, shortsync, CollabPals, elev8or, awisee, saturaai, fluxnote and others all offer YouTube/Shorts/TikTok calculators; RPM ranges differ widely by source (Shorts $0.05-$0.15 per 1k in one; TikTok Creator Rewards $0.50-$1.50 per 1k for 60s+ videos in another; $2-$6 US mid-tier in a third). Geography (US 5-10x) and Q4 (+50-100%) are cited as multipliers; accuracy is "directional", +/-25-40%. No 2026 Twitch payout source was found. — [vidIQ](https://vidiq.com/youtube-money-calculator/); [ShortsIntel](https://www.shortsintel.com/tools/tiktok-money-calculator); [ttcalculator](https://ttcalculator.net/data/platform-comparisons/tiktok-vs-youtube-shorts-2026/); [FluxNote](https://fluxnote.io/guides/youtube-shorts-rpm-calculator-2026)
- Aquarium: Aquifarm water-change calculator (subtracts substrate/decor displacement, dechlorinator dose), Nature Aquariums free calculators (volume, CO2/KH/GH, nitrate reduction), app-store apps (AquaCalc $0.99, Aquarium Planner & Tank Math). Many other search hits were repetitive low-quality SEO pages. — [Aquifarm](https://aquifarm.com/aquarium-water-change-schedule-calculator); [Nature Aquariums](https://natureaquariums.com/pages/free-aquarium-calculators-volume-co-kh-gh-water-change-calculator); [AquaCalc](https://apps.apple.com/us/app/-/id6747986281)
- TTRPG: 2024 D&D encounter math changed (see section 2); no official WotC calculator was found. — [Sly Flourish](https://slyflourish.com/2024_dmg_encounter_building_versus_the_lazy_benchmark.html)

### Inferences
- YouTube/TikTok earnings is the most commoditized sub-niche (10+ calculators, wildly inconsistent RPM); differentiation would need country/niche/season RPM with sourced ranges - hard to defend without proprietary data.
- 3D-print cost with failure-rate, multi-color waste (AMS/purge), electricity tariff, depreciation, resin/wash/cure, and "quote to customer" mode appears under-served versus the simple "weight x price" tools seen.
- An Etsy/POD fee tool that models offsite ads, region fees (UK/EU regulatory fee), currency, and per-unit hidden costs addresses the explicit complaint list in the CraftyBase and Printify-US-only evidence.

### Gaps
- Fishing/hunting/hiking planners, lawn/garden calculators, cooking conversion, photography/video storage/bitrate, fantasy sports/lottery odds: not researched.
- No volume data or Reddit demand threads obtained for any hobby tool.
- Twitch payout calculator evidence not found.

## 4. Event-driven / seasonal tools (exam rank/cutoff predictors, admissions) in India, SE Asia, Africa, LatAm

### Takeaway
Annual exam/admission calculators are a real, repeat-every-year category with fragmented, formula-inconsistent incumbents, especially in Nigeria (JAMB/Post-UTME aggregates), Indonesia (UTBK-SNBT), Brazil (SISU/ENEM cutoffs, quotas), and India (NEET/JEE/state counselling). India is dominated by big edtech (Careers360, Adda247, PW), so state/niche predictors are the better angle; Nigerian, Indonesian and Brazilian incumbents are weaker or inconsistent.

### Cited Findings
- India: Careers360 runs a broad predictor hub (JEE Main/Advanced, NEET, NEET PG/MDS, INI CET, AYUSH, CLAT, CAT, CUET, DU, many state CETs such as KCET, MHT CET, AP/TS EAMCET, WBJEE, COMEDK), requires Login/Signup with destination=rank-predictor, and the page has duplicate entries and mislabeled links (e.g. "IPU CET Counselling College Predictor 2026" points to the COMEDK predictor URL). Other players: Adda247 (claims "most accurate free", self-description), PW Careerwallah (college predictor + OMR-scan score), Rays Education (Kerala MBBS/BDS closing ranks), NEET2seat (freemium with AI choice filler), Totalcalchub, Brilliant Pala. — [Careers360 rank predictors](https://www.careers360.com/rank-predictor); [Adda247 NEET](https://www.adda247.com/school/neet-college-rank-predictor/); [Careerwallah](https://careerwallah.pw.live/); [Rays Education](https://rayseducation.org/rank-predictor); [NEET2seat on Product Hunt](https://www.producthunt.com/products/neet2seat-com)
- Nigeria: many JAMB/Post-UTME aggregate calculators (wtec.org.ng, uni2study multi-uni simulator, campuscybercafe, nigeriaprivateschools, GitHub/Pages-hosted clones, TechCabal guide for 2024). Formulas conflict: (JAMB/8)+(PostUTME/2) in one source; 50:30:20 UTME/Post-UTME/O'Level in another; wtec's "1 extra point adds 0.5" conflicts with the 50/50 split; BUK 2026 uses equal contribution; some universities dropped post-UTME for JAMB + O-level. Several are commercial services promoting their own paid help. A claim of a 30% cap on post-UTME could not be verified against JAMB documents. — [wtec.org.ng](https://wtec.org.ng/jamb-calculator/); [uni2study](https://www.uni2study.com/nigeria-jamb-multi-uni-aggregate-simulator-calculator); [Campus Cybercafe](https://campuscybercafe.com/aggregate-calculator/); [TechCabal](https://techcabal.com/2024/08/05/calculate-olevel-jamb-score-aggregate-for-2024-admissions/); [Nigeria Private Schools tool](https://www.nigeriaprivateschools.com/jamb-calculator)
- Indonesia: UTBK-SNBT 2026 has no official passing grade (ranking by score against program quota); sites such as Gebrak.id, Sonora.id, Ruangguru, Mamikos publish per-campus "prediksi skor" and simulation articles from 2025 data, flagged as unverified; no official SNPMB calculator found. — [Ruangguru](https://www.ruangguru.com/blog/?p=13320); [Gebrak.id](https://www.gebrak.id/2026/03/simulasi-nilai-utbk-2026-berapa-skor.html); [Tirto](https://tirto.id/rata-rata-nilai-utbk-2025-untuk-referensi-lolos-snbt-2026-huAU); [Sonora UGM](https://www.sonora.id/read/424370378/skor-utbk-ugm-2026-cek-nilai-minimumnya-agar-lolos-snbt)
- Brazil: SISU 2026 simulators from Descomplica, Toda Materia, Blog do ENEM, Quero Bolsa, Valor Final (most precise: up to three ENEM editions, course weights, edital rules) and CalculadoraBrasil (accepts the best of ENEM 2023-2025 but does not distinguish quota categories). None can rank candidates or apply tie-breaks. — [Valor Final](https://valorfinal.com.br/simulador-sisu); [CalculadoraBrasil](https://calculadorabrasil.com.br/?p=921); [Blog do ENEM](https://blogdoenem.com.br/simulador-do-sisu/); [Descomplica](https://descomplica.com.br/sisu/a/); [Quero Bolsa](https://querobolsa.com.br/revista/simulador-de-notas-de-corte-do-enem)

### Inferences
- Nigeria's per-university formula inconsistency is the cleanest content-led opening: a database of verified per-university aggregate formulas + cutoff history (with source links to each university's published admission policy) beats generic calculators, but needs ongoing data upkeep.
- Brazil's quota-aware (cotas) SISU/ProUni predictor is explicitly missing from at least one incumbent; Valor Final is the strongest competitor and has already solved multi-edition logic.
- India national exams are dominated by well-capitalised edtech with lead-gen intent; the realistic wedge is small state counselling (state CET) predictors or regional languages, but I did not verify state-level SERP weakness.
- Indonesia's lack of an official calculator plus "no passing grade" means any tool is an estimator - disclaimers required, accuracy hard to prove.

### Gaps
- No Middle East (Qiyas/Tawjihi), Philippines, Pakistan, Kenya (KCSE/KUCCPS), South Africa (APS) or Southeast Asia beyond Indonesia was researched.
- No search-volume or seasonal-spike data (peaks assumed around results/counselling months but not measured).
- Did not open the Nigerian or Indonesian calculators to audit mobile UX/ad load (only snippets/search summaries).

## 5. Evidence of demand (Reddit/forums/autocomplete/volume)

### Takeaway
Demand evidence obtained is indirect and qualitative: dense clusters of near-duplicate competitor tools, spreadsheet/forum workarounds, and rule or fee changes. No hard keyword numbers or Reddit "please build this" threads were retrieved.

### Cited Findings
- Spreadsheets used as substitutes: Last Epoch theorycraft sheet (Reddit thread referenced on official forum), Bambu Lab forum cost tracker proposal, paid Payhip 3D print Excel toolkit, Etsy listings selling POD profit spreadsheets. — [Last Epoch forum](https://forum.lastepoch.com/t/tool-spreadsheet-for-theory-crafting-items/14465); [Bambu forum](https://forum.bambulab.com/t/proposal-for-a-very-simple-cost-assessment-of-3d-printing/221025); [Payhip](https://payhip.com/b/2CzNG)
- Clone density: >10 Grow a Garden calculators on Product Hunt/IndieHackers/Peerlist/github.io, dozens of JAMB calculators on .pages.dev/.org.ng sites, ~10 YouTube earnings calculators. — [Product Hunt GaG](https://www.producthunt.com/products/grow-a-garden-calculator-17/reviews); [JAMB calculators on pages.dev](https://calculators-ng.pages.dev/education/jamb-aggregate-calculator); [vidIQ](https://vidiq.com/youtube-money-calculator/)
- Nairaland and Legit.ng content show JAMB aggregate is a recurring topic. — [Legit.ng](https://www.legit.ng/education/1657922-how-calculate-jamb-score-what-student-know)

### Inferences
- Many near-identical launches signal demand but also low barriers to entry and likely thin RPM per page.

### Gaps
- No Google Trends, Keyword Planner, Ahrefs/Semrush volume, or autocomplete data accessed. Recommended next step: pull volumes for the candidate keywords below.
- Reddit/Discord request threads not retrieved.

## 6. AdSense policy and RPM risks

### Takeaway
Pure calculators for games (non-gambling, no real-money prizes) look low-policy-risk under AdSense, but gacha "pull simulators" sit adjacent to gambling language, lottery/betting tools raise higher risk and country restrictions, and young game audiences plausibly mean low RPM and child-directed-content sensitivity (the latter is an inference/general knowledge, not verified in this research).

### Cited Findings
- Google's online gambling publisher policy restricts content letting users participate in real-money gambling or internet games where items of value are wagered for real money/prizes, with examples including online casinos, bookmakers, lottery ticket purchases, sports betting, and affiliate/aggregator sites promoting gambling pages; educational content about gambling can carry ads without restriction; the page does not explicitly mention simulators, odds calculators or betting tips; exclusions listed by country (including US, UK, Germany, Brazil, India is NOT in the list per the fetched summary). — [Google online gambling policy](https://support.google.com/publisherpolicies/answer/10437963)
- Google Ads' gambling-and-games policy requires games to state they do not offer real-money gambling or real-world prizes and to disclose in-app purchases; this is an advertiser policy, not AdSense publisher policy. AdSense guidance for game pages: keep ad units at least 150px from the game. No AdSense policy specifically about cheats/hacks or gacha simulators was found. — [Authorized Buyers gambling and games policy](https://support.google.com/authorizedbuyers/answer/7450776); [AdSense help result](https://support.google.com/adsense/answer/10437795)
- Product/IP: calculators like Grow a Garden pages carry "not affiliated" disclaimers. — [Grow a Garden 2 calc](https://bloxodes.com/tools/grow-a-garden-2-crop-mutation-calculator)

### Inferences
- Publisher-policy risk is lowest for deterministic calculators (damage, costs, scores) and highest for lottery/betting odds and anything resembling a simulated gambling game ("pull simulator" with virtual currency is likely tolerated but should carry non-gambling disclaimers; unverified).
- Roblox/gacha audiences skew young: expect lower RPM, ad-blocker use (MiniWebTool shows ad-blocker wall), and possible child-directed-content constraints on personalised ads (general knowledge; verify).

### Gaps
- No RPM figures for gaming vs education vs finance calculators were found; no AdSense rejection case studies reviewed.

## 7. Specific buildable tool ideas (candidate keywords, incumbents, weaknesses, better version, main risk)

Evidence level in brackets: [A] incumbent audited via fetch; [B] seen via search results only; [C] hypothesis with thin evidence. All keywords are candidates only - no volume data.

1. Versioned multi-game gacha pity/pull planner (Genshin, HSR, WuWa, ZZZ) [A]
   - Keywords: "wuthering waves pity calculator", "zzz pull calculator", "hsr warp calculator", "genshin wish calculator", "gacha pity calculator".
   - Rank now: [miniwebtool.com](https://www.miniwebtool.com/gacha-pity-calculator/), [west-games.com](https://west-games.com/?p=30719), [hakaru.io](https://hakaru.io/guides/gacha-probability-calculator-guide), GitHub tools.
   - Weakness: 50/50 modelled as coin flip, one-line WuWa/ZZZ rates, unsourced accuracy claim, ad-blocker wall, usage cap (3/day).
   - Better: per-banner rules, Capturing Radiance, WuWa/ZZZ guarantees, shareable URL state, mobile-first, versioned rate table with sources and "verified for patch X".
   - Risk: gambling-adjacent wording, HoYoverse trademark, patch volatility, young audience low RPM.
2. F2P currency income/"can I afford the next banner" planner (primogems/jade/astrite/polychrome) [B/C]
   - Keywords: "primogem calculator", "stellar jade calculator", "astrite calculator", "free to play pulls calculator".
   - Rank now: bundled in Warp Calculator and community trackers (Sportsdunia list); not audited.
   - Better: patch calendar + event/mission checklists producing pull forecast per banner date.
   - Risk: manual data upkeep every patch; trademark.
3. Roblox "value/mutation/crop" calculator for a currently trending game (Grow a Garden and successors) [B]
   - Keywords: "grow a garden calculator", "grow a garden mutation calculator", "grow a garden value calculator", "grow a garden 2 calculator".
   - Rank now: github.io pages, Gamezebo, Game.Guide, itemku, avergames, bloxodes, Product Hunt clones.
   - Weakness: duplicates, "community estimates", unverified "updated daily".
   - Better: one clean tool with verified formula and changelog; reusable engine for the next trending Roblox game.
   - Risk: lifecycle volatility, Roblox IP, child audience/RPM, tiny moat.
4. Build/loadout planner for a game with a thin planner (Monster Hunter Wilds skills/decorations; Elden Ring full loadout) [B]
   - Keywords: "mh wilds build planner", "monster hunter wilds armor set builder", "elden ring build planner", "elden ring level calculator".
   - Rank now: AtlasForge MH Wilds planner ("no skill tree planner"), Elden Ring Build Planner ("stats-focused; no equipment or loadouts") per [iTechGuides](https://www.itechguides.com/best/game-build-planners/); list is paid-placement-influenced.
   - Better: equipment + stats + shareable build links + patch data.
   - Risk: big data-entry job, IP, DLC/patch updates.
5. Item/crafting theorycraft calculator for Last Epoch-style ARPGs (replace the community spreadsheet) [B]
   - Keywords: "last epoch crafting simulator", "last epoch affix calculator" (unverified).
   - Rank now: forum/Reddit spreadsheet; existing planners (Last Epoch Tools/Planner/Building).
   - Risk: well-served niche; small audience.
6. Palworld breeding/IV tools [A] - incumbent is active (updated 2026-05-12), so treat as "competition exists"; low priority. Keywords: "palworld breeding calculator". Source: [palworldcompanion.com](https://palworldcompanion.com/calculators).
7. 3D-print true-cost and quote calculator (multi-material waste, failure rate, electricity, depreciation, resin) [B]
   - Keywords: "3d print cost calculator", "3d printing price calculator", "filament cost calculator", "resin print cost calculator", "3d printing electricity cost".
   - Rank now: [all3dp roundup](https://all3dp.com/2/3d-printing-cost-calculator/), [Prusa](https://blog.prusa3d.com/3d-printing-price-calculator_38905), [Omni](https://www.omnicalculator.com/other/3d-printing), [littlebirdelectronics](https://littlebirdelectronics.com.au/calculators/3d-printer-filament-cost-calculator), [ikaldata calc](https://ikaldata.github.io/100-Calculators/calculators/3d-print-cost-calculator/).
   - Weakness: mostly FDM, simple weight x price; users build their own spreadsheets (Bambu forum, paid Payhip kit).
   - Better: upload slicer 3MF/gcode summary values, failure %, multi-material purge, electricity by region, hourly machine depreciation, customer quote mode, saved printers/filaments.
   - Risk: affiliate-led niche, moderate RPM (likely better than gaming - inference), Bambu/Prusa trademarks.
8. Etsy/POD profit calculator with offsite ads, regional operating fees and hidden COGS [A/B]
   - Keywords: "etsy fee calculator", "etsy profit calculator", "etsy offsite ads calculator", "printify etsy profit calculator", "etsy regulatory operating fee".
   - Rank now: [Printful](https://www.printful.com/etsy-calculator), [Printify](https://printify.com/etsy-calculator), [SalesHoo](https://www.salehoo.com/etsy-fee-calculator), [Size.ly](https://www.size.ly/tools/etsy-fee-calculator), [ecomcalctools](https://ecomcalctools.com/etsy/pod-profit-calculator/), [Bench](https://www.bench.co/tools/etsy-profit-margin-calculator).
   - Weakness: Printify US-only; ad spend and per-unit hidden costs missing per CraftyBase; 2026 UK/France fee changes.
   - Better: country selector, currency, offsite-ads threshold logic, price-to-hit-target-margin reverse solver.
   - Risk: vendor sites (Printful/Printify) are strong brands; fee rules change; Etsy trademark.
9. Aquarium nitrate/water-change and stocking planner [B]
   - Keywords: "aquarium water change calculator", "nitrate reduction calculator", "fish tank stocking calculator".
   - Rank now: [Aquifarm](https://aquifarm.com/aquarium-water-change-schedule-calculator), [Nature Aquariums](https://natureaquariums.com/pages/free-aquarium-calculators-volume-co-kh-gh-water-change-calculator), apps (AquaCalc, Aquarium Planner & Tank Math); many thin SEO pages.
   - Better: combined dosing + volume with displacement + species compatibility; not audited for ad load.
   - Risk: pet-care safety/YMYL liability disclaimers; stocking advice is contested.
10. D&D 2024-rules encounter builder / XP budget calculator [B]
   - Keywords: "dnd 2024 encounter builder", "5e 2024 xp budget calculator", "dnd encounter calculator".
   - Rank now: Foundry VTT add-on, community spreadsheets, D&D Beyond; no official WotC tool found. [Foundry](https://foundryvtt.com/packages/encounter-builder-2024); [Sly Flourish](https://slyflourish.com/2024_dmg_encounter_building_versus_the_lazy_benchmark.html).
   - Better: toggle 2014/2024 math, party-size budgets, monster import from SRD, shareable encounters.
   - Risk: WotC/D&D Beyond IP (only SRD 5.2 content under CC is safe - verify licensing), small RPM-friendly audience.
11. Creator earnings calculator with sourced country/niche/season RPM (Shorts, TikTok Creator Rewards, YouTube long-form) [B]
   - Keywords: "youtube shorts rpm calculator", "tiktok money calculator", "youtube money calculator".
   - Rank now: vidIQ, ShortsIntel, ttcalculator.net, shortsync, CollabPals, elev8or, fluxnote.
   - Weakness: very inconsistent RPMs ($0.05-$0.15 vs $2-$6 etc.), "directional" accuracy.
   - Risk: saturated; platform program changes; vidIQ brand strength.
12. JAMB/Post-UTME aggregate calculator with verified per-university formulas (Nigeria) [B]
   - Keywords: "jamb aggregate calculator", "post utme aggregate calculator", "unilag aggregate score calculator", "jamb score calculator 2026".
   - Rank now: [wtec.org.ng](https://wtec.org.ng/jamb-calculator/), [uni2study](https://www.uni2study.com/nigeria-jamb-multi-uni-aggregate-simulator-calculator), [campuscybercafe](https://campuscybercafe.com/aggregate-calculator/), [nigeriaprivateschools](https://www.nigeriaprivateschools.com/jamb-calculator), TechCabal guide.
   - Weakness: conflicting formulas, commercial lead-gen tools, unverified claims.
   - Better: per-university formula table with source links and last-checked date, course cut-off history, mobile/low-data design.
   - Risk: low RPM in Nigeria, annual data upkeep, scam/ misinformation scrutiny; policies change.
13. UTBK-SNBT score/chance estimator by campus and program (Indonesia) [B]
   - Keywords: "kalkulator utbk snbt", "skor utbk aman lolos", "passing grade snbt 2026", "simulasi nilai utbk".
   - Rank now: [Gebrak.id](https://www.gebrak.id/2026/03/simulasi-nilai-utbk-2026-berapa-skor.html), [Sonora.id](https://www.sonora.id/read/424368021/skor-utbk-ub-2026-untuk-lolos-snbt-berapa-nilai-minimumnya), [Ruangguru](https://www.ruangguru.com/blog/penjelasan-passing-grade-utbk), [Mamikos](https://mamikos.com/info/cara-menghitung-nilai-utbk-untuk-lolos-sbmptn/), Desanaob.
   - Weakness: mostly articles not interactive tools; passing grades unverified; official stance is no passing grade.
   - Better: interactive percentile/rank estimator using prior-year data per program, quota and applicant ratio.
   - Risk: accuracy/liability, Ruangguru strength, sparse public data.
14. Quota-aware SISU/ProUni cutoff simulator (Brazil) [B]
   - Keywords: "simulador sisu 2026", "nota de corte sisu", "calculadora nota enem", "simulador prouni".
   - Rank now: [Valor Final](https://valorfinal.com.br/simulador-sisu), [CalculadoraBrasil](https://calculadorabrasil.com.br/?p=921), [Blog do ENEM](https://blogdoenem.com.br/simulador-do-sisu/), [Descomplica](https://descomplica.com.br/sisu/a/), Toda Materia, Quero Bolsa.
   - Weakness: some tools ignore quota categories; none rank candidates.
   - Risk: strong incumbents (Valor Final, Descomplica); seasonal Jan-Feb spike; data scraping/licensing.
15. State-level counselling/college predictors in India (KCET, MHT CET, AP/TS EAMCET, WBJEE, state NEET counselling) with regional-language UI [B]
   - Keywords: "kcet college predictor", "mht cet college predictor", "neet state quota college predictor", "wbjee rank predictor".
   - Rank now: [Careers360](https://www.careers360.com/rank-predictor) (login-gated, duplicated/mislabelled links), Adda247, Careerwallah, Rays Education (Kerala), NEET2seat.
   - Better: no-login, mobile, previous-year closing ranks by category/round, local languages.
   - Risk: heavy incumbents; large data collection from counselling PDFs; lead-gen aggressiveness limits ad RPM only if user competes with edtech; seasonal.
16. NEET/JEE OMR-answer-key score and rank predictor [B] - Adda247, PW Careerwallah (OMR scan), Careers360, Motion, Rays. Keywords: "neet rank predictor", "neet marks vs rank", "jee main percentile to rank". Risk: dominated by large edtech; highly seasonal; risk of inaccurate rank claims.
17. Monopoly GO dice/event planner [C] - no dedicated tool found in search; only generic dice calculators ([Omni](https://omnicalculator.com/statistics/two-dice-probability), [Hakaru](https://hakaru.io/tools/dice-probability-calculator)). Keywords: "monopoly go dice calculator" (unverified). Risk: demand unproven; Scopely IP; event cycles; mobile-game audience.
18. Etsy-seller "offsite ads threshold" tracker (trailing 365-day sales to 12%/15% fee) [C/B] - from [SelfEmployed.com](https://www.selfemployed.com/news/etsy-seller-ai-disclosure-fees-2026/) conflicting opt-out rules; low evidence of search demand; fold into idea 8.

### Inferences
- Best evidence-weighted shortlist for a first build: (8) Etsy/POD profit calculator, (7) 3D-print cost calculator, (12) JAMB aggregate (if building in Nigeria), (1) multi-game gacha planner, (10) D&D 2024 encounter builder. They have identifiable incumbent weaknesses and a clear "better version"; gaming items carry higher IP/RPM risk.
- Exam tools have larger seasonal spikes but depend on scraping/maintaining official data every year.

### Gaps
- Candidate keywords here come from query phrasing and page titles, not from keyword-tool data; volumes, KD and CPC are unknown.
- Middle East, Africa beyond Nigeria, Philippines, Pakistan exam tools not covered.
- Fishing/hunting/hiking, lawn/garden, cooking, photography/video storage, fantasy sports/lottery calculators not researched.
- Tier-list makers, name generators, seed finders not researched.
