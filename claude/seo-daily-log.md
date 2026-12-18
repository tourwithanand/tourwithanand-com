# SEO daily log

## 2026-11-27 (Fri)
Kochi taxi baseline (19-25 Nov, Windsor): cochin airport to munnar taxi pos 3; kochi airport to munnar taxi 11; /taxi/kochi-airport/ 18.4 / 15 impr / 2 clicks. Audit: no serious issues; 3 tempo routes lack description; 2 route description pairs duplicated; Sabarimala blog links old canonicalised route page. PR #37 merged. Full entry in the Project doc claude/seo-daily-log.md.

## 2026-11-28 (Sat) - new content day
Data: seo-data export, 18-24 Nov vs 11-17 Nov.

| Segment | Impr | Clicks (query) | Best keyword | Pos (last wk) |
|---|---|---|---|---|
| Taxi Kochi | 41 / 30 | 0 / 0 | cochin airport to munnar taxi | 3 (-) |
| Tempo Kochi | 1 / 1 | 0 / 0 | tempo traveller rent in ernakulam | 50 |
| Taxi Trivandrum | 27 / 34 | 0 / 0 | trivandrum airport prepaid taxi rates | 63 (-); main "trivandrum airport taxi" 88 (77.7) |
| Tempo Trivandrum | 23 / 15 | 0 / 0 | 12 seater traveller in trivandrum | 10.3 (-) |

Top queries (impr): amrita hospital distance 18 (pos 9.2); tempo traveller in trivandrum 8 (22.6); trivandrum tempo traveller 8 (24); trivandrum airport cab services 7 (85); trivandrum airport taxi 7 (88).
Top pages by clicks: / 6; /taxi/kochi-airport/ 2; Aarupadai Chennai 2; tempo rentals 1; Sabarimala 1.
Quick wins: Amrita (8-9.4), 12 seater Trivandrum (10.3), Sabarimala distance (11).
Enquiries: WhatsApp 92 vs 148 (whatsapp_click + Event_Whatsapp; event renamed ~20 Nov, compare with care); calls 21 vs 21; forms 40 vs 51. 28-day WhatsApp by page: Kochi taxi ~271, Kochi tempo ~117, Trivandrum none in top list.
Done: PR #41 (open) https://github.com/tourwithanand/tourwithanand-com/pull/41 - Trivandrum arrival guide + 3 links + WebP.
Noted: no llms.txt in repo. Trivandrum pages use a 2.3 MB PNG hero (switch to the new WebP on an improve day).
Open questions: one-way fares from Trivandrum airport; is T1 domestic / T2 international and where does the driver wait; vehicles/24x7 at Trivandrum; approx US$/GBP/EUR fares OK?
Update: Anand approved; #41 merged and Pages build succeeded 28 Nov 01:34 UTC. Task for next run: confirm indexing request for the guide; distances check not separately confirmed.

## 2026-11-29 (Sun) - improve day
Data: seo-data export of 28 Nov, 19-25 vs 12-18 Nov. No PRs waiting at start.

| Segment | Impr | Clicks | Best keyword | Pos (last wk) |
|---|---|---|---|---|
| Taxi Kochi | 47 / 28 | 0 / 0 | cochin airport to munnar taxi | 3 (-) |
| Tempo Kochi | 0 / 2 | 0 / 0 | - | - |
| Taxi Trivandrum | 30 / 35 | 0 / 0 | cabs near trivandrum airport 80; main 85 (78.8) | |
| Tempo Trivandrum | 24 / 17 | 0 / 0 | 12 seater traveller in trivandrum | 10.3 (-) |

Top queries (impr): amrita distance 18 (9.2); tempo traveller in trivandrum 9 (22.7); trivandrum airport taxi 8 (85); trivandrum tempo traveller 8 (23.9); three Trivandrum/Amrita queries at 7.
Top pages by clicks: / 6; /taxi/kochi-airport/ 2.
Quick wins: Amrita queries 8.3-9.7; 12 seater Trivandrum 10.3.
Enquiries: whatsapp_click 87 vs 59, Event_Whatsapp 0 vs 87 (combined 87 vs 146, but both names ran in the earlier week - may double count, check again next week); calls 21 vs 24; form_start 43 vs 51.
Experiments: none 21 days old.
Done: PR #48 (open) https://github.com/tourwithanand/tourwithanand-com/pull/48 - Amrita page. Template checked on 179 routes with python-liquid (gem download blocked).
Noted: route template claims 'over 15 years' - ask Anand to confirm. Hospital phones left unlinked so they don't count as call leads.
Open questions: Amrita fares; 15 years; Trivandrum fares/terminal/meeting point; Ertiga 4 or 5 seats; cancellation rule.
Update: Anand said "Merge 48"; merged, Pages build succeeded 29 Nov 01:17 UTC. Next: confirm indexing request for the Amrita page.
## 2026-11-30 (Mon) - audit day
Data: seo-data export of 29 Nov, 20-26 vs 13-19 Nov. Waiting at start: #52 (not from this run).

| Segment | Impr | Clicks (query) | Best keyword | Pos (last wk) |
|---|---|---|---|---|
| Taxi Kochi | 56 / 26 | 0 / 0 | cochin airport to munnar taxi | 3 (-) ; main 'kochi airport taxi' 71.5 |
| Tempo Kochi | 0 / 2 | 0 / 0 | - | - |
| Taxi Trivandrum | 32 / 33 | 0 / 0 | ~80 (prepaid rates 79.5); main 85 (80.4) | |
| Tempo Trivandrum | 24 / 17 | 0 / 0 | 12 seater traveller in trivandrum | 10.3 (-); main 20 (19) |

Top queries (impr): amrita distance 20 (9.3); trivandrum airport taxi 9 (85); tempo traveller in trivandrum 8 (22.8); trivandrum tempo traveller 8 (22.9); two at 7.
Top pages by clicks: / 6; /taxi/kochi-airport/ 2; tempo rentals 1.
Quick wins: Amrita queries 8.3-9.7; 12 seater 10.3; cochin airport to sabarimala distance 11 (blog).
Enquiries: whatsapp_click 90 vs 72 (+ Event_Whatsapp 0 vs 66; rename, not cleanly comparable); calls 20 vs 23; form_start 40 vs 50. Organic sessions 43.
Experiments: none due (first 17 Dec).
Audit: tour_page layout linked to missing /kochi-airport-tempo-traveller/ (10 pages); 2 blog hero images missing - fixed in PR #53. Known minor, not fixed: 3 tempo routes lack description; 2 duplicate route description pairs; unused _tours/ folder duplicates _tour_packages/ (not built; do not delete). JSON-LD, include params, H1, alt, sitemap canonical, robots: OK.
Done: PR #53 https://github.com/tourwithanand/tourwithanand-com/pull/53 (open).
Next: Tue 1 Dec Tempo Kochi guide (tempo vs taxi; avoid per-km rates unless Anand gives them). After #52/#53 merge, upgrade tempo page Sun 6 Dec.
Open questions: tempo luggage space (12/17 seat), per-km or fixed quote, what the quote includes; Amrita fares; 15 years claim; Trivandrum fares/meeting point; Ertiga seats; cancellation rule.
Update: Anand said "Merge 53"; merged, Pages build succeeded 30 Nov 00:28 UTC. Next: ask for indexing of /tempo-traveller-kochi-airport/. #52 still open.

## 2026-12-01 (Tue) - new content day (Tempo Kochi)
Data: seo-data export of 30 Nov, 21-27 vs 14-20 Nov. No PRs waiting at start.

| Segment | Impr | Clicks (query) | Best keyword | Pos (last wk) |
|---|---|---|---|---|
| Taxi Kochi | 75 / 33 | 0 / 0 | cochin airport to munnar taxi | 3 (-); main 77 (-) |
| Tempo Kochi | 0 / 2 | 0 / 0 | - | - |
| Taxi Trivandrum | 29 / 28 | 0 / 0 | airport taxi trivandrum | 81.5 (79); main 84.5 (81.1) |
| Tempo Trivandrum | 20 / 21 | 0 / 0 | 12 seater traveller in trivandrum | 11 (9) |

Top queries (impr): amrita distance 16 (9.1); trivandrum airport taxi 8 (84.5); trivandrum tempo traveller 8 (22.9); tempo traveller in trivandrum 7 (24); trivandrum airport taxi service 7 (87.4).
Top pages by clicks: / 6; tempo rentals 1; /taxi/kochi-airport/ 1; Aarupadai Chennai 1.
Quick wins: Amrita queries 8.5-10.5; cochin airport to sabarimala distance 11; 12 seater Trivandrum 11.
Enquiries: whatsapp_click 97 vs 75 (+Event_Whatsapp 0 vs 43; renamed ~20 Nov, compare with care); calls 17 vs 25; form_start 37 vs 51; organic sessions 46.
Experiments: none due (first 17 Dec).
Done: PR #55 (open) https://github.com/tourwithanand/tourwithanand-com/pull/55 - guide, fares from _data via Liquid. Rendered with python-liquid + 390px screenshot.
Found: Sabarimala distance conflicts - tempo airport page 170 km to Nilakkal, rentals page 150 km and tempo route page 155 km to Pamba (Pamba is beyond Nilakkal). Fix after Anand confirms. Rentals page table says Alleppey 2.5 h, airport tempo page 2 h 15.
Open questions: Trivandrum tempo sizes / 24x7 / pickup point; km to Nilakkal and Pamba; tempo luggage space; tempo airport fares or per-km; Amrita fares; 15 years claim; Ertiga 4 or 5 seats (new guide uses 5 from fare data); cancellation rule.
Update: Anand said "Merge 55"; merged, Pages deployment succeeded 1 Dec 01:48 UTC. Next: confirm indexing request for the guide.
Later 1 Dec: Anand answered (see facts.md). Opened PR #56 (distances Pamba 180 / Nilakkal 154) https://github.com/tourwithanand/tourwithanand-com/pull/56. Open: 12 vs 10/13 seats; drive times to Pamba/Nilakkal; Pamba-Nilakkal 21 km vs 26.
Update: Anand said "Merge 56"; merged, Pages deployment succeeded 1 Dec. Next: confirm indexing request for the Sabarimala blog guide.
Later 1 Dec: Anand answered times/12 seater/17 km. Opened PR #57 https://github.com/tourwithanand/tourwithanand-com/pull/57. Open: Trivandrum 10/13 sizes vs 12 seater.
Update: Anand said "merge 57"; merged, Pages deployment succeeded 1 Dec. All PRs closed.
Anand posted the group guide on Facebook (and Instagram, per "already posted"). Guide link in a FB comment: suggested, not confirmed. Indexing requests: not confirmed.
Correction: only Facebook is posted; Instagram steps sent, awaiting confirmation.
Anand said "done": group guide posted on Facebook + Instagram. Followers seen in his screenshot 1 Dec: Facebook 2.9K, Instagram 227. Indexing requests still not confirmed.

