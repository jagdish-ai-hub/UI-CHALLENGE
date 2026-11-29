# Language and country arbitrage for free tool/calculator sites

Scope and method caveats (read first):
- Research date: 2026-11-29. About 33 tool calls: ~25 local-language searches plus ~8 page fetches.
- The search tool is a US-only engine, NOT Google in each country. "Who ranks" below means "what this engine returned for that local-language query". Treat it as a proxy for local SERP composition, not a verified ranking. Verify each keyword in real Google.<country> before building.
- I did not obtain Google Trends, Semrush, Ahrefs or Similarweb numbers. "Demand" evidence below is indirect: news coverage, the number of competitor sites, and regulation churn. No keyword volumes are claimed.
- Reddit was blocked for the crawler ("domains not accessible"), and several fetches returned 403 or DNS errors (bajajfinserv.in, ideasoft.com.tr, wtec.org.ng). I have no verbatim Reddit or Quora quotes. The forum evidence is thin and is flagged where it appears.
- A rule of thumb: where I say "no calculator found in the results", that means none appeared in one query on this engine, not that none exists.

---

## 1. Which country/language + tool combinations have weak local-language results despite demand? (15+ combos, with keyword, competitors, weakness, demand evidence)

### Takeaway
I found 22 concrete combinations. About 8 look genuinely under-served in what I could observe, about 7 are contested but sloppy or inconsistent, and about 7 are crowded and should be avoided or only attacked with a clear differentiator. The best under-served signals were: Italian grade-calculation (the top page pretends to be a calculator but isn't one), Indonesian import-duty on parcels (official tool lives only inside a mobile app), Vietnamese marketplace-fee calculators (SERP is vendor blog posts, no tool seen), Argentine monotributo (news-only SERP), Egyptian payroll tax (articles and a foreign aggregator), and Bangla/Hindi land-unit converters.

A major new competitor class: templated, multi-country, multi-language calculator farms (ecomcalctools.com, calcforlife.com, hacecuentas.com, finiquitojusto.com, calculoseguro.mx, visu.network, many `*.pages.dev` sites). They already cover Allegro, Trendyol, Mercado Libre, Mexico ISR, Peru CTS and Nigeria PAYE. The "nobody serves this" assumption fails for marketplace-fee and payroll calculators. Gaps persist mainly where the logic is messy (per-state units, per-university rules, per-HS-code duty, contested legal interpretation).

### Cited Findings

#### Tier A: weak or missing local-language tools observed

**A1. Italy: voto di laurea calculator**
- Keyword: "calcolo voto di laurea" / "calcolatore media ponderata laurea" (English: degree-grade / weighted-average-to-110 calculator).
- Who ranks (this engine): university PDFs (unibo.it, univda.it, unifi.it) plus editorial guides (money.it, studenti.it, sapere.virgilio.it, universita.it, skuola.net, sololibri.net). The search summary found "no specific online calculator to recommend". [Search results](https://www.studenti.it/calcolo-del-voto-di-laurea-conversione-della-media-in-centodecimi-e-punti-tesi.html)
- I fetched universita.it/media-ponderata: no input fields or calculator at all. It is a ~900-1,000-word explainer with a banner, repeated "Consulenza gratuita" links, a chat widget and a newsletter form with three consent checkboxes. The title implies a calculator. It defers thesis points and lodi to each university's rules. [universita.it](https://www.universita.it/media-ponderata/)
- Formula and variance: weighted average = sum(voto x CFU)/sum(CFU), then x110/30. Lode value differs by university (some 0.5 point, some excluded). Thesis points differ (e.g. a Bologna course 0-8). [studenti.it](https://www.studenti.it/calcolo-del-voto-di-laurea-conversione-della-media-in-centodecimi-e-punti-tesi.html), [univda.it PDF](https://www.univda.it/wp-content/uploads/2018/11/Calcolo_media_voto_di_laurea.pdf), [unibo PDF](https://corsi.unibo.it/laurea/OperatoreGiuridicoItaloFrancese/prova-finale.aspx/afc166fcbee84ae8a36d5c7217967eac/@@download/file/Determinazione%20voto%20laurea.pdf)
- Why a better tool wins: an instant calculator with CFU rows, a per-university preset library for thesis and lode rules, and a "what grade do I need on my remaining exams" goal-seek. Evergreen rather than yearly. Weakness of the idea: it is evergreen, so no January refresh edge, and university presets need manual upkeep.
- Ad value: Italy AdSense CPC about $0.13 (see Q: ad values). Student audience, which means lower-value ads but huge pageview volume.

**A2. Indonesia: import duty/tax calculator for parcels ("barang kiriman")**
- Keyword: "kalkulator bea masuk barang kiriman" / "hitung bea masuk paket luar negeri" (English: customs duty calculator for parcels from abroad).
- Who ranks: DDTCNews (tax news), VIVA archive, hukumonline, Kemenkeu KLC knowledge pages, DHL, DJBC PDFs. The only calculator mentioned is inside the official Bea Cukai Mobile app (menu "Hitung Pungutan"). [DDTCNews](https://news.ddtc.co.id/literasi/tips-trik/1801273/cara-mudah-hitung-bea-masuk-di-aplikasi-mobile-bea-cukai), [Kemenkeu KLC](https://klc2.kemenkeu.go.id/kms/knowledge/hitung-bea-masuk-dan-pajak-impor-barang-kiriman-mudah-7b882c4b/detail/)
- Rules: customs value = CIF x tax exchange rate. Single tariff 7.5% on goods above US$3 up to US$1,500, plus VAT 11%, with 9 goods groups excluded (bags 15-20%, footwear 25-30% per a 2024 source citing PMK 96/2023). Books exempt. PMK 99/2025 merged two exemption rules and has applied since 27 Feb 2026; I could not see the new thresholds. [DDTCNews](https://news.ddtc.co.id/berita/nasional/1802296/catat-9-kelompok-barang-kiriman-ini-kena-bea-masuk-15-30-persen)
- Why weak: most explanatory sources are 2024 articles, the official calculator is app-only (no indexable web tool), and HS-code and NPWP (PPh 22) variants make manual calculation hard.
- Caveat: Indonesian CPC about $0.06, which is low.

**A3. Vietnam: marketplace fee / profit calculator (Shopee, TikTok Shop)**
- Keyword: "tính phí sàn Shopee" / "phí TikTok Shop 2026 cách tính" (English: Shopee / TikTok Shop fee calculator).
- Who ranks: seller-software blogs and retailers: Sapo, MISA eShop, BigSeller, CellphoneS, FPT Shop, BrandsVietnam. The search summary found "no specific profit calculator tool in the results". [Sapo](https://www.sapo.vn/blog/cap-nhat-phi-san-tmdt-thang-5-2026), [MISA eShop](https://www.misaeshop.vn/13131/phi-san-tiktok-shop/)
- Regulation-style churn in 2026: TikTok Shop commission schedule changed from 02/03/2026 (CellphoneS) and 09/05/2026 (Sapo). Shopee renamed "Phí Thanh Toán" to "Phí Xử Lý Giao Dịch" from 24/04/2026, and COD fee rose from 4.91% to 6% from 01/05/2026 (MISA). BigSeller estimates total take at ~21% for regular shops and ~25% for Mall (a vendor estimate). [CellphoneS](https://cellphones.com.vn/sforum/phi-hoa-hong-tiktok-shop), [BigSeller](https://www.bigseller.com/blog/articleDetails/4733/phi-tiktok-shop-moi-nhat-2026.htm)
- Why weak: the content is written by ERP vendors as lead-gen articles. A fast calculator with a maintained category-rate table, voucher base-trap handling (6% fee charged before platform voucher) and a "price to hit X% margin" solver would be a different product. Caveat: a templated farm (ecomcalctools) exists for several markets, and Vietnamese CPC is about $0.03 (very low).

**A4. Argentina: monotributo calculator and recategorization**
- Keyword: "calculadora monotributo 2026" / "recategorización monotributo cuánto pago" (English: simplified-regime tax category calculator).
- Who ranks: news (Cronista, Ámbito, iProfesional, La Capital, Los Andes) and Tiendanube's blog. The search summary found "no cuota simulator in the results". [Tiendanube guide](https://www.tiendanube.com/blog/monotributo-recategorizacion/), [Cronista](https://www.cronista.com/economia-politica/monotributo-2026-arca-fijo-hasta-cuanto-se-puede-facturar-en-cada-categoria)
- Churn: two recategorization windows per year (start of year and August); scales updated with inflation. Different sources displayed different category-A quotas (e.g. $42,386.74 in Feb 2026 per Cronica versus $49,527.18 per a later Tiendanube table), which proves figures go stale quickly. [Cronica](https://www.cronica.com.ar/sociedad/monotributo-2026-arca-confirmo-hasta-cuando-se-permite-la-recategorizacion-y-los-montos-vigentes/), [Tiendanube](https://www.tiendanube.com/blog/monotributo/)
- Why a better tool wins: a "trailing-12-month billing to category + cuota + projected next recategorization" tool, with the next-date countdown. Ads: Argentine CPC about $0.10; news-sized traffic spikes around each window.

**A5. Colombia: pension reform simulator**
- Keyword: "simulador pensión reforma pensional 2026" (English: pension simulator under the new reform).
- Who ranks: news (Noticias RCN, La FM, Portafolio, El País Cali, La República). The only simulator noted is Colpensiones' own, inside a login portal ("Simulador SAC"), and the summary says no simulator for the new scheme appeared. [Noticias RCN](https://www.noticiasrcn.com/economia/simulador-de-colpensiones-como-saber-cuanto-recibiria-de-pension-956833), [La FM](https://www.lafm.com.co/economia/asi-podra-saber-cuanto-dinero-recibira-de-pension-forma-muy-sencilla)
- Moving-target signal: women's required weeks 1,250 in 2026 falling to 1,225 (2027) and 1,200 (2028) per Valora Analitik, versus a 1,250-to-1,000 glide per Noticias RCN; La República says the reform is "prevista" for 1 April 2027; regime-switch window closed 16 July 2026. Sources contradict and the Constitutional Court status was unresolved in what I read. [Valora Analitik](https://www.valoraanalitik.com/?p=555798), [La República](https://www.larepublica.co/finanzas/digame-cuanto-gana-y-le-dire-como-cambia-su-pension-con-la-nueva-reforma-pensional-4474124)
- Risk: legal ambiguity means the tool needs scenario toggles and disclaimers; a calculator can be "wrong" due to law uncertainty. Colombian CPC about $0.17 (decent among LatAm).

**A6. Egypt: payroll income-tax and net-salary calculator in Arabic**
- Keyword: "حاسبة ضريبة الدخل مصر 2026" / "حاسبة صافي الراتب مصر" (English: Egypt salary tax / net pay calculator).
- Who ranks: Masrawy explainer, Wuzzuf career guide, Andersen Egypt, PwC tax summaries, Qureos, netsalaire.com, talent.com; the search summary found no interactive calculator in Arabic. The ETA (tax authority) published a payroll FAQ v4 (March 2026) with monthly calculation templates for private and government sectors. [Masrawy](https://www.masrawy.com/news/news_economy/details/2026/8/2/3026807/), [ETA FAQ PDF](https://www.eta.gov.eg/sites/default/files/2026-05/faqs-payroll-system-v4.pdf), [netsalaire](https://netsalaire.com/ar/egypte/tax-calculator/)
- Rates quoted: EGP 40,000/year exempt, then 10%, 15%, 20%, 22.5%, 25%, 27.5% bands; one source adds a 20,000 personal exemption while another says 60,000 total employee exemption (conflict, verify with ETA). Social insurance ~9% pension + 1% health + 1% unemployment (employee share, a calculator site's figure). [Masrawy](https://www.masrawy.com/news/news_economy/details/2026/8/2/3026807/), [netsalaire](https://netsalaire.com/ar/egypte/tax-calculator/)
- Why a better tool wins: official monthly-model logic (ETA's standardized method), bonus/annual-schedule options, gross-to-net and net-to-gross. Ads: Egyptian CPC about $0.06 (low), but traffic volume is large.

**A7. Bangladesh: land-unit converter in Bangla (katha/shotangsho/bigha)**
- Keyword: "জমি পরিমাপ ক্যালকুলেটর" / "কাঠা শতাংশ বর্গফুট রূপান্তর" (English: land measurement calculator, katha/decimal/sq ft).
- Who ranks: bdservicerules.info (a service-rules WordPress site hosting a static HTML file, dated 2026/10 in its URL), a github.io hobby tool ("Land Calculator Pro"), teachers.gov.bd blog pages, BankBazaar's English page. [bdservicerules.info](https://bdservicerules.info/wp-content/uploads/2026/10/জমি-ক্যালকুলেটর.html), [Land Calculator Pro](https://sshihabb007.github.io/land-calculator/)
- Variance: 1 shotangsho = 435.60 sq ft; 1 katha = 1.65 shotangsho (~718.7 sq ft) per one source versus a "customary 720 sq ft" per another; standard bigha 33 shotangsho but some regions use 52. [bdservicerules.info](https://bdservicerules.info/%e0%a6%9c%e0%a6%ae%e0%a6%bf-%e0%a6%95%e0%a7%8d%e0%a6%af%e0%a6%be%e0%a6%b2%e0%a6%95%e0%a7%81%e0%a6%b2%e0%a7%87%e0%a6%9f%e0%a6%b0-%e0%a7%a8%e0%a7%a6%e0%a7%a8%e0%a7%ac-%e0%a6%a4%e0%a6%bf%e0%a6%a8/), [Land Calculator Pro](https://sshihabb007.github.io/land-calculator/)
- Weakness is real (competitors are a static file and a hobby page), but it is the lowest-value ad market on the list: Bangladesh CPC about $0.03.

**A8. India (Hindi): bigha / biswa / gaj converter with state-wise values**
- Keyword: "बीघा से वर्ग फुट" / "जमीन नापने का कैलकुलेटर" (English: bigha to square feet land measuring calculator).
- Who ranks: fintech lenders: Bajaj Finserv Hindi (one page per pair: bigha-to-square-feet, bigha-to-acre, etc.), Housing.com, Paisabazaar, BankBazaar. [Bajaj Finserv](https://bajajfinserv.in/hindi/bigha-to-square-feet), [Housing.com](https://housing.com/hi/calculators/biswa-kacha-to-square-feet), [Paisabazaar](https://www.paisabazaar.com/hindi/home-loan/land-area-calculator/)
- Evidence of inconsistency: values quoted include UP ~27,000 sq ft, West Bengal 14,400, Punjab 17,424, a "pucca bigha" = 27,225, 968 sq yd in parts of HP/Uttarakhand, and one calculator showing 12,000. The summary stresses the unit is state-dependent. [Bajaj Finserv](https://www.bajajfinserv.in/hindi/area-conversion-calculator), [Paisabazaar](https://www.paisabazaar.com/hindi/home-loan/land-area-calculator/)
- Why a better tool wins: one state/district-aware converter with local units (biswa, kacha, gunta, kanal, marla, katha, cent) and a printable result, versus single-pair static pages from lenders optimizing for loan leads. Competition is strong on brand (big fintech domains), so this is "weak product, strong domains". India CPC about $0.07.

#### Tier B: contested, templated or inconsistent competitors

**B1. Nigeria: PAYE / net salary calculator under the Nigeria Tax Act (effective Jan 2026)**
- Keyword: "PAYE calculator Nigeria 2026", "net salary calculator Nigeria". (English; Nigerian English.)
- Who ranks: wtec.org.ng (salary and PAYE calculators), `calculators-ng.pages.dev`, `calcs-en.pages.dev`, paychecktaxcalculator.net, afrotools.com, a paid Selar spreadsheet ("PAYE Calculator in Nigeria (2026)"), plus press (Pulse, Legit.ng, BusinessDay, Nairametrics). Many are throwaway pages.dev sites. [Search results](https://calcs-en.pages.dev/nigeria-paye-calculator/), [wtec](https://wtec.org.ng/paye-calculator/), [Selar](https://selar.com/6448844476)
- Law: 0% on first N800,000, then 15/18/21/23/25% bands; rent relief of 20% of rent paid capped at N500,000; employee pension 8%; optional NHF 2.5% and NHIS 5%. Sources conflict on the pension base (gross versus basic+housing+transport) and one French guide mentions a N4,000 development levy others omit. [BusinessDay](https://businessday.ng/news/article/step-by-step-calculation-what-to-know-about-deductions-and-personal-income-tax/), [afrotools](https://afrotools.com/fr/blog/how-to-calculate-paye-nigeria-2026/), [PwC example](https://taxsummaries.pwc.com/nigeria/individual/sample-personal-income-tax-calculation)
- Demand signal: heavy national press coverage and "workers report higher take-home pay in January 2026" stories. [Legit.ng](https://www.legit.ng/business-economy/economy/1694505-tax-reforms-nigerian-workers-report-higher-home-pay-january-2026-paye-system), [Nairametrics](https://nairametrics.com/2026/01/26/oyedele-paye-cuts-boost-workers-take-home-pay-in-january-2026)
- I could not open wtec.org.ng (DNS failure), so tool quality is unverified. Nigeria CPC about $0.11 (relatively good among low-income markets).

**B2. Turkey: Trendyol commission/profit calculator**
- Keyword: "Trendyol komisyon hesaplama" (English: Trendyol commission calculator).
- Who ranks: e-commerce SaaS vendors: Ideasoft, Ticimax, ikas, plus Paraşüt and ecomcalctools. No official Trendyol calculator found. Commission is entered manually from the seller panel; Paraşüt notes some panel rates are VAT-inclusive and some exclusive. [Ticimax](https://ticimax.com/trendyol-komisyon-hesaplama), [ikas](https://ikas.com/tr/trendyol-komisyon-hesaplama), [Paraşüt](https://www.parasut.com/blog/trendyol-magaza-komisyon-oranlari)
- Weakness: manual rate entry, VAT-base confusion. Competitors are well-funded vendors, so this is a moderate-difficulty niche. Turkish CPC about $0.06.

**B3. Turkey: IMEI registration fee for phones brought from abroad**
- Keyword: "yurt dışı telefon kayıt harcı 2026" / "IMEI kayıt ücreti" (English: foreign phone registration fee).
- The fee is a single fixed number: 54,258 TL in 2026 versus 45,614 TL in 2025, set annually by the Fees Law tariff; one outlet expects ~70,000 TL in 2027 (forecast, not confirmed). 120-day registration window. [Yeni Safak](https://www.yenisafak.com/2026-imei-kayit-ucreti-aciklandi-yurt-disi-telefon-harci-ne-kadar-olacak-iste-guncel-rakamlar-h-4773090), [24saat](https://www.24saatgazetesi.com/12-yilda-532-katlik-rekor-artis-imei-kayit-harcinin-2027de-70-bin-liraya-dayanmasi-bekleniyor)
- Who ranks: national news (Turkiye Gazetesi, Yeni Safak, NTV, TGRT, Sozcu, Donanimhaber, Chip). TGRT's page is news-only with no calculator and heavy navigation clutter. [TGRT](https://www.tgrthaber.com/teknoloji/yurt-disi-telefon-kayit-imei-ucreti-ne-kadar-kac-lira-3294074)
- Assessment: a "tool" is trivial (a fixed fee), so this is a content/answer page rather than a calculator, though it spikes every January. Could be a feature inside a broader "customs and fees for travelers" tool. Low standalone value.

**B4. Poland: Allegro fee/profit calculator**
- Keyword: "kalkulator prowizji Allegro" / "kalkulator opłat Allegro" (English: Allegro commission calculator).
- Who ranks: Priceva, Base.com, Fakturownia, iFirma, ecomcalctools (`/pl/`), and the official Allegro calculator (allegro.pl/dla-sprzedajacych/kalkulator-oplat). Commission ranges ~2.5%-17% by category; the commission applies to price plus buyer-paid delivery; fee rates are net of 23% VAT. The search summary says a seller forum said the official calculator did not include commission on shipping after that change (I did not open those threads). [Priceva](https://priceva.com/pl/kalkulator-prowizji-allegro), [Fakturownia](https://fakturownia.pl/firma-w-praktyce/jak-allegro-oblicza-prowizje-od-sprzedazy), [Allegro community](https://spolecznosc.allegro.pl/t5/zaawansowani-sprzedawcy/kalkulator-op%C5%82at/m-p/45176)
- Fetched ecomcalctools Polish page: manual commission field "prefilled with a sample rate, change per category", combined shipping/Smart! input, "Updated June 2026", English UI labels ("Share Calculation", "Print Result"), report link with `market=US` -- indicates a shared template, not a native Polish product. [ecomcalctools PL](https://ecomcalctools.com/pl/allegro/kalkulator-prowizji/)
- Assessment: weak product but not weak competition (B2B vendors). Polish CPC about $0.07.

**B5. Philippines: Shopee fee calculator and freelancer 8% tax calculator**
- Keywords: "Shopee Philippines fee calculator", "freelancer tax calculator Philippines 8%" (English).
- Shopee PH fees: transaction fee 2.24% (one source says a flat PHP 15, a conflict), PHP 5 order-processing fee with first 50 orders/month waived (2024 article), category commission after the first 90 days, and a new Seller Growth Support Fee from 11 May 2026 (1%-1.5%), whose stacking is unclear. No official calculator found. [Prosperna](https://www.prosperna.com/blog/shopee-seller-fees-in-2026-breakdown-for-ph-smes), [BigSeller](https://www.bigseller.com/blog/articleDetails/shopee-philippines-fees-taxes-2026-profit-calculate-bigseller.4962.htm), [Cloud Ecommerce](https://cloudecomm-website.pages.dev/blog/complete-shopee-fees-guide-2026-commission-payment-and-hidden-costs-for-philippine-sellers)
- Freelancer: option of 8% on gross above PHP 250,000 (replacing graduated tax and the 3% percentage tax) for non-VAT self-employed under PHP 3M; sources conflict on which quarterly form applies (2550Q vs 2551Q). One dedicated calculator already exists (sweldoph.com). [sweldoph](https://sweldoph.com/calculators/freelancer-tax), [Wise PH](https://wise.com/ph/blog/how-much-tax-small-business-philippines)
- Assessment: Shopee calculator gap is plausible (mostly blog posts), freelancer tax is already served. Philippines CPC about $0.04.

**B6. Indonesia: freelancer / UMKM final-tax calculator**
- Keyword: "kalkulator pajak freelancer" / "hitung PPh final UMKM 0,5%".
- Official DJP article questions whether independent workers can still use the 0.5% final scheme ("Pekerja Bebas Sudah Tidak Bisa Lagi Pakai PPh Final, Benarkah?"); DDTC links the question to PP 20/2026. Calculators found (Pajakku PPh 4(2), Teamzlab freelance rate calculator) still assume 0.5%. Alternatives are NPPN (norm) or progressive PPh 21. [DJP](https://www.pajak.go.id/id/artikel/pekerja-bebas-sudah-tidak-bisa-lagi-pakai-pph-final-benarkah), [DDTC](https://news.ddtc.co.id/berita/infografis/1819874/sederet-jasa-pekerjaan-bebas-yang-tak-bisa-pakai-skema-pph-final-umkm), [Pajakku](https://pajakku.com/kalkulator-pajak/pph-4-2)
- Assessment: genuine confusion plus stale calculators means a "which scheme is cheaper for me" comparator (final 0.5% vs NPPN vs PPh 21) is plausible. Legal ambiguity is the risk. Indonesian CPC about $0.06.

**B7. Kenya: car import duty (KRA CRSP) calculator**
- Keyword: "KRA car import duty calculator", "CRSP calculator".
- Official KRA calculator exists ("Get the Right Figure") plus third-party tools (businessradar.co.ke with a CRSP model picker, squarespace-hosted KRA calculators, mhhinternational). KRA published a new CRSP list effective July 1, 2025 replacing the 2020 list. Sources disagree on import duty (25% in an older KRA blog example versus 35% elsewhere), and depreciation rates (5%/yr for 2017-2019, 10%/yr for 2020-2024 per one source, itself questioned in comments). [KRA](https://kra.go.ke/individual/calculate-tax/calculating-tax/car-import-duty), [Kenyans.co.ke](https://www.kenyans.co.ke/news/112632-kra-sets-new-crsp-imported-used-cars-effective-july-1-2025), [businessradar](https://businessradar.co.ke/car-import-duty-calculator/), [KPMG](https://kpmg.com/ke/en/home/insights/2025/06/car_dealers_should_reassess_pricing_strategies_stocking_on_new_tax_rule.html)
- Assessment: the third-party tools disclaim that they could not reach KRA's CRSP pages, so data-maintenance (CRSP model database) is the moat. Kenya CPC about $0.07.

**B8. Pakistan: PTA mobile phone tax calculator**
- Keyword: "PTA tax calculator" (English; Urdu variant untested).
- Crowded already: urdupoint.com, eezepc.com, paktaxcalculator.pk, a Product Hunt listing, dev.to, plus news on FBR customs-value rulings in Jan, Mar and Apr 2026 and another change cited from 1 July 2026. Rate changes are frequent. [urdupoint](https://www.urdupoint.com/mobile/pta-tax-calculator.html), [eezepc](https://eezepc.com/pta-tax-calculator-pakistan/), [ProPakistani](https://propakistani.pk/2026/04/23/revised-pta-tax-values-for-used-iphone-15-series-in-pakistan/), [Tribune](https://tribune.com.pk/story/2588417/fbr-sets-new-customs-values-cutting-pta-tax-on-used-mobile-phones)
- Assessment: demand is clear (news every few weeks) but competition is many dedicated calculators. Only worth it with an Urdu UI and fast refresh. Pakistani CPC about $0.04.

**B9. Saudi Arabia: end-of-service benefit (EOSB) calculator in Arabic**
- Keyword: "حاسبة مكافأة نهاية الخدمة" (English: end-of-service gratuity calculator).
- Competitors: official HRSD calculator (hrsd.gov.sa), wdeftksa.com, sabbar.com, qureos.com, hd-lawfirm.com.sa, khaleejcalculators.com, holool2030.com. Max 24 months' basic per one source; "GOSI rate rose from 9.5% to 10%" is a single unverified claim. [HRSD](https://www.hrsd.gov.sa/ar/ministry-services/services/end-service-benefit-calculator), [wdeftksa](https://www.wdeftksa.com/sa/tools/end-of-service), [Sabbar](https://sabbar.com/blog/saudi-private-sector-end-of-service-benefits-and-compensation-calculator)
- Assessment: crowded with an official source plus many; weakness is only in cause-of-termination variants. Saudi AdSense CPC about $0.09 (but Gulf finance/legal verticals may differ; unverified).

#### Tier C: crowded or well served (avoid, or only with a sharp differentiator)

- **Mexico, ISR/net salary ("calculadora ISR sueldo neto México 2026")**: hacecuentas.com (dedicated pages for monthly, biweekly, bruto-neto), calcforlife, sdv.com.mx, visu.network, cotizadorhipotecario.mx, Alegra, Buk. Sources disagree on the 2026 table (calculators built on 2025 values vs RMF 2026 Annex 8 published in DOF 28 Dec 2025) and on minimum wage (9,587.50 vs 9,577.22). So the market is crowded but sloppy about currency. [hacecuentas](https://hacecuentas.com/mx/calculadora-isr-sueldo-mexico), [calcforlife](https://calcforlife.com/es/calculadora-de-sueldo-bruto-a-neto/), [Alegra](https://blog.alegra.com/mexico/isr-2026-cambios-y-tarifas/)
- **Mexico, finiquito/liquidación**: finiquitojusto, hacecuentas, calculoseguro, facturama, runahr, Buk, sdv.com.mx, abogadosencdmx, visu.network, senhub, a waitlist app. Saturated. [Search results](https://finiquitojusto.com/)
- **Peru, CTS/gratificación**: Trámites Perú, hacecuentas.com/pe, Buk, modelo.pe, sueldojusto.pe, finiquitojusto, runahr, BBVA Peru, Bloomberg Linea. Saturated; due dates mid-May/mid-Nov and Jul/Dec; some sources differ on the November due date (15th vs Monday 16th). [Trámites Perú](https://tramitesperu.com/calculadoras/cts/)
- **Vietnam, gross-net / TNCN**: Thu Vien Phap Luat, Joboko, CareerLink, CareerViet, baohatinh, Techcombank, 24hmoney, Dataon. 2026 reform: personal deduction 15.5M VND/month, dependant 6.2M, 5 brackets (one source, 24hmoney, gives 1 July 2026 as the start versus 1 Jan 2026 for the majority). Dominated by job boards and banks. [Thu Vien Phap Luat](https://thuvienphapluat.vn/lao-dong-tien-luong/tinh-luong-gross-net.html), [24hmoney](https://24hmoney.vn/tien-ich/tinh-thue-tncn)
- **Austria, Brutto-Netto**: official BMF calculator (2026 update incl. Pendlereuro rise from 2 to 6 EUR/km per the summary) and AMS, plus finanz.at, finfo.at, finanzinfo.at, karriere.at, jobs.at, nettocalc.com. [BMF](https://bmf.gv.at/presse/pressemeldungen/2025/dezember/brutto-netto-rechner.html), [finfo.at](https://www.finfo.at/steuern/brutto-netto-rechner/)
- **Switzerland, Quellensteuer/net salary**: ibani.com, magicheidi.ch, lohnanalyse.ch (uses ESTV 2026 tariffs), comparis.ch, pfeffersack.ch (26 cantons), cantonal sites. Crowded; one tool's claim that withholding tax only applies to B-permit holders under CHF 120,000 is unverified. [ibani](https://www.ibani.com/de/werkzeuge/brutto-netto-lohnrechner-schweiz), [comparis](https://www.comparis.ch/steuern/quellensteuerrechner/default)
- **Netherlands, 30% ruling**: rekenmaat.nl, rekenmachinepro.nl, deonlinerekenmachine.nl, nettocalc, yourincomecalculator, affordwhere, iamexpat, Deel, Randstad. Inconsistent: salary norm shown as EUR 46,660 / 46,107 / 48,013 across tools; one says a 30/20/10 phase-down in 2026, others a flat 30% in 2026 and 27% from 1 Jan 2027. The inconsistency shows a gap for a single authoritative, sourced version, but there are many competitors. [rekenmaat](https://rekenmaat.nl/30-procent-regeling), [rendement.nl](https://www.rendement.nl/expatregeling/nieuws/hogere-salarisnormen-expatregeling-per-2026.html), [Randstad](https://www.randstad.nl/werkgevers/werkpocket/arbeidsvoorwaarden-en-belonen/belonen/expatregeling)
- **Thailand, personal income tax**: Finnomena (2569 calculator, 3 steps), KTC, Revenue Department (D-MyTax). Search results mostly referenced tax year 2568 deductions (60,000 personal, 60,000 spouse, 30,000 per child, etc.) and did not confirm 2569 changes. [Finnomena](https://www.finnomena.com/getwealthsoon/rmf-asset-allocation), [KTC](https://www.ktc.co.th/article/knowledge/tax-computation)

### Inferences
- The strongest "under-served" evidence (Tier A) comes from SERPs dominated by news or explainers instead of tools: Italy grades, Indonesia parcel duty, Vietnam marketplace fees, Argentina monotributo, Colombia pension reform, Egypt payroll. These are inferences from one engine's results and need Google-country verification.
- Low-CPC countries (Vietnam $0.03, Bangladesh $0.03, Philippines $0.04, Pakistan $0.04, Peru $0.04) win only on volume; the best CPC/competition combinations among the Tier A and B list are Colombia ($0.17), Italy ($0.13), Mexico ($0.14, but crowded), and Nigeria ($0.11).
- The templated calculator farms probably capture the "easy" marketplace-fee queries. Their weaknesses (shared English UI strings, manual category-rate entry, sample prefilled rates) suggest a differentiator is maintained rate tables per category rather than a form.
- Legal-ambiguity niches (Indonesia freelancer tax, Colombia pension, Netherlands 30% ruling) reward a tool that shows scenarios and cites the statute; they punish a tool that outputs a single confident number.

### Gaps
- No Google Trends, Semrush, Ahrefs or Similarweb data; no keyword volumes for any combination.
- Could not open several competitor pages (wtec.org.ng, bajajfinserv.in, ideasoft.com.tr), so page speed, ad density and UX were verified only for universita.it, ecomcalctools PL and one TGRT page.
- Did not test Brazil, Portugal, Spain, France, Germany, Tamil/Telugu/Marathi, UAE, South Africa, or Hijri/Panchang tools at all. Germany, France, Spain, Brazil, Portugal and South Africa are expected to be heavily served, but I did not verify that.
- No verification of Austrian/Swiss/Dutch CPC figures beyond the generic country table.

---

## 2. Which tool categories are strong in the US but missing or poor locally?

### Takeaway
Categories with the clearest local gaps in what I saw: marketplace fee/profit calculators for non-Amazon platforms (Shopee VN/PH, TikTok Shop VN), parcel/import-duty estimators outside official apps (Indonesia), self-employed tax-regime comparators (Indonesia, Philippines, Argentina monotributo), pension simulators for newly reformed systems (Colombia), land-unit converters with state/region variance (Bangladesh, Hindi belt), and grade/degree calculators (Italy). Plain salary/net-pay calculators are saturated almost everywhere I looked (Mexico, Peru, Vietnam, Austria, Switzerland, Netherlands).

### Cited Findings
- Salary and net-pay calculators are heavily served in Mexico (hacecuentas, calcforlife, sdv.com.mx, visu.network, Buk, Alegra), Peru, Vietnam, Austria, Switzerland and the Netherlands (see Q1 Tier C). [hacecuentas](https://hacecuentas.com/mx/calculadora-sueldo-neto-mexico), [Thu Vien Phap Luat](https://thuvienphapluat.vn/lao-dong-tien-luong/tinh-luong-gross-net.html)
- Marketplace fee calculators exist for Mercado Libre (calculoseguro.mx, ecomcalctools, calcforlife, jaguarsheet, contablix.ar, algoritmodigital.com.ar, priceva for Brazil) but rates differ by country (Mexico 10%-17% or 12.5%-17.5% by source; Argentina 11.80%-17.14% plus fixed fee per unit) and the official in-account simulator excludes product cost, taxes and ads. [calculoseguro](https://calculoseguro.mx/calculadora-comision-mercadolibre/), [ecomcalctools ML](https://ecomcalctools.com/es/mercado-libre/fee-calculator/), [Mercado Libre](https://www.mercadolibre.com.mx/seguro_tarifas.html)
- Trendyol and Allegro are served by vendor and templated calculators (Q1 B2/B4).
- Official tools tend to be locked inside apps or portals: Indonesian Bea Cukai Mobile for parcel duty, Colpensiones' portal simulator, Mercado Libre's seller-account simulator, and the Allegro calculator (criticised for missing shipping commission per a seller forum snippet). [DDTCNews](https://news.ddtc.co.id/literasi/tips-trik/1801273/cara-mudah-hitung-bea-masuk-di-aplikasi-mobile-bea-cukai), [Colpensiones coverage](https://www.noticiasrcn.com/economia/simulador-de-colpensiones-como-saber-cuanto-recibiria-de-pension-956833)
- Not yet tested categories from the brief: visa/residency fee tools, mortgage/stamp duty by country, delivery/shipping cost estimators, recipe/unit conversions, Hijri/Panchang calendars, remittance comparison.

### Inferences
- "Locked in an app/portal" is a good heuristic: the official tool exists but is not indexable, so web demand has no good landing page.
- Per-state/per-region/per-university variance (bigha, katha, voto di laurea) is a moat, because generic converters from big domains don't maintain the variance.

### Gaps
- No evidence gathered on visa/residency fees, stamp duty/mortgage, shipping estimators or unit/recipe conversions, so I cannot rank those categories.

---

## 3. Which are regulation-driven and change every year (a maintained site wins each January/April)?

### Takeaway
Nearly every Tier A/B niche is regulation- or platform-driven with at least one dated change in 2026 alone. The change points are specific enough to plan a refresh calendar around.

### Cited Findings
- Nigeria: Nigeria Tax Act 2025 effective January 2026 (new 0%-25% bands, N800,000 exemption, rent relief). [Legit.ng](https://www.legit.ng/business-economy/industry/1685718-new-tax-law-truth-myths-what-know/), [BusinessDay](https://businessday.ng/news/article/step-by-step-calculation-what-to-know-about-deductions-and-personal-income-tax/)
- Vietnam: new personal income tax law 109/2025/QH15 with 15.5M/6.2M VND deductions and 5 brackets, mostly cited as from 1 Jan 2026 (one source says 1 July 2026). One source warns that payroll sheets not updated to the new deductions is a common error. [Thu Vien Phap Luat](https://thuvienphapluat.vn/lao-dong-tien-luong/muc-giam-tru-gia-canh-tu-01012026-la-bao-nhieu-49910.html), [24hmoney](https://24hmoney.vn/tien-ich/tinh-thue-tncn)
- Vietnam marketplaces: TikTok Shop commission change 02/03/2026 and 09/05/2026; Shopee processing-fee rename 24/04/2026 and COD fee to 6% from 01/05/2026. [Sapo](https://www.sapo.vn/blog/cap-nhat-phi-san-tmdt-thang-5-2026), [MISA eShop](https://www.misaeshop.vn/13131/phi-san-tiktok-shop/)
- Philippines: Shopee Seller Growth Support Fee from 11 May 2026. [Prosperna](https://www.prosperna.com/blog/shopee-seller-fees-in-2026-breakdown-for-ph-smes)
- Turkey: IMEI fee 45,614 TL (2025) to 54,258 TL (2026), revalued each January; ~70,000 TL expected for 2027 per one outlet (forecast). [Yeni Safak](https://www.yenisafak.com/2026-imei-kayit-ucreti-aciklandi-yurt-disi-telefon-harci-ne-kadar-olacak-iste-guncel-rakamlar-h-4773090), [24saat](https://www.24saatgazetesi.com/12-yilda-532-katlik-rekor-artis-imei-kayit-harcinin-2027de-70-bin-liraya-dayanmasi-bekleniyor)
- Mexico: ISR monthly table per art. 96 LISR, indexed annually; 2026 Annex 8 RMF published 28 Dec 2025; some calculators still run on 2025 values. [Alegra](https://blog.alegra.com/mexico/isr-2026-cambios-y-tarifas/)
- Argentina: monotributo scales updated and recategorization twice a year (early year and August; August 2026 deadline 5 Aug). [iProfesional](https://www.iprofesional.com/impuestos/461048-monotributo-recategorizacion-agosto-2026-nuevas-cuotas), [Cronista](https://www.cronista.com/economia-politica/monotributo-2026-arca-fijo-hasta-cuando-se-permite-la-recategorizacion-y-los-montos-vigentes)
- Peru: CTS deposits in May and November; gratificacion July and December; Law 32322 free CTS withdrawal until 31/12/2026 per one site (unconfirmed). [Trámites Perú](https://tramitesperu.com/calculadoras/cts/)
- Colombia: women's pension weeks falling each year from 2026; reform timeline April 2027 per one outlet. [El Heraldo](https://www.elheraldo.co/colombia/2026/01/02/entra-en-vigor-reduccion-de-semanas-para-la-pension-de-mujeres-desde-2026-asi-funcionara/), [La República](https://www.larepublica.co/finanzas/digame-cuanto-gana-y-le-dire-como-cambia-su-pension-con-la-nueva-reforma-pensional-4474124)
- Indonesia: PMK 99/2025 effective 27 Feb 2026 on parcel exemptions; PP 20/2026 and freelancer final-tax debate. [DDTCNews](https://news.ddtc.co.id/berita/infografis/1820650/cara-hitung-pph-final-umkm-05-persen-pasca-pp-202026)
- Kenya: new CRSP list effective 1 July 2025 (replacing 2020 list). [Kenyans.co.ke](https://www.kenyans.co.ke/news/112632-kra-sets-new-crsp-imported-used-cars-effective-july-1-2025)
- Pakistan: FBR customs values re-ruled repeatedly during 2026 (January, March, April, and a July change cited by a calculator site). [ProPakistani](https://propakistani.pk/2026/01/20/new-pta-tax-values-for-used-iphone-15-series-in-pakistan/), [Tribune](https://tribune.com.pk/story/2588417/fbr-sets-new-customs-values-cutting-pta-tax-on-used-mobile-phones)
- Netherlands: 30% ruling reportedly moves to a flat 27% from 1 Jan 2027, with higher salary norms from 2026 (sources conflict on norm values and 2026 structure). [rendement.nl](https://www.rendement.nl/expatregeling/nieuws/hogere-salarisnormen-expatregeling-per-2026.html)
- Egypt: ETA payroll FAQ v4 published March 2026 with monthly templates for 2026. [ETA](https://www.eta.gov.eg/sites/default/files/2026-05/faqs-payroll-system-v4.pdf)
- Philippines freelancer: quarterly 1701Q deadlines (15 May, 17 Aug 2026), so a calendar element drives repeat traffic. [sweldoph](https://sweldoph.com/guides/freelancer-tax-filing-philippines)

### Inferences
- Staleness is common even among calculators: Mexican calculators on 2025 tables, Indonesian freelancer calculators still at 0.5%, differing category-A figures in Argentina, and four different 30%-ruling salary norms in the Netherlands. A site that publishes "last verified" dates and a changelog can credibly beat them.
- The best seasonal levers: January (Nigeria, Turkey IMEI, Vietnam, Mexico, Peru-adjacent, Argentina), February and August (Argentina monotributo), May/November (Peru CTS), April (Philippines/Thailand filing seasons, since Thai paper filing runs Jan-Mar and online until 8 Apr 2026), July (Kenya, Pakistan budget cycles). The Thai and Pakistani cycle claims beyond what is cited are assumptions.
- Platform-fee churn (Shopee/TikTok/Allegro) is not annual but several times a year, which favors a maintained-rate-table product.

### Gaps
- Did not verify the 2027 effective dates in Netherlands, Turkey or Colombia against primary sources.
- No primary-source reading of the Nigerian Tax Act or Indonesian regulations; only secondary summaries.

---

## 4. What do people in those markets say on forums/Reddit/Quora about tools and frustrations?

### Takeaway
I could not retrieve forum or Reddit discussion: Reddit is blocked for this crawler and my forum-targeted searches mostly returned news and calculator sites. The only forum-adjacent evidence is indirect: Allegro seller-community threads (title-level), press on seller fee backlash, and press reports of confusion about new tax rules. Do NOT treat this section as validated user voice.

### Cited Findings
- Allegro's own seller community has multiple threads on fee calculators and fees, e.g. "Kalkulator opłat" and "Kalkulator dla sprzedawców Allegro". The search-engine summary (not my own reading of the threads) stated sellers say the official calculator did not include the commission on shipping cost after that fee was introduced. [thread 45176](https://spolecznosc.allegro.pl/t5/zaawansowani-sprzedawcy/kalkulator-op%C5%82at/m-p/45176), [thread 691670](https://spolecznosc.allegro.pl/t5/pocz%C4%85tkuj%C4%85cy-sprzedawcy/kalkulator-dla-sprzedawc%C3%B3w-allegro/m-p/691670)
- Philippines: press piece "Pinoy sellers, buyers decry new fees from online shopping apps" (Aug 2025), confirming seller and buyer frustration about marketplace fees. I read only the title and snippet. [Interaksyon](https://interaksyon.philstar.com/trends-spotlights/2025/08/27/301154/pinoy-sellers-buyers-new-fees-online-shopping-apps/)
- Nigeria: press that workers were checking payslips after the Jan 2026 change, and Taiwo Oyedele sharing employee feedback of higher take-home pay; employers were advised to update PAYE tables, rent relief and documentation. This is evidence of payslip-verification demand, not of tool complaints. [Legit.ng](https://www.legit.ng/business-economy/economy/1694505-tax-reforms-nigerian-workers-report-higher-home-pay-january-2026-paye-system), [Nairametrics](https://nairametrics.com/2026/01/26/oyedele-paye-cuts-boost-workers-take-home-pay-in-january-2026)
- A Vietnamese outlet warns that failing to update payroll sheets to the new 15.5M/6.2M deductions is a common error, implying users need reliable updated calculators. [Thu Vien Phap Luat](https://thuvienphapluat.vn/lao-dong-tien-luong/tinh-luong-gross-net.html)
- Calculators themselves carry disclaimers that outputs are estimates, and one Austrian guide advises not to rely on online calculators without a clear source. [finanz.at / search summary](https://www.finanz.at/steuern/brutto-netto-rechner/)

### Inferences
- The recurring frustration pattern is inferred from competitor behavior, not user quotes: users see conflicting numbers across calculators (Netherlands norms, Mexico minimum wage, Argentina category fees, Shopee PH transaction fee) and have no way to tell which is right. A "show your source, last verified date" feature is a likely differentiator, but this is unvalidated by user voice.

### Gaps
- No Reddit, Quora, Nairaland, Kaskus, Voz, Pantip, Facebook-group, or Forocoches quotes retrieved. A follow-up should use a tool that can read Reddit (e.g. r/Nigeria, r/Philippines, r/mexico, r/italy, r/indonesia, r/vozforums).
- Google autocomplete in local languages was not checked.

---

## 5. Competitive landscape (government portals, banks, comparison sites) and where the gaps are; plus ad-value signals

### Takeaway
Competition falls into five types: (1) government tools (Austria BMF/AMS, Saudi HRSD, KRA, Colpensiones, Bea Cukai app), usually accurate but narrow or app-locked; (2) job boards and banks (Vietnam, Austria, Switzerland, Peru BBVA, Techcombank); (3) lead-gen SaaS vendors (Turkey, Poland, Vietnam, Mexico: Ideasoft, Ticimax, ikas, Priceva, Base, Sapo, MISA, BigSeller, Buk, Alegra); (4) templated multi-country calculator farms; (5) news sites that rank by default when no tool exists (Italy, Argentina, Colombia, Indonesia, Turkey IMEI). The gaps are in (5), plus corners where (3) and (4) leave data stale or generic. Ad value: published AdSense CPC data is weak, dated and unreliable, but it ranks the markets consistently.

### Cited Findings
- AdSense CPC estimates by country (World Population Review table: page titled 2026, but "all rates updated January 2024", citing Minidea 2024, The SR Zone 2022 and Statista; weak methodology): US $0.61; Netherlands $0.26; South Africa $0.26; Germany $0.22; Switzerland $0.21; Spain $0.19; France $0.17; Colombia $0.17; Thailand $0.17; UAE $0.15; Mexico $0.14; Italy $0.13; Brazil $0.12; Nigeria $0.11; Argentina $0.10; Saudi Arabia $0.09; Poland $0.07; Portugal $0.07; Kenya $0.07; India $0.07; Turkey $0.06; Indonesia $0.06; Egypt $0.06; Philippines $0.04; Pakistan $0.04; Peru $0.04; Vietnam $0.03; Bangladesh $0.03; Chile $0.02. [World Population Review](https://worldpopulationreview.com/country-rankings/adsense-cpc-rates-by-country)
- A 2026 blog gives developing-economy AdSense CPC as $0.02-$0.15, listing Nigeria, India, Kenya, Pakistan and the Philippines, and a Ranktracker article gives India $0.05-$0.20; both are low-quality blog sources. [tipsninfoo](https://tipsninfoo.blogspot.com/2026/06/best-countries-for-high-adsense-cpm-and.html), [Ranktracker](https://ranktracker.com/blog/adsense-payment-trends-by-country)
- Dynamoi reports YouTube (not website) RPM, with global creator RPM ~ $1.29, Denmark $8.28, Australia $7.65, Taiwan $4.33, Philippines $0.77 per 1,000 views; this is video, so it is only a rough cross-country ratio. [Dynamoi](https://dynamoi.com/data/youtube-adsense-rpm.html)
- Government calculators and their web footprint: Austria BMF and AMS; Saudi HRSD end-of-service; KRA car duty; Allegro official fee calculator; Mercado Libre in-account simulator. [BMF](https://bmf.gv.at/presse/pressemeldungen/2025/dezember/brutto-netto-rechner.html), [AMS](https://www.ams.at/arbeitsuchende/topicliste/brutto-netto-rechner), [HRSD](https://www.hrsd.gov.sa/ar/ministry-services/services/end-service-benefit-calculator)
- Templated farms: ecomcalctools.com (Allegro, Trendyol, Mercado Libre, Shopee tools in several languages), calcforlife.com (MX ISR, Mercado Libre), hacecuentas.com (MX, PE, "Calculadoras" in many countries), finiquitojusto.com (MX, CL, PE), calculoseguro.mx, visu.network, `*.pages.dev` Nigeria sites. [ecomcalctools](https://ecomcalctools.com/tr/trendyol/), [hacecuentas PE](https://hacecuentas.com/pe), [finiquitojusto](https://finiquitojusto.com/)

### Inferences
- Rough opportunity ranking (observed competition quality x CPC), my judgement, not measured:
  1. Italy voto di laurea (no tool seen, CPC 0.13, student volume, per-university presets).
  2. Colombia pension reform simulator (no new-scheme simulator seen, CPC 0.17, legal-uncertainty risk).
  3. Indonesia parcel duty (app-only official tool, news SERP, CPC 0.06 but huge e-commerce user base).
  4. Argentina monotributo (news SERP, CPC 0.10, twice-yearly spikes).
  5. Nigeria PAYE (many flimsy competitors but huge Jan 2026 demand, CPC 0.11).
  6. Egypt payroll tax (no Arabic interactive tool seen, CPC 0.06).
  7. Vietnam marketplace fees (no tool seen, CPC 0.03, many fee changes).
  8. Hindi/Bangla land-unit converters (weak product, low CPC; strong brands in Hindi).
- The CPC table suggests the highest-CPC European countries (Netherlands, Germany, Switzerland) are also the most crowded for salary tools, so arbitrage there needs very specific niches (e.g. expat or frontier-worker tools), which I did not find evidence for.
- Page-level RPM depends on ad stack and traffic mix, so a $0.03-$0.06 CPC market could still be viable for a high-pageview, multi-tool site; RPM data by country for websites was NOT found.

### Gaps
- No credible website (non-YouTube) RPM by country; the CPC table is from Jan 2024 data and weakly sourced. Real RPM must be tested.
- Similarweb/Semrush traffic overview pages for the competitors named were not retrieved, so competitor traffic is unknown.
- Thai, Polish, Turkish and Egyptian SERP quality was inferred from result lists only; I did not load the top pages in those languages except TGRT and ecomcalctools PL.
