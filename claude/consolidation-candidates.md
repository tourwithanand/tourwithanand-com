# Consolidation candidates (never act without Anand's explicit OK in a live chat)

Updated 11 Dec 2026. Data window is short: Search Console weekly page exports 18 Nov - 7 Dec only (not 90 days).
170 of 179 _taxi_routes pages had under 5 impressions in every week and no click, so numbers alone cannot pick;
start with true duplicates. Impressions/clicks for all pages below: 0 / 0.

| Priority | Page to fold in | Into | Why | Suggestion | Status |
|---|---|---|---|---|---|
| 1 | /taxi/kochi-airport-to-forte-kochi/ | /taxi/kochi-airport-to-fort-kochi/ | Same place, misspelt; same 45 km / 1 h 30 | 301-style redirect | APPROVED 11 Dec ("Yes they are duplicate") - DONE, PR #107 merged 11 Dec |
| 2 | /taxi/kochi-airport-to-ernakulam-south-railway/ (35 km, 1 h) | /taxi/kochi-airport-to-ernakulam-junction/ (30 km, 50 min) | Same station (Ernakulam Junction = South); two different distances | redirect; Anand to confirm right distance | APPROVED 11 Dec ("Yes they are duplicate") - DONE, PR #107 merged 11 Dec |
| 3 | /taxi/kochi-airport-to-holiday-inn-cochin/ (28 km) | /taxi/kochi-airport-to-holiday-inn-kochi/ (30 km) | Looks like the same hotel - NOT confirmed | redirect if same hotel | APPROVED 11 Dec ("Yes they are duplicate") - DONE, PR #107 merged 11 Dec |

Check on Monday 14 Dec: more duplicates; _tour_packages with no impressions.

Also known duplicate pairs (already hidden from the route table in airport_fares.yml; not yet asked): lulu-mall -> lulu-mall-kochi; taj-malabar-resort -> taj-malabar.

## Check 14 Dec 2026 (Monday) - _tour_packages (13 pages; history 27 Nov-13 Dec only, 17 days)
Pages with 0 impressions and 0 clicks in every export: 3-day-kerala-transit, 4-day-kerala-backwaters-tour, 5-day-coastal-escape, 7-day-kerala-culture-heritage, 7-day-kerala-wildlife, 7-day-north-kerala-wayanad, 7-day-nri-group-tour (all under /south-india-tours/). Each is a fixed-day "package" page, which does not match Anand's "custom tours, no fixed packages" rule. Keep: 7-day-luxury-kerala-honeymoon (35 impr, pos ~56), 5-day-kerala-family-package and 6-day-ayurveda-wellness (1 impr each), and the two aarupadai-veedu pages (they get impressions/clicks).
Suggestion (needs Anand's yes in chat): top 3 = 3-day-kerala-transit, 5-day-coastal-escape, 7-day-nri-group-tour -> 301 to /south-india-tours/ (or /private-driver-kerala/). Alternative: keep them and relabel as "sample route ideas".
Status: reported 14 Dec - waiting for Anand.
Technical audit 14 Dec: 2 pairs of route pages share a meta description (deshadan-backwater-resort / lemon-tree-vembanad; kumily-town / cardamom-county). No broken internal links, no invalid JSON-LD, no multi-H1.

16 Dec (Anand, "Do best way" on redirect vs keep): chose KEEP and label the 3 tour pages as sample routes (PR #126). No redirect. Do not ask about redirecting these 3 again.