## 2026-12-02 (Wed) - improve day (Tempo Trivandrum)
Data: seo-data export of 1 Dec (latest/summary.md still covers 22-28 Nov, so numbers repeat 1 Dec). No PRs waiting at start.

| Segment | Impr | Clicks (query) | Best keyword | Pos (last wk) |
|---|---|---|---|---|
| Taxi Kochi | 85 / 38 | 0 / 0 | kochi airport to munnar taxi 63.5; main 75-77 | |
| Tempo Kochi | 0 / 1 | 0 / 0 | - | - |
| Taxi Trivandrum | 30 / 31 | 0 / 0 | airport taxi trivandrum 81 | 80.3 |
| Tempo Trivandrum | 16 / 22 | 0 / 0 | 12 seater traveller in trivandrum 12 | 9.5 |

Quick wins: Amrita distance queries 8.4-10.7 (15 impr).
Enquiries: whatsapp_click 95 vs 86; calls 18 vs 26; form_start 33 vs 54; organic sessions 50. Best 28d pages: /taxi/kochi-airport/, /sabarimala-taxi-kochi-airport/, tempo rentals.
Experiments: none due (first 17 Dec).
Done: PR #58 https://github.com/tourwithanand/tourwithanand-com/pull/58 - Trivandrum tempo page: title, quick answer, size guide, 4 FAQs, links.
Open questions: Trivandrum 10/13 vs 12 seater; Amrita fares; 15 years claim; Trivandrum taxi fares; cancellation rule; are tolls/parking/driver allowance truly included in tempo fares (page says so).

Update: Anand said "Merge 58"; merged 2 Dec. Next: confirm indexing request for /tempo-traveller-trivandrum-airport/. Thu 3 Dec: Taxi Kochi guide.

2 Dec later: Anand confirmed indexing requests done (task 1). He asked for visitors by country/state/city and pages for 1-2 Dec; answered from GA4 via Windsor (1 Dec: 74 sessions, India 53 incl. Telangana 17, Kerala 7; 2 Dec partial: 12). GA4 shows visitors, not search words.

## 2026-12-03 (Thu) - new content day (Taxi Kochi)
Data: seo-data export of 2 Dec (summary covers 23-29 Nov vs 16-22 Nov). No PRs waiting at start.

| Segment | Impr | Clicks | Best keyword | Pos |
|---|---|---|---|---|
| Taxi Kochi | 98 / 37 | 0 / 0 | amrita distance 9.1; main terms 75-77 | |
| Tempo Kochi | 0 / 1 | 0 / 0 | - | - |
| Taxi Trivandrum | 31 / 25 | 0 / 0 | airport taxi trivandrum 81 | 83.5 |
| Tempo Trivandrum | 14 / 20 | 0 / 0 | 12 seater traveller 12 | 9.5 |

Quick wins: Amrita distance queries 8.4-10.7. Enquiries: whatsapp_click 99 vs 96; calls 16 vs 28; form_start 33 vs 47; organic sessions 50.
Experiments: none due (first 17 Dec).
Done: PR #59 https://github.com/tourwithanand/tourwithanand-com/pull/59 - guide Uber/Ola/taxis at Kochi Airport (CIAL prepaid facts, Uber page, fixed fares from data) + 3 internal links. Rendered with python-liquid, JSON-LD valid.
Facts found: CIAL prepaid counters at Domestic + International terminals, 24h, cards accepted (m.cial.aero), tariff dated 5 May 2022. Uber COK page: Uber taxis not offered for airport rides. Ola: unverified. KMRL airport-Aluva feeder bus (2020, Rs 50, every 40 min) may be outdated - not used.
Open questions: is Kochi taxi truly 24h for late-night pickups; Trivandrum 10/13 vs 12 seater; Amrita fares; 15 years claim; Trivandrum fares; cancellation rule.
Note: no Monday audit today. Subagent used only to read public pages.

## 2026-12-04 (Fri) - improve day (Taxi Kochi: Thekkady)
Data: seo-data export of 3 Dec (summary covers 24-30 Nov vs 17-23 Nov). No PRs waiting at start.

| Segment | Impr | Clicks | Best keyword | Pos |
|---|---|---|---|---|
| Taxi Kochi | 109 / 39 | 0 / 0 | amrita distance 9.7; main terms 77 | |
| Tempo Kochi | 0 / 1 | 0 / 0 | - | - |
| Taxi Trivandrum | 27 / 28 | 0 / 0 | trivandrum airport cab services 71.8 | 85.6 before |
| Tempo Trivandrum | 8 / 24 | 0 / 0 | tempo traveller in trivandrum 20.7 | |

Enquiries: whatsapp_click 99 vs 92; calls 13 vs 21; form_start 26 vs 40; organic sessions 48.
Experiments: none due (first 17 Dec).
Done: PR #61 https://github.com/tourwithanand/tourwithanand-com/pull/61 - Thekkady page (route_extras.yml key thekkady).
Note: Thekkady has zero GSC impressions - low-evidence pick; best-impression route pages are Amrita (done) and abad-plaza (7.4 pos, 10 impr).
Open questions: real Kochi-Thekkady drive time; Trivandrum 10/13 vs 12 seater; Trivandrum fares; Amrita fares; 15 years claim; cancellation rule.

## 2026-12-05 (Sat) - new content day (Tempo Trivandrum)
Data: seo-data export of 4 Dec (summary covers 25 Nov-1 Dec vs 18-24 Nov). No PRs waiting at start.

| Segment | Impr | Clicks | Best keyword | Pos |
|---|---|---|---|---|
| Taxi Kochi | 127 / 41 | 0 / 0 | amrita distance 8.7; main terms 76 | |
| Tempo Kochi | 2 / 1 | 0 / 0 | - | - |
| Taxi Trivandrum | 29 / 27 | 0 / 0 | cab services 71.7 | |
| Tempo Trivandrum | 7 / 23 | 0 / 0 | tempo traveller in trivandrum 20.7 | |

Enquiries: whatsapp_click 99 vs 92; calls 13 vs 21; form_start 26 vs 40; organic sessions 48.
Experiments: none due (first 17 Dec). Learnings: none yet.
Done: PR #63 https://github.com/tourwithanand/tourwithanand-com/pull/63 - Kanyakumari tempo guide + 3 links. Facts checked: Rock Memorial 8-4 (district site), Padmanabhapuram Palace closed Mondays (palace site), 90-100 km.
Open questions: Trivandrum fares; Amrita fares; 15 years claim; cancellation rule; does a 13 seater exist.
Note: no Monday audit today. Tempo Kochi still ~0 impressions: tempo airport page improve day Sun 6 Dec.

## 2026-12-05 (Sat) - EVENING run - Taxi Trivandrum airport (improve)
Earlier today: morning = Tempo Trivandrum (#63/#64), midday = organic tracking #65 + Cowboy links #66 (Kochi). All merged; 0 PRs waiting at start.
Done: PR #67 https://github.com/tourwithanand/tourwithanand-com/pull/67 - /trivandrum-airport-taxi/: quick answer + USP, "what to send" section, richer WhatsApp prefill + data-loc, related links, Tripadvisor link, 2 FAQs (+JSON-LD). No fares added (none in _data for Trivandrum).
Open: Trivandrum taxi fares still unknown - "from" price would help CTR.

Update: Anand said 'Merge 67'; merged (squash) 5 Dec evening. Next: Request indexing for https://tourwithanand.com/trivandrum-airport-taxi/.

## 2026-12-06 (Sun) - MORNING run - improve day (Tempo Kochi)
Data: seo-data export of 5 Dec (still summary of 26 Nov-2 Dec vs 19-25 Nov; GSC lags). No PRs waiting at start.

| Segment | Impr (this/last) | Clicks | Best |
|---|---|---|---|
| Taxi Kochi | 139 / 47 | 0 / 0 | amrita distance 8.2-10.5; main terms ~76 |
| Tempo Kochi | 2 / 0 | 0 / 0 | - |
| Taxi Trivandrum | 26 / 30 | 0 / 0 | cab services 71.7 |
| Tempo Trivandrum | 7 / 24 | 0 / 0 | trivandrum tempo traveller 16.5 |
| Foreign tours | not split in summary; kerala-tours-from-uk 12 impr (pos 56), aarupadai-bangalore 11 (pos 20) | 0 | - |

Enquiries: whatsapp_click 99 vs 87; form_start 23 vs 43; calls 9 vs 21; organic sessions 31 (channel split file not on seo-data yet).
Experiments: none due (first 17 Dec).
Done: PR #70 https://github.com/tourwithanand/tourwithanand-com/pull/70 - /tempo-traveller-kochi-airport/ quick answer, what-to-send, related links, 2 FAQs, breadcrumb schema.
Open questions: Trivandrum fares; Amrita fares; cancellation rule; Trivandrum airport photos (ask after 7 Dec).
Note: Sunday - Claude usage check reminder sent. No Monday audit today.

Update: Anand said "Merge 70"; merged (squash) 6 Dec. Next: Request indexing for https://tourwithanand.com/tempo-traveller-kochi-airport/.

## 2026-12-06 (Sun) - MIDDAY run - Part B (Bangalore arrival + Hampi, new content)
Earlier today: morning = Tempo Kochi (#70, merged). 0 PRs waiting at start.
Done: PR #71 https://github.com/tourwithanand/tourwithanand-com/pull/71 - guide /blog/bangalore-airport-to-hampi-private-car/ + link on /south-india-tours/.
Facts used: ~340-350 km, 6-8 h Bangalore city to Hampi (hampi.in, Rough Guides, Savaari); Hospet ~13 km from Hampi; best season winter-spring (Savaari).
Open: UNESCO page (whc.unesco.org/en/list/241) could not be fetched - Hampi UNESCO status rests on search hit + site's own map; verify. Opening hours/tickets not stated.

Update: Anand said "Merge 71"; merged (squash) 6 Dec midday. Next: Request indexing for https://tourwithanand.com/blog/bangalore-airport-to-hampi-private-car/ . UNESCO wording for Hampi still to be verified on whc.unesco.org.

## 2026-12-06 - Anand request: new UNESCO map of South India
PR #72 https://github.com/tourwithanand/tourwithanand-com/pull/72 - new map image replaces old on homepage + Hampi guide. UNESCO list checked on whc.unesco.org/en/statesparties/in (Hampi confirmed, 1986). Gingee Fort (Maratha Military Landscapes, 2025) from Wikipedia only. Goa churches left out. Waiting for "merge 72".

Update 6 Dec: Anand sent 4 Gemini maps (TN, Kerala, UNESCO, Karnataka); PR #72 now uses them site-wide (homepage, south-india-tours, blog index, Hampi guide, 4 posts). Flaws listed in PR body (duplicate pin 9 on UNESCO map etc.). Waiting for 'merge 72'.

Update: Anand said 'Merge 72'; merged (squash) 6 Dec. New maps live on homepage, south-india-tours, blog index, Hampi guide, 4 posts. Open: fix UNESCO map duplicate pin 9 (offered to Anand).

Update 6 Dec: Anand sent 3 banners (Pamba, Kochi airport taxi, Tempo Kochi). Used in PR (seo-page-banners): strips on /taxi/kochi-airport/ and /sabarimala-taxi-kochi-airport/, replaced top banner on /tempo-traveller-rentals-kochi-kerala/. Waiting for merge.

Update: Anand said 'Merge 73'; merged (squash) 6 Dec. Banners live on /taxi/kochi-airport/, /sabarimala-taxi-kochi-airport/, /tempo-traveller-rentals-kochi-kerala/. Next: Request indexing for those 3 URLs.

Update 6 Dec: Anand asked for banners in the HERO. PR #74 (seo-hero-banners): Kochi airport taxi + Sabarimala hero replaced by the banners (strips removed); tempo rentals already had it at top. Waiting for 'merge 74'.

Update: Anand said 'Merge 74'; merged (squash) 6 Dec. Hero banners live on /taxi/kochi-airport/ and /sabarimala-taxi-kochi-airport/. Next: Request indexing for both.

## 2026-12-06 (Sun) - EVENING run - Taxi Kochi / Sabarimala (improve)
Earlier today: morning Tempo Kochi (#70), midday Hampi (#71), plus Anand's map/banner PRs (#72-74); all merged, 0 waiting at start.
Done: PR #75 https://github.com/tourwithanand/tourwithanand-com/pull/75 - /blog/how-to-book-sabarimala-direct/: 'spot booking time' section + FAQ (no official counter times found; none stated; darshan 3-13h, 15-23h from DT Next, flagged confirm), USP, what-to-send, richer WhatsApp prefill.
Before: page 28d 43 impr / pos 7.5 / 0 clicks; 'erumeli spot booking time' 17 impr pos 7.5.
Waiting for 'merge 75'.

## 2026-12-07 (Mon) - MORNING run - Monday audit + Tempo Kochi route pages (fix)
Data: seo-data export of 6 Dec (still weeks 27 Nov-3 Dec vs 20-26 Nov; GSC lags). 1 PR waiting at start (#75 Sabarimala booking guide).
Impressions this/last: Taxi Kochi 140/56, Tempo Kochi 4/0, Taxi Trivandrum 26/32, Tempo Trivandrum 11/24; all 0 clicks. Foreign tours: kerala-tours-from-uk 10 impr (pos 41.6), usa 8 (pos 53.1), private-driver-kerala 2.
Enquiries: whatsapp_click 85 vs 90; form_start 21 vs 40; calls 10 vs 20. ORGANIC SEARCH enquiries 13 vs 17 (organic sessions 25). Paid still drives most (71 of 85 WA clicks). AI Assistant channel: 1 WA click, 3 sessions on /private-driver-kerala.
Audit (Monday): no broken pages. Real: tempo_page layout gave generic hero + schema text; 3 tempo routes had no description; price FAQ said "9 to 26 seater" (unconfirmed). 2 pairs of taxi route pages share descriptions (Deshadan/Lemon Tree; Kumily/Cardamom County) - to fix later. _tours/ pages lack title but are not output. JSON-LD "errors" were Liquid false positives.
Weekly SERP check: kochi airport taxi, trivandrum airport taxi = Uber, Sixt, MakeMyTrip, aggregators (atobtransfer, city-airport-taxis, hurryupcabs, gobytaxi) - authority problem, no small direct operator. Part B (Tamil Nadu temple tour Chennai): Viator-style listings (aaa tripcanvas, onthegotours, daytrip, toursbylocals) - marketplace listings dominate.
Done: PR #77 https://github.com/tourwithanand/tourwithanand-com/pull/77 - tempo route layout + 3 descriptions + USP FAQ. No full Jekyll build (not installed).
Open: Trivandrum fares; Amrita fares; cancellation rule; Trivandrum airport photos (ask again).

Update: Anand said 'Merge 77'; merged (squash) 7 Dec. Next: Request indexing for https://tourwithanand.com/tempo-traveller/kochi-to-munnar/ (also alleppey, thekkady).

Update: Anand said 'Merge 75'; merged (squash) 7 Dec. Next: Request indexing for https://tourwithanand.com/blog/how-to-book-sabarimala-direct/ .

## 2026-12-07 - Anand photos: Sabarimala real trips
PR #78 https://github.com/tourwithanand/tourwithanand-com/pull/78 - "Real Sabarimala trips" section with 3 photos on /sabarimala-taxi-kochi-airport/. Waiting for 'merge 78'. Experiment: no ranking target (trust/conversion); watch Sabarimala page enquiries (organic + paid) before/after.

Update: Anand said 'merge 78'; merged (squash) 7 Dec. Next: Request indexing for https://tourwithanand.com/sabarimala-taxi-kochi-airport/ .

## 2026-12-07 (Mon) - MIDDAY run - Part B (Chennai arrival + Tamil Nadu temples, new content)
Earlier today: morning = Tempo Kochi routes (#77 merged), plus #75, #78 merged. Midday run first failed (shell classifier errors), Anand asked to retry; done 13:00-13:40 IST. Open SEO PRs at start: 0 (#79 is an ads tag PR, not SEO).
Done: PR #80 https://github.com/tourwithanand/tourwithanand-com/pull/80 - guide /blog/chennai-airport-tamil-nadu-temple-tour-private-car/ + links from /south-india-tours/ and the Hampi guide.
Facts: UNESCO list 250 (Great Living Chola Temples: Thanjavur, Gangaikondacholapuram, Darasuram; Thanjavur 1987 per ASI) and list 249 (Mahabalipuram) read on whc.unesco.org; Chennai-Mahabalipuram ~58 km/1.5 h (Savaari); Chennai-Thanjavur 292 km, Trichy-Thanjavur 56, Madurai-Thanjavur ~170 (Trawell, bus table 190). Madurai/Rameswaram NOT called UNESCO. Mahabalipuram inscription year and 2004 extension year not stated (not read in English text).
Lesson: do not `git add -A` in the repo root while mem/ worktree sits inside it (embedded repo got into PR; fixed in a follow-up commit). Use explicit paths.
Waiting for 'merge 80'.

Update: Anand said 'Merge 80'; merged (squash) 7 Dec. Next: Request indexing for https://tourwithanand.com/blog/chennai-airport-tamil-nadu-temple-tour-private-car/ .

## 2026-12-07 (Mon) - EVENING run - Tempo Trivandrum airport (improve)
Earlier today: morning Tempo Kochi routes (#77), midday Chennai/Tamil Nadu temples (#80), both merged. 0 SEO PRs waiting at start (#79 is an ads tag PR).
Done: PR #81 https://github.com/tourwithanand/tourwithanand-com/pull/81 - /tempo-traveller-trivandrum-airport/: USP in quick answer, "what to send" paragraph + richer WhatsApp prefill, 2 FAQs (+JSON-LD), schema description.
Before: 'tempo traveller in trivandrum' 21 impr pos 23.2, 'trivandrum tempo traveller' 19 impr pos 25.3, 0 clicks (28d).
Waiting for 'merge 81'.

Update: Anand said 'Merge 81'; merged (squash) 7 Dec evening. Next: Request indexing for https://tourwithanand.com/tempo-traveller-trivandrum-airport/ .


## 2026-12-08 (Tue) - MORNING run - new content day (Taxi Trivandrum)
Data: seo-data export of 7 Dec (28 Nov-4 Dec vs 21-27 Nov). 0 SEO PRs waiting at start (#79 ads tag PR open).

| Segment | Impr (this/last) | Clicks (queries) | Best position |
|---|---|---|---|
| Taxi Kochi | 140 / 75 | 0 / 0 | amrita distance 5.8 |
| Tempo Kochi | 4 / 0 | 0 / 0 | - |
| Taxi Trivandrum | 29 / 29 | 0 / 0 | airport taxi trivandrum 53.5 |
| Tempo Trivandrum | 14 / 20 | 0 / 0 | 12 seater 10 |
| Foreign tour pages | 73 / 47 | 0 / 1 | kerala-tours-from-uk 15.1; top target country UK 17 impr/28d, US 16 |

Organic Search enquiries: 9 vs 21 (WA 7 vs 17, call 2 vs 1, form_start 0 vs 3); organic sessions 20. Small numbers - watch next week, no cause known.
All events: whatsapp_click 85 vs 97; call 12 vs 17; form_start 25 vs 37. AI Assistant: 1 WA click, 3 sessions on /private-driver-kerala/.
Top queries (impr): erumeli spot booking time 67 (8.3), cochin airport taxi 18 (76), honeymoon kochi 16 (49), kochi airport to munnar taxi fare 10 (42).
Top pages by clicks: / 5, amrita route 1, is-kerala-safe 1, about-us 1. Impr but 0 clicks: sabarimala booking guide 120 (8.0), /taxi/kochi-airport/ 88, trivandrum arrival guide 69, tempo TVM 29, uber guide 27 (8.1).
8-20: erumeli spot booking, amrita distance, trivandrum tempo traveller, is ola available.
Experiments: none due (first 17 Dec). Learnings: nothing new.
Done: PR #87 https://github.com/tourwithanand/tourwithanand-com/pull/87 - guide /blog/trivandrum-airport-to-varkala-taxi/ + links (TVM taxi page, arrival guide) + llms.txt. Waiting for 'merge 87'.
Open questions: Trivandrum taxi one-way fares (Varkala first); Trivandrum airport photos.

Update: Anand said 'Merge 87'; merged (squash, ac7e2d2) 8 Dec. Next: Request indexing for https://tourwithanand.com/blog/trivandrum-airport-to-varkala-taxi/ . Experiment score from 29 Dec.

## 2026-12-08 (Tue) - MIDDAY run - Part B (custom tour / guide page, new content)
Earlier today: morning Taxi Trivandrum (#87 merged); Anand also merged #88 (white theme). 0 SEO PRs waiting at start (#79 ads tag PR open). Data: seo-data export of 7 Dec.
Done: PR #89 https://github.com/tourwithanand/tourwithanand-com/pull/89 - guide /blog/custom-south-india-tour-private-driver/ + links from /south-india-tours/ and /private-driver-kerala/ + llms.txt (USP, pickup airports, guide terms). Waiting for 'merge 89'.
Note: whc.unesco.org/en/list/241 fetch not approved in time; linked the statesparties/in page verified on 6 Dec.
Open question (for a later morning report): are the claims on /private-driver-kerala/ (English-speaking drivers; tolls, parking, driver allowance included) correct for tours outside Kerala? Not repeated on the new guide.

Update: Anand said 'Merge 89'; merged (squash, 1489a8d) 8 Dec. Next: Request indexing for https://tourwithanand.com/blog/custom-south-india-tour-private-driver/ . Experiment score from 29 Dec.

## 2026-12-08 (Tue) - EVENING run - Taxi Kochi / Sabarimala (improve)
Earlier today: morning Taxi Trivandrum (#87), midday Part B custom tour (#89); both merged. 0 SEO PRs waiting at start (#79 ads tag PR open). Data: export for 29 Nov-5 Dec; Organic Search enquiries 8 vs 23.
Done: PR #90 https://github.com/tourwithanand/tourwithanand-com/pull/90 - /blog/kochi-airport-to-sabarimala-pilgrimage-taxi/: short answer + USP + fare from data, nearest-airport section (Kerala Tourism), quote checklist, 2 FAQs, BreadcrumbList, title/description, tracked WhatsApp. No Jekyll build. Waiting for 'merge 90'; then Request indexing for that URL.
Note: /taxi/kochi-airport-to-sabarimala-pamba/ points its canonical to the main Sabarimala page (owner decision 25 Nov) - do not spend SEO work on it.
Open question (a later morning report): older claims on this blog - 15 years experience, Brahmin family, drivers speak Hindi/Tamil/English/Malayalam, buses available - still correct? Not in facts.md; not repeated in new text.

Update: Anand said "Merge 90" (live); merged (squash, ad282e5) 8 Dec evening, Pages build succeeded. Next: Request indexing for https://tourwithanand.com/blog/kochi-airport-to-sabarimala-pilgrimage-taxi/ . Experiment score from 29 Dec.

## 2026-12-09 (Wed) - MORNING run - improve day (Tempo Kochi)
Data: seo-data export of 8 Dec (29 Nov-5 Dec vs 22-28 Nov). 0 SEO PRs waiting at start (#79 ads tag PR open).

| Segment | Impr (this/last) | Clicks | Best position |
|---|---|---|---|
| Taxi Kochi | 141 / 85 | 0 / 0 | amrita distance 8.1 |
| Tempo Kochi | 5 / 0 | 0 / 0 | tempo traveller rent in kochi ~45 (28d) |
| Taxi Trivandrum | 26 / 30 | 0 / 0 | airport taxi trivandrum 53.5 |
| Tempo Trivandrum | 18 / 16 | 0 / 0 (page: 1 click) | 12 seater 10 |
| Foreign tour pages | 71 / 53 | 1 / 0 | kerala-tours-from-uk 5.5 (6 impr); top target country UK 20 impr/28d, US 19 |

Organic Search enquiries: 8 vs 23; organic sessions 22. All events: WA 87/95, call 11/18, form_start 23/33.
Top queries: erumeli spot booking 69 (8.4), cochin airport taxi 18 (76), honeymoon kochi 15, munnar taxi fare 10, munnar taxi 9.
Top pages by clicks: / 8, then amrita, tempo TVM, is-kerala-safe, aarupadai-veedu (Kochi) 1 each. Impr with 0 clicks: sabarimala booking guide 146 (8.1), /taxi/kochi-airport/ 83, TVM arrival guide 69, uber guide 54 (7.5).
8-20: erumeli spot booking, amrita distance (2), trivandrum tempo traveller, tempo on rent trivandrum.
Experiments: none due (first 17 Dec).
Done: PR #91 https://github.com/tourwithanand/tourwithanand-com/pull/91 - /tempo-traveller-rentals-kochi-kerala/: short answer + USP, rent guide with Sabarimala tempo fares from _data, size + quote checklist, 4 FAQs, Service/FAQPage/BreadcrumbList, tracked WhatsApp prefill, llms.txt. Waiting for 'merge 91'.
Check: python-liquid render (rubygems blocked, no Jekyll build); JSON-LD parsed; 390px screenshot.
Open questions: are "years of accident-free experience" and "valid interstate permits" (older text on rentals page) correct?
Midday today: Part B (Italy page or UNESCO sites by road). Evening: Alleppey taxi route page (planned improve) or Trivandrum taxi.

Update: Anand said 'Merge 91'; merged (squash, 229c96f) 9 Dec, Pages deployment succeeded. Next: Request indexing for https://tourwithanand.com/tempo-traveller-rentals-kochi-kerala/ . Experiment score from 30 Dec.

## 2026-12-09 (Wed) - MIDDAY run - Part B (Italy country page, new content)
Earlier today: morning Tempo Kochi (#91 merged). 0 SEO PRs waiting at start (#79 ads tag PR open).
Done: PR #92 https://github.com/tourwithanand/tourwithanand-com/pull/92 - /kerala-tours-from-italy/ (new data entry + page), Italy links in footer, tour layout, /private-driver-kerala/, custom-tour guide, llms.txt. Waiting for 'merge 92'; then Request indexing for https://tourwithanand.com/kerala-tours-from-italy/ .
Note: Flights wording cautious (connect once, check schedules). No Jekyll build; YAML parsed.

Update: Anand said 'merge 92'; merged (squash, 0d067c5) 9 Dec. Next: Request indexing for https://tourwithanand.com/kerala-tours-from-italy/ . Experiment score from 30 Dec.

Update: Anand confirmed indexing requested for /kerala-tours-from-italy/ (9 Dec). Do not repeat this task.

Extra (9 Dec, live chat): PR #93 Tripadvisor review on /about-us/ (approved by Anand). Anand said 'merge 93'; merged (squash). Next: Request indexing for https://tourwithanand.com/about-us/ . Foreign-lead backlog: UNESCO sites by road, Munnar page, Kerala from Bangalore, solo/women safety, how a private driver tour works, UK/USA upgrades, Tamil Nadu temple routes. Open: raise runs to 5/day? exact registered name spelling.

Update: Anand confirmed indexing requested for /about-us/ (9 Dec). Do not repeat.

## 2026-12-09 (Wed) - EVENING run - Taxi Kochi (Alleppey route page, improve)
Earlier today: morning Tempo Kochi (#91), midday Part B Italy (#92), #93 about-us; all merged. 0 SEO PRs waiting at start (#79 ads tag open).
Done: PR #94 https://github.com/tourwithanand/tourwithanand-com/pull/94 - /taxi/kochi-airport-to-alleppey/: title (85 km, 2.5 hours), description with USP, quick answer, 4 sections, 6 FAQs, 7 links via route_extras.yml. Waiting for 'merge 94'; then Request indexing for https://tourwithanand.com/taxi/kochi-airport-to-alleppey/ .
Note: no fares written in text (fare table from _data). No Jekyll build; YAML parsed.

Update: Anand said "Merge 94"; merged (squash, 4b0c9e5) 9 Dec. Next: Request indexing for https://tourwithanand.com/taxi/kochi-airport-to-alleppey/ . Experiment score from 30 Dec.

Extra (9 Dec, live chat): Anand asked for all Sabarimala keyword pages and blogs at once. PR #95 https://github.com/tourwithanand/tourwithanand-com/pull/95 (7 guides) and PR #96 https://github.com/tourwithanand/tourwithanand-com/pull/96 (3 pickup pages) opened. Waiting for 'merge 95' and 'merge 96'; then Request indexing for the new URLs.

Update: Anand said "Merge 96"; merged (squash, 4117e46) 9 Dec. Next: Request indexing for /sabarimala-taxi-ernakulam-to-pamba/, /sabarimala-taxi-aluva-to-pamba/, /sabarimala-taxi-kochi-to-nilakkal/ . PR #95 still waiting.

Update: Anand confirmed indexing requested for the 3 pickup pages (Ernakulam, Aluva, Kochi-to-Nilakkal) on 9 Dec. Do not repeat. PR #95 still waiting.

Update: Anand said "Merge 95"; merged (squash, dbd3b27) 9 Dec. Next: Request indexing for the hub and guides (7 URLs under /blog/). Follow-up PR links guides to pickup pages.

Update: Anand said "Merge 97"; merged (squash) 9 Dec: guides now link to the 3 pickup pages. No new indexing needed.

Update: Anand confirmed indexing requested for the Alleppey page and the 7 Sabarimala guides (9 Dec). Do not repeat.

Update: Anand said "Merge 98"; merged 9 Dec: Cowboy Dorms wording fixed site-wide ("other business"). No indexing needed.

## 2026-12-10 (Thu) - MORNING run - new content (Tempo Trivandrum)
Data: export of 9 Dec (30 Nov-6 Dec vs 23-29 Nov). 0 SEO PRs waiting at start (#79 ads tag PR open).

| Segment | Impr (this/last) | Clicks | Best position |
|---|---|---|---|
| Taxi Kochi | 139 / 98 | 0 / 0 | amrita distance 5.1 |
| Tempo Kochi | 7 / 0 | 0 / 0 | /tempo-traveller-ernakulam/ page 16.8 |
| Taxi Trivandrum | 34 / 31 | 0 / 0 | airport taxi trivandrum 66.2 |
| Tempo Trivandrum | 26 / 14 | 0 / 0 (page: 1 click) | 12 seater 10 |
| Foreign tour pages | 78 / 61 | 2 / 0 | /kerala-tours-from-uk/ 6.2 (was 73); top target country UK 21 impr/28d, US 20 |

Organic Search enquiries: 6 vs 22 (WA 5 vs 17, call 1 vs 3); organic sessions 23. All events: WA 83/99, call 16/16, form_start 21/33.
Top queries: erumeli spot booking 69 (8.4), cochin airport taxi 16 (76), honeymoon kochi 15, munnar taxi 10, munnar taxi fare 10 (36.8).
Top pages by clicks: / 10, sabarimala booking guide 2, then amrita, tempo TVM, is-kerala-safe 1. Impr with 0 clicks: /taxi/kochi-airport/ 84, uber guide 79 (7.7), TVM arrival guide 76 (18.8).
8-20: erumeli spot booking, tempo TVM queries (3), vandiperiyar spot booking, amrita distance.
Experiments: none due (first 17 Dec).
Done: PR #99 https://github.com/tourwithanand/tourwithanand-com/pull/99 - guide /blog/trivandrum-airport-to-kovalam-poovar-tempo-traveller/ + links (TVM tempo page, TVM taxi page, arrival guide, llms.txt). Waiting for 'merge 99'.
Open question: Trivandrum one-way fares (Kovalam, Varkala, Kanyakumari).
Midday today: Part B (UNESCO sites in South India by road; check whc.unesco.org). Evening: improve a Part A page (e.g. uber guide / TVM arrival guide title - 0 clicks, or tempo Ernakulam pos 16.8).

Update: Anand said "Merge 99"; merged (squash, 6deabf0) 10 Dec, Pages build succeeded. Next: Request indexing for https://tourwithanand.com/blog/trivandrum-airport-to-kovalam-poovar-tempo-traveller/ . Experiment score from 31 Dec.

## 2026-12-10 (Thu) - MIDDAY run - Part B (UNESCO sites by road, new content)
Earlier today: morning Tempo Trivandrum (#99 merged); women ad landing page #100-#103 merged. 0 SEO PRs waiting at start (#79 ads tag open).
Done: PR #104 https://github.com/tourwithanand/tourwithanand-com/pull/104 - guide /blog/unesco-world-heritage-sites-south-india-by-road/ + links. Waiting for 'merge 104'; then Request indexing for that URL.
Checked: UNESCO list (9 South India listings), Gingee via UN India; JSON-LD; links; 390px. No Jekyll build.
Note: the UNESCO map image has two pins numbered 9 (cosmetic; fix when the map is remade). Chennai guide FAQ now mentions Gingee.
Evening: Part A improve (not Tempo Trivandrum).

Update: Anand said "Merge 104"; merged (squash, 1c78fd9) 10 Dec. Next: Request indexing for https://tourwithanand.com/blog/unesco-world-heritage-sites-south-india-by-road/ . Experiment score from 31 Dec.

## 2026-12-10 (Thu) - EVENING run - Taxi Trivandrum (arrival guide, improve)
Earlier today: morning Tempo Trivandrum (#99), midday Part B (#104), both merged. 0 SEO PRs waiting at start (#79 ads tag open).
Done: PR #105 https://github.com/tourwithanand/tourwithanand-com/pull/105 - /blog/trivandrum-airport-arrival-guide/: title/description, USP + top WhatsApp button, station/bus stand/airport drop section, 2 FAQs. Waiting for 'merge 105'; then Request indexing for that URL.
Next (11 Dec improve): uber guide /blog/uber-ola-taxi-kochi-airport/ (106 impr, pos 7.9, 0 clicks) - title/description.

## 2026-12-11 (Fri) - MORNING run - improve day (Part B foreign tours)
Data: export of 10 Dec (1-7 Dec vs 24-30 Nov). SEO PRs open at start: #105 (plus #79 ads tag).

| Segment | Impr (this/last) | Clicks | Best position |
|---|---|---|---|
| Taxi Kochi | 149 / 109 | 0 / 0 | amrita distance 4.5 |
| Tempo Kochi | 8 / 0 | 0 / 0 | /tempo-traveller-ernakulam/ page 16.8 |
| Taxi Trivandrum | 34 / 27 | 0 / 0 | airport taxi trivandrum 66.2 |
| Tempo Trivandrum | 31 / 8 | 0 / 0 (page: 1 click) | 12 seater 10.5 |
| Foreign tour pages | 73 / n.a. | 3 | UK page 6.8; target countries 28d: UK 22, US 21, UAE 10, AU 8 |

Organic Search enquiries: 4 vs 23 (WA 3 vs 18, call 1 vs 3); organic sessions 26. All events: WA 89/95, call 19/16, form_start 18/29. Paid + Referral make up most.
Top queries: erumeli spot booking 69 (8.4), honeymoon kochi 17, cochin airport taxi 16, kochi airport taxi 11, munnar taxi fare 10.
Top pages by clicks: / 10, sabarimala booking guide 2, then amrita, tempo TVM, is-kerala-safe 1. Impr with 0 clicks: uber guide 106 (7.9), /taxi/kochi-airport/ 89, TVM arrival guide 74.
8-20: erumeli spot booking, tempo TVM queries, vandiperiyar spot booking, amrita hospital distance.
Experiments: none due (first 17 Dec). Learnings: nothing new.
Done: PR #106 https://github.com/tourwithanand/tourwithanand-com/pull/106 - foreign-tour pages. Rollout tracker row 2 = In progress, row 18 = Done. consolidation-candidates.md created (3 duplicate pairs, asked Anand). Check: python-liquid render, JSON-LD, links, 390px. No Jekyll build.
Observation to watch: organic enquiries fell 23 -> 4 week on week (mostly /, /taxi/kochi-airport/ in 28d) while organic sessions are ~26; the previous week may be unusual - check next week.
Open questions: houseboat booking arranged by us? Trivandrum one-way fares (open).

Update: Anand said "Merge 105"; merged (squash, b62f375). Next: Request indexing for https://tourwithanand.com/blog/trivandrum-airport-arrival-guide/ . Experiment score 21 days after merge.
Update 11 Dec (live chat): "Merge 106" - merged (squash, f4716b9), Pages build succeeded. Rollout row 2 = Done. Anand confirmed the 3 duplicate pairs; PR #107 opened (redirects), waiting for 'merge 107'. Experiment #106 score from 1 Jan 2027.

Update 11 Dec: "Merge 107" - merged (squash, 60926a3), Pages build succeeded. 3 duplicate pages now redirect. 0 SEO PRs waiting.

## 2026-12-11 (Fri) - MIDDAY run - Part B indirect search (Nilgiri toy train, new content)
Earlier today: morning Part B foreign-tour pages (#106, #107 merged). 0 SEO PRs waiting at start (#79 ads tag open).
Done: PR #109 https://github.com/tourwithanand/tourwithanand-com/pull/109 - guide /blog/ooty-toy-train-by-private-car/ + Ooty taxi route box, UNESCO guide link, llms.txt. Rollout row 5 = In progress (pillar drafted; 2 supporting posts left). Waiting for 'merge 109'.
Checked: JSON-LD, internal links, 390px. No Jekyll build (rubygems blocked). Train times re-check by 1 Mar 2027 (holiday specials end).
Open: confirm driver can meet guests at the other station; we say we do not sell train tickets.
Evening: Part A improve - uber guide title (pos 7.9, 0 clicks). Do not touch Ooty/UNESCO pages again today.

Update 11 Dec: Anand said "Merge 109" - merged (squash, e379ec9), Pages build and IndexNow ping succeeded. Experiment #109 score from 1 Jan 2027. Next: Request indexing for https://tourwithanand.com/blog/ooty-toy-train-by-private-car/ . 0 SEO PRs waiting.

## 2026-12-11 (Fri) - EVENING run - Taxi Kochi (Uber/Ola guide, improve)
Earlier today: morning Part B (#106, #107), midday Part B indirect (#109), all merged. 0 SEO PRs waiting at start (#79 ads tag open).
Done: PR #110 https://github.com/tourwithanand/tourwithanand-com/pull/110. Waiting for 'merge 110'; then Request indexing for https://tourwithanand.com/blog/uber-ola-taxi-kochi-airport/
Checked: JSON-LD, python-liquid render, 390px. No Jekyll build. Uber city page read 11 Dec; Uber airport + CIAL pages did not load (wording unchanged, re-check later).
Note for a later run: the "vs App-Based Cabs" block on /taxi/kochi-airport/ has claims about Ola/Uber (cancellations, hygiene, extra tolls) and "100% guaranteed pickup" with no source in facts.md - ask Anand before rewording.

## 2026-12-12 (Sat) - MORNING run - NEW CONTENT - Taxi Kochi + indirect backlog (houseboat pillar, Rollout row 4)
Data: export of 11 Dec (2-8 Dec vs 25 Nov-1 Dec). Open SEO PRs at start: 0 (#79 ads tag only).
Segments impr (this/last): Taxi Kochi 155/127, Tempo Kochi 7/2, Taxi TVM 38/29, Tempo TVM 41/7; clicks all 0. Site total 2 clicks, 393 impr.
Organic Search enquiries: 3 vs 23 (WA 2 vs 18); organic sessions 22. Paid Search still dominates (WA 59). AI Assistant channel: 3 WA clicks.
Top pages: sabarimala booking guide 241 impr (2 clicks, pos 8.3), uber guide 145 (0 clicks, pos 8.3; title changed in #110), amrita 81 (1 click).
Done: PR #113 https://github.com/tourwithanand/tourwithanand-com/pull/113 - guide /blog/kochi-airport-to-houseboat-jetty-alleppey-kumarakom/ + link from custom-tour guide + llms.txt. Waiting for 'merge 113'; then Request indexing.
Facts: Kerala Tourism pages (houseboat = kettuvallam, facilities, classification Silver/Gold/Diamond Vessel, KIV number displayed). No boarding times stated (no reliable source). Wording: we provide the car, not the houseboat.
Checked: JSON-LD, internal links. No Jekyll build.
Open: do we arrange houseboat bookings? (still unanswered; page says we do not). Rollout row 4 status in the sheet not updated (set to In progress by hand; 2 supporting posts left: below-sea-level Kuttanad farming stop, ferry/boat rides).
Midday: Part B (Chennai/Bangalore side, e.g. temple-route pillar row 7 outline). Evening: Part A improve (Tempo TVM queries pos 17-20, or amrita page pos 8).

Update 12 Dec (live chat): Anand said "Merge 113" - merged (squash, 42bfb23). Next: Request indexing for https://tourwithanand.com/blog/kochi-airport-to-houseboat-jetty-alleppey-kumarakom/ . Experiment #113 score from 2 Jan 2027. 0 SEO PRs waiting.

## 2026-12-13 (Sun) - MORNING run - improve day (Taxi Kochi)
Data: export of 12 Dec (3-9 Dec vs 26 Nov-2 Dec; 3 days old). Open SEO PRs at start: 0 (#79 ads tag only).
Impr (this/last): Taxi Kochi 158/139, Tempo Kochi 7/2, Taxi TVM 44/26, Tempo TVM 42/7; clicks all 0. Site 2 clicks, 412 impr.
Organic Search enquiries: 2 vs 21 (WA 1 vs 18); organic sessions 24. Paid Search WA 60, Referral WA 10, AI Assistant 2.
Top pages: sabarimala booking guide 264 impr (2 clicks, pos 8.6), uber guide 173 (0, pos 8.3), amrita 82 (1), / 9 clicks.
8-20: erumeli spot booking time (8.4, 69), tempo traveller in trivandrum (16.4), trivandrum tempo traveller (20), amrita distance (8.1).
Part B: target-country impressions are small (28d file mostly India); no new learning. Experiments due: none (first 17 Dec).
Done: PR #114 https://github.com/tourwithanand/tourwithanand-com/pull/114 - Munnar fare guide. Waiting for 'merge 114'; then Request indexing for https://tourwithanand.com/blog/kochi-airport-to-munnar-taxi-fare-guide/
Checked: JSON-LD, Liquid shim render, fares vs _data. No Jekyll build. Sunday: no audit.
Open: houseboat booking question (unanswered).

Update 13 Dec (live chat): Anand said "Merge 114" - merged (squash, 8de8913). Next: Request indexing for https://tourwithanand.com/blog/kochi-airport-to-munnar-taxi-fare-guide/ . Experiment #114 score from 3 Jan 2027. 0 SEO PRs waiting.

## 2026-12-13 (Sun) - MIDDAY run - Part B indirect (Chettinad, Tamil Nadu temple route, rollout row 7)
Morning: #114 merged. 0 SEO PRs waiting at start (#79 ads tag only).
Done: PR #115 https://github.com/tourwithanand/tourwithanand-com/pull/115 - guide /blog/chettinad-mansions-private-car-madurai-trichy/ + link from Chennai temple guide + llms.txt. Waiting for 'merge 115'; then Request indexing for the new URL.
Facts: Chettinad = UNESCO Tentative List (ref 5920, 2014), NOT inscribed (Lonely Planet says state declined to pursue). 88 km / 1.5 h Madurai-Karaikudi (CabBazar). Hours/fees not confirmed, page says ask us. Row 7 = In progress (sheet not edited).
Checked: JSON-LD, links. No Jekyll build. Evening: Part A improve (/kochi-airport-taxi-routes/ pos 11, 0 clicks).

Update 13 Dec (live chat): Anand said "Merge 115" - merged (squash, b6f466d). Next: Request indexing for https://tourwithanand.com/blog/chettinad-mansions-private-car-madurai-trichy/ . Experiment #115 score from 3 Jan 2027. 0 SEO PRs waiting.

Update 13 Dec (live chat): #115 gave 404 - post date 13:30 IST was later than build time (~13:03), Jekyll skipped it. LESSON: never date a post later than the current IST time (use an earlier time). Anand asked to merge again; fix PR #116 (date 12:30) merged. Request indexing after the build shows the page.

Update 13 Dec (live chat): Anand confirmed "Indexed done" - indexing requested for /blog/chettinad-mansions-private-car-madurai-trichy/ (page live after #116). Do not repeat this task.

## 2026-12-13 (Sun) - EVENING run - Taxi Kochi (routes hub, improve)
Earlier today: #114, #115/#116 merged. 0 SEO PRs waiting at start (#79 ads tag only).
Done: PR #117 https://github.com/tourwithanand/tourwithanand-com/pull/117 - /kochi-airport-taxi-routes/ answer box, fares, FAQs, links. Waiting for 'merge 117'; then Request indexing for https://tourwithanand.com/kochi-airport-taxi-routes/
Checked: JSON-LD, internal links, fares vs _data. No Jekyll build.

Update 13 Dec (live chat): Anand said "Merge 117" - merged (squash, 4fa290b). Next: Request indexing for https://tourwithanand.com/kochi-airport-taxi-routes/ . Experiment #117 score from 3 Jan 2027. 0 SEO PRs waiting.

## 2026-12-14 (Mon) - MORNING run - Part B (tour pages wording) + Monday audit
Data: export of 13 Dec (4-10 Dec vs 27 Nov-3 Dec). Open SEO PRs at start: #118 (remove latest/ from main) + #79 (ads tag).
Impr (this/last): Taxi Kochi 170/140, Tempo Kochi 8/4, Taxi TVM 44/26, Tempo TVM 44/11; clicks all 0. Site 7 clicks, 431 impr.
Organic Search enquiries 3 vs 13 (WA 2 vs 11, calls 1 vs 2); organic sessions 27. Paid Search WA 56, Referral WA 10, AI Assistant 2.
Part B target countries (28d impr): USA 23, UK 22, UAE 13, Australia 10, Maldives 5; India 745.
Top pages: sabarimala booking guide 260 impr (3 clicks, pos 8.7), uber guide 190 (0, pos 8.5), amrita 90 (1), /taxi/kochi-airport/ 84 (0, pos 58.8), tempo TVM 78 (1, pos 14.7).
Audit: clean (2 duplicate-description route pairs; no broken links/JSON-LD/H1 issues). Consolidation: 7 tour pages with 0 impressions ever, reported.
Done: PR #119 https://github.com/tourwithanand/tourwithanand-com/pull/119 - removed "fixed price"/blanket inclusions wording on tour pages. Waiting for 'merge 119' (and 'merge 118').
SERP check saved in serp-notes.md. Learning: none yet (first scoring 17 Dec).
Open: houseboat booking question; VIP meet & greet wording on tour pages.

Update 14 Dec (live chat): Anand said "Merge 118" - merged (squash, f654004). latest/ data files removed from main (data stays on seo-data). Waiting: #119 ('merge 119'), #79 ads tag.
Update 13-14 Dec: MISTAKE in #117: 11 files from latest/ (seo-data export) were staged by accident and merged to main. Fixed by PR #118 (merged, removes latest/). LESSON: never run `git checkout <branch> -- path` with --work-tree into the repo index; before every commit run `git diff --cached --stat` and check only the intended files. Anand reported "can't see the header" (13 Dec evening) - not caused by #117 CSS as far as code shows; waiting for page/device/screenshot.

Update 14 Dec (live chat): Anand said "Merge 119" - merged (squash). Tour pages now say quote includes what you ask for. No indexing needed (existing pages). 0 SEO PRs waiting (#79 ads tag only).

Update 14 Dec (live chat): Anand confirmed "Requested done" for the 4 URLs listed (see anand-tasks.md). 0 SEO PRs waiting.

## 2026-12-14 (Mon) - MIDDAY run - Part B (Chola temples guide) - memory-only
Open SEO PRs at start: 0 (#79 ads tag only).
Planned: Great Living Chola Temples guide (row 7 supporting). WebFetch (UNESCO, Wikipedia) was blocked and search gave links only, so facts could not be verified -> no PR (quality rule). Outline saved in drafts/chola-temples-guide-outline.md with the sources to open next.
Next: evening = Part A improve (Tempo TVM pos 16-20); Chola guide when a run can fetch sources (try asi.nic.in, trawell).

## 2026-12-14 (Mon) - EVENING run - Part A improve - memory-only (no PR)
Open SEO PRs at start: 0 (#79 ads tag only).
Checked candidates: Amrita page (pos 9.5, "distance" queries; already has answer box, address, FAQs via route_extras, #48) - nothing weak left; Uber/Ola guide (#110, 11 Dec); Varkala guide (2,200 words, buttons, FAQs, 6 days old); Tempo TVM page (#58, #81, #99 all pending score from 21 Dec). No good fact-based item, so no PR (quality rule).
Chola guide: tried fetching UNESCO + Wikipedia again via web-fetch; both refused (PROVENANCE_REQUIRED, permission unanswered in unattended run). Do NOT retry in scheduled runs; facts must come from WebSearch snippets or Anand. Outline stays in drafts/chola-temples-guide-outline.md.
Tomorrow (Tue = NEW CONTENT day): next undone Rollout Tracker row / Part B item that needs no blocked fetch; or Part A "Sabarimala booking guide" (pos 8.7, 204 impr) improve if a fresh angle exists.

## 2026-12-15 (Tue) - MORNING run - Part B indirect (spice/shopping stops, rollout row 6) - new content day
Data: export of 14 Dec (5-11 Dec vs 28 Nov-4 Dec). Open SEO PRs at start: 0 (#79 ads tag only).
Impr (this/last): Taxi Kochi 171/140, Tempo Kochi 10/4, Taxi TVM 59/29, Tempo TVM 46/14; clicks 0/0/0/1. Site 8 clicks, 419 impr.
Organic Search enquiries: 5 vs 9 (WA 3 vs 7, calls 2 vs 2); organic sessions 33. Paid WA 51 (vs 69), calls 14.
Top pages: uber guide 209 impr (1 click, pos 8.3), sabarimala booking guide 204 (3 clicks, pos 8.7), amrita 101 (0, pos 9.5), /taxi/kochi-airport/ 81 (0, pos 57.5), tempo TVM 79 (2 clicks, pos 14.7).
8-20: tempo traveller in trivandrum (16.5), erumeli spot booking time (8.4, 69 impr), amrita distance (8.2).
Part B countries (28d): not re-pulled; see 14 Dec (USA 23, UK 22, UAE 13).
Done: PR #120 https://github.com/tourwithanand/tourwithanand-com/pull/120 - /blog/spice-plantations-and-spice-shopping-stops-kerala-by-car/ (1,100 words, 8 FAQs, links to Thekkady/Munnar/Fort Kochi/custom tour/private-driver/houseboat), inbound link from car-with-driver guide, llms.txt. Waiting for 'merge 120'; then Request indexing for the new URL.
Facts source: Kerala Tourism pages (spice-plantations-kumily, faq spice-plantations, faq spice markets, spice-market-mattancherry) fetched via web-fetch agent - this WORKED today for keralatourism.org (links came from search results). No hours/fees/prices stated. Rollout row 6 = In progress (sheet not edited).
Checked: JSON-LD parsed after Liquid substitution, internal links, post date 05:30 IST (earlier than run). No Jekyll build.
Open: houseboat booking question; 'yes redirect tours' decision; Ola/Uber wording on /taxi/kochi-airport/ before rewording.
Next today: midday = Part B (row 7 temple pillar: Madurai/Rameswaram or Thanjavur; try asi.nic.in / keralatourism-style sources via web-fetch); evening = Part A improve (Tempo TVM pos 16-20 or /taxi/kochi-airport/ 81 impr, 0 clicks).

Update 15 Dec (live chat): Anand said "merge all" - merged #120 (squash, 332eb88). #79 (ads tag, not an SEO PR) left open: not named by him. Next: Request indexing for https://tourwithanand.com/blog/spice-plantations-and-spice-shopping-stops-kerala-by-car/ . Experiment #120 score from 5 Jan 2027. 0 SEO PRs waiting.

## 2026-12-15 (Tue) - MIDDAY run - Part B indirect (Great Living Chola Temples guide, rollout row 7)
Open SEO PRs at start: 0 (#79 ads tag merged earlier).
Done: PR #121 https://github.com/tourwithanand/tourwithanand-com/pull/121 - /blog/great-living-chola-temples-thanjavur-private-car/ (~900 words, 6 FAQs, links from Chennai temple + Chettinad guides, llms.txt). Waiting for 'merge 121'; then Request indexing for the new URL.
Facts: ASI page (asi.nic.in/pages/WorldHeritageCholaTemples) fetched via web-fetch agent = worked. Builders/centuries/features from ASI; Thanjavur-Darasuram 34 km (Trawell, single source). UNESCO page still blocked (PROVENANCE_REQUIRED); 1987/2004 taken from existing site table. Sources conflict on Kumbakonam-Darasuram (3 vs 8 km) and hours -> omitted, page says ask us. Row 7 stays In progress (Madurai/Rameswaram post still to do).
Checked: JSON-LD parsed, internal links, post date 12:30 IST. No Jekyll build.
Next: evening = Part A improve (Tempo TVM or /taxi/kochi-airport/).

Update 15 Dec (live chat): Anand said "merge 121" - merged (squash, f75642c). Next: Request indexing for https://tourwithanand.com/blog/great-living-chola-temples-thanjavur-private-car/ . Experiment #121 score from 5 Jan 2027. 0 SEO PRs waiting.

Update 15 Dec (live chat): Anand confirmed "indexed" - indexing requested for /blog/great-living-chola-temples-thanjavur-private-car/ . Do not repeat this task.

## 2026-12-15 (Tue) - EVENING run - Taxi Kochi / Sabarimala (improve, title only)
Open SEO PRs at start: 0.
Done: PR #122 https://github.com/tourwithanand/tourwithanand-com/pull/122 - /blog/how-to-book-sabarimala-direct/ title+description now lead with "Sabarimala spot booking time (Erumeli, Nilakkal)" (query 69 impr, pos 8.4, 0 clicks). Waiting for 'merge 122'. Existing page, no indexing request needed.
Checked: front matter only, 1 file. Opening time still stated as not found.

Update 15 Dec (live chat): Anand said "Merge 122" - merged (squash, 160afce). Existing page, no indexing request needed. Experiment #122 score from 5 Jan 2027. 0 SEO PRs waiting.

## 2026-12-16 (Wed) - MORNING run - Taxi Trivandrum (improve)
Data: export of 15 Dec (6-12 Dec vs 29 Nov-5 Dec). Open SEO PRs at start: 0.
Impr this/last (clicks): Taxi Kochi 171/141 (0/0), best kochi airport taxi 60.2; Tempo Kochi 12/5 (0/0); Taxi TVM 73/26 (0/0), best 59.7; Tempo TVM 49/18 (1/0), best 10.2; Part B pages (own page grouping) 191/133 (6/2). Site 8 clicks, 464 impr.
Organic Search enquiries 4 vs 8 (WA 2 vs 7, calls 2 vs 1); organic sessions 35. Part B pages, target countries 28d impr: UK 22, USA 19, AUS 9.
Top queries: erumeli spot booking time 69, tempo traveller in trivandrum 38 (28d). Pages with impr, 0 clicks: amrita 102, aravana 97, /taxi/kochi-airport/ 80, TVM arrival guide 68.
Learn: nothing 21 days old yet (first: 17 Dec, #32/#34).
Done: PR #123 https://github.com/tourwithanand/tourwithanand-com/pull/123 - Varkala guide for airport distance searches. Waiting for 'merge 123'. Rollout Tracker rows 4, 6, 7 set to In progress.
Next: midday = Part B (e.g. is-kerala-safe page: pos 15, USA impressions, 0 clicks; or Madurai/Rameswaram post Thu). Evening = Part A improve (Tempo Kochi not touched this week).

Update 16 Dec (live chat): Anand said "Merge 123" - merged (squash, bcc6b88). Next: Request indexing for https://tourwithanand.com/blog/trivandrum-airport-to-varkala-taxi/ . Experiment #123 score from 6 Jan 2027. 0 SEO PRs waiting.

## 2026-12-16 - live chat: Anand's photos and videos
PR #124 (vehicles, Mattancherry photo/video; blurred Urbania rear) and PR #125 (guest photos and meal videos) open, waiting for 'merge 124' / 'merge 125'. Ask: restaurant/shop staff visible in #125 - OK with them?

Update 16 Dec (live chat): Anand said "Merge 124, Merge 125" - both merged (squash). Request indexing not needed for new URLs (existing pages only). 0 SEO PRs waiting.

Update 16 Dec (live chat): Anand said "Merge 126" - merged (squash). 3 tour pages now labelled sample routes. 0 SEO PRs waiting.

## 16 Dec (evening chat)
- PR #127 merged: /blog/visiting-family-in-kerala-airport-pickup/ (first travel-reason page). Anand: request indexing in Search Console. Next: houseboat page (ask whether he books the houseboat).

## 16 Dec (Ahrefs email, crawl 15 Dec, health 97)
- PR #131: sitemap honours sitemap:false, 2 broken tempo links, logo URL. Local build possible with apt jekyll (4.3) + crawl of _site.
- Not reproducible locally: "links to redirect" 52 (ask for Ahrefs export). lp noindex pages are intentional. "Title too long" 115: not an error; shorten only pages with impressions, later.
- 16 Dec: "Merge 131" -> merged. Waiting for Anand: Ahrefs "links to redirect" list.

## 2026-12-16 (Wed) - MIDDAY run (12:53 IST) - Part B (safety guide, improve)
Data: export of 15 Dec. Open SEO PRs at start: 0.
Done: PR #132 https://github.com/tourwithanand/tourwithanand-com/pull/132 - is-kerala-safe guide. Waiting for 'merge 132'. Existing page, no indexing request needed. No new page (4 new travel-reason pages already went live today).
Facts: emergency numbers from GOV.UK India pages and keralatourism.org things-to-note; women's helpline omitted (1090 vs 1091 conflict).
Checked: JSON-LD parsed, internal links vs permalinks, PR diff = 1 file. No Jekyll build.
Note: branch name seo-daily-2026-12-16-midday had been used earlier today (#126); merged its history, no force push. Use a topic suffix next time.
Next: evening = Part A improve, Tempo Kochi.

Update 16 Dec (live chat): Anand said "Merge 132" - merged (squash, d820d7c). Existing page, no indexing request needed. Experiment #132 score from 6 Jan 2027. 0 SEO PRs waiting.

## 2026-12-16 (Wed) - EVENING run (17:53 IST) - Tempo Kochi (Ernakulam page, improve)
Data: export of 15 Dec (7-13 Dec). Open SEO PRs at start: 0.
Done: PR #133 https://github.com/tourwithanand/tourwithanand-com/pull/133 - /tempo-traveller-ernakulam/ (title "for Rent", USP, quote message, 2 real Traveller photos, links, 2 FAQs, llms.txt). Waiting for 'merge 133'. Existing page, no indexing request needed.
Checked: JSON-LD parsed, 11 FAQs = schema, internal links vs permalinks, nothing removed. No Jekyll build.

Update 16 Dec (live chat): Anand said "Merge 133" - merged (squash, cfb879d). Existing page, no indexing request needed. Experiment #133 score from 6 Jan 2027. 0 SEO PRs waiting.

## 2026-12-17 (Thu) - MORNING run - Part B indirect (Madurai-Rameswaram guide, rollout row 7) - new content day
Data: export of 16 Dec (7-13 Dec vs 30 Nov-6 Dec). Open SEO PRs at start: 0.
Impr this/last (clicks), best pos: Taxi Kochi 184/139 (0/0) 58.6; Tempo Kochi 12/7 (0/0) 62.5; Taxi TVM 74/34 (0/0) 57.8; Tempo TVM 52/26 (1/0) 10.7; Part B pages 99/78 (2/2). Site 6 clicks, 482 impr.
Organic Search enquiries 3 vs 6 (WA 2 vs 5, calls 1 vs 1); organic sessions 37. AI Assistant: WA 7 vs 1, calls 2 vs 0. Paid WA 37 vs 66.
Target countries (28d impr, all queries): USA 39, UK 25, UAE 16, AUS 10.
Learn: #32/#34 NO CHANGE on clicks (learnings.md). #37/#39 due 18 Dec.
Done: PR #134 https://github.com/tourwithanand/tourwithanand-com/pull/134 - waiting for 'merge 134'; then Request indexing for https://tourwithanand.com/blog/madurai-rameswaram-temple-tour-private-car/
Facts: Tripunder, Trawell, TN Tourism, DT Next (14 Oct 2026 temple phone rule: phones allowed if switched off, photos banned), Wikipedia, Pleasant Tours. web-fetch agent worked. JSON-LD parsed, links checked, no Jekyll build.
Questions: houseboat booking? Periyar tickets/boat rides?

Update 17 Dec (live chat): Anand said "Merge 134" - merged (squash, 564a4b5), Pages deploy succeeded. Next: Request indexing for https://tourwithanand.com/blog/madurai-rameswaram-temple-tour-private-car/ . Experiment #134 score from 7 Jan 2027. 0 SEO PRs waiting. Rollout row 7 (temple pillar) complete.

Update 17 Dec (live chat): Anand confirmed indexing requested for the Madurai-Rameswaram guide (#134).

## 2026-12-17 (Thu) - MIDDAY run (12:53 IST) - Part B Hampi (improve)
Data: export of 17 Dec (8-14 Dec). Open SEO PRs at start: 0.
Done: PR #135 https://github.com/tourwithanand/tourwithanand-com/pull/135 - Bangalore airport to Hampi guide (airport distance, car/train/bus/flight table, flight FAQ). Waiting for 'merge 135'. Existing page, no indexing request needed.
Facts: Evolve Back Hampi (BLR airport 368 km, 5.5 h, to resort), hampi.in (trains, Vittala same-day ticket), Rome2Rio. Ticket prices/hours left out (sources conflict).
Checked: JSON-LD parsed, 8 FAQs = schema. No Jekyll build.
Next: evening = Part A improve (Tempo Kochi: /tempo-traveller-aluva/).

Update 17 Dec (live chat): Anand said "Merge 135" - merged (squash, de3557a). Existing page, no indexing request needed. Experiment #135 score from 7 Jan 2027.

## 2026-12-17 (Thu) - EVENING run (17:53 IST) - Tempo Kochi (Aluva page, improve)
Data: export of 17 Dec. Open SEO PRs at start: 0.
Done: PR #136 https://github.com/tourwithanand/tourwithanand-com/pull/136 - /tempo-traveller-aluva/. Waiting for 'merge 136'. Existing page, no indexing request needed.
Checked: 12 FAQs = JSON-LD, links, 15/15 WhatsApp+call links have data-loc. No Jekyll build.
Follow-ups: Ernakulam tempo page still says tolls/parking/allowance "included" (soften per 9 Dec). tempo-traveller-side.webp (Kochi airport tempo page + 3 posts) shows a "Rainbow" sticker - possibly another operator's name; ask Anand whether to blur (not used on Aluva).

Update 17 Dec (live chat): Anand said "Merge 136" - merged (squash, fa48324). Existing page, no indexing request needed. Experiment #136 score from 7 Jan 2027. 0 SEO PRs waiting.

## 2026-12-18 (Fri) - MORNING run - Tempo Trivandrum (improve)
Data: export of 17 Dec (8-14 Dec; no newer export). Open SEO PRs at start: 0.
Impr this/last (clicks): Taxi Kochi 174/149 (0/0); Tempo Kochi 12/8 (0/0); Taxi TVM 96/34 (0/0); Tempo TVM 56/31 (1/0). Site 6 clicks, 516 impr.
Organic Search enquiries 3 vs 4 (WA 2 vs 3, call 1 vs 1); organic sessions 36. AI Assistant WA 7 vs 1. Paid WA 25 vs 70.
Learn: #37 = #32 NO CHANGE; #39 NO DATA (404 count not exported).
Done: PR #137 https://github.com/tourwithanand/tourwithanand-com/pull/137 - Tempo TVM page. Waiting for 'merge 137'. Existing page, no indexing request.
Checked: JSON-LD parsed, 15 FAQs = schema, links. No Jekyll build.
Open questions: houseboat booking; Periyar tickets; Rainbow sticker on tempo side photo; redirect-tours decision.

Update 18 Dec (live chat): Anand said "Merge 137" - merged (squash, c5c73da). Existing page, no indexing request needed. Experiment #137 score from 8 Jan 2027. 0 SEO PRs waiting.
