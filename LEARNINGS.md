# Learnings log

The agent appends one entry per run, newest at the bottom. Each entry covers what it observed, what it changed (with rule versions) and what to check next time. People at Jocate can add entries too: mark them `(human)`.

## 2026-11-16 (setup)
- System created. Rules v1.0.0 cover 47 counties, about 40 town aliases, common units (t, lorry loads, bags, m³) and lead scoring.
- Assumptions to verify against real data: lorry load ≈ 10 t, bag ≈ 50 kg, stacked m³ of seasoned wood ≈ 0.45 t.
- Next: once real submissions arrive, check whether supplier quantities in "trees" or "acres" need a tonnage estimate rule.

## 2026-11-16 (W46 run)
- Observed: report 2026-W46 has 0 submissions (0 all-time); weekly ETL ran once on rules v1.0.0 with all-zero counts. No prior report to compare.
- Changed: nothing; rules stay at v1.0.0 (no evidence).
- Next: check for first real submissions, unmatched county/unit values, and the reject/flag rate.
## 2026-11-16 Prospecting (2026-W47)
- First run. Hotspots: nairobi, thika-ruiru. Sectors: food/beverage, paper/packaging, hospitals. Added 8 prospects (0 refreshed, pipeline was empty).
- Worked: queries combining "biomass boiler" + company name; Unilever/AKUH/Kapa gave documented fuels. Company UNGC/sustainability reports are good fuel evidence.
- Wasted time: page fetches were blocked by network policy (standardmedia, capitalfm, company sites), so everything rests on search summaries; most confidence is low. Aggregator tender searches returned only expired notices.
- Insight: boiler-as-a-service (Lean Energy) is a competitor and channel; already-biomass users (Kapa, AKUH, Unilever boilers) are supply-side prospects.
- Next week: nakuru-naivasha and athi-river; dairy, textiles, packaging; verify fuels for the low-confidence set; check the Nakuru dairy/juice plant sale.

## 2026-11-16 Prospecting (2026-W47, second run)
- Hotspots: nakuru-naivasha, athi-river. Sectors: feed, food, edible oil, chemicals. Added 8 prospects, refreshed 6 (pipeline now 16).
- Worked: "<town> factory expansion 2026" queries (De Heus, Crown Paints), NEMA ESIA PDFs and KDC pages as near-primary sources.
- Wasted time: "<company> boiler fuel" queries returned nothing for Athi River and Nakuru firms; page fetches are still blocked, so 6 of 8 new prospects are low confidence and fuel is unverified.
- Next week: central-tea-dairy and eldoret; check Ken Meat, KTDA tenders; verify fuels for low-confidence records once fetch access is allowed.

## 2026-11-16 Prospecting (2026-W47, third run)
- Hotspots: central-tea-dairy, eldoret. Sectors: dairy, tea, textiles, hospitals (+ Nakuru beverage follow-up). Added 7 prospects, refreshed 7, closed 1 (Gertrude's: biomass run by Lean Energy). Pipeline now 23.
- Worked: acquisition news (VBL/Varun bought the Nakuru plant with a listed boiler), dairy trade sites (Dairy Business MEA, FoodBev) with dates, KTDA tenders page for the firewood-tender check.
- Wasted time: "<company> boiler" queries for dairies, tea factories and Eldoret firms returned nothing; Nation and Kenyan Wall Street fetches give 403; Business Daily dairy pages are old (2011, 2015).
- Insight: KTDA tea factories are shifting to electricity, briquettes and gasification, so tea firewood demand is shrinking; dairies and beverage plants are the better Tier A targets.
- Next week: kericho-tea and limuru; verify fuel for VBL, Meru Dairy, New KCC; refresh Kentegra, Crystal Chillers, Kevian, Brookside, EAPM.

## 2026-11-20 Prospecting (2026-W47, fourth run)
- Hotspots: kericho-tea, limuru. Sectors: tea, dairy, sugar, food. Added 5 prospects (Browns Plantations, Nandi Creameries, Proctor & Allan, Chebango, West Valley Sugar), refreshed 10. Pipeline now 28 (1 closed).
- Worked: Food Business MEA and Dairy Business MEA for dated expansion facts; KTDA autonomy news (Aug 2026) as a signal that factories may buy fuel separately; fetching the primary article to check a search-summary claim.
- Wasted time: "<company> boiler" queries for Limuru and Kericho firms; job adverts are 2017-dated; a search summary claimed Limuru firms had switched to firewood but the cited article did not say so, so it was left out. Tender searches only returned past-deadline notices.
- Insight: tea estates such as Finlays self-supply wood, and sugar mills self-supply bagasse, so they score high on the rubric but are weak real buyers. Consider capping heat score or adding a "self-supplied" flag.
- Next week: kisumu-west and mombasa; sugar, ethanol, edible oil, port food. Refresh Kapa, Kevian, Githunguri, Rivatex, KWAL. Verify boiler fuel for the five priority prospects.

## 2026-11-23 (Data steward run, no new report)
- Observed: `reports/LATEST.md` still points to 2026-W46 on a Monday run; no newer report exists. Wrote findings/2026-W48.md as a short warning instead of overwriting the W46 findings.
- Changed: nothing; rules stay at v1.0.0.
- Next: check whether the server pushed a newer report; if it keeps lagging, the server cron/push is the suspect.

## 2026-11-27 Prospecting (2026-W48)
- Hotspots: kisumu-west, mombasa. Sectors: sugar, distilling, edible oil, food/beverage. Added 5 prospects (ACFC, Pwani Oil, Kibos Sugar, Coastal Bottlers, MeTL Mombasa plant), refreshed 10 (oldest five plus priority set). Pipeline now 32 active.
- Worked: reading the primary tender PDF with pdftotext (ACFC) and company-website pages; a job advert as a boiler-fuel clue (Pwani Oil "solid fuels").
- Wasted time: "<company> boiler" queries for Mombasa and Kisumu; Capital FM, NEMA fetches fail; Milly Fruits fell under 35 (no drying fuel data). Tender searches again only return expired notices. One run found no new fuel-switch news.
- Insight: Mombasa scores are capped by distance (6 pts); sugar and distillery mills self-supply. Consider a self-supplied flag and a heat cap.
- Next week: nairobi and thika-ruiru (rotation restarts); edible oil, chemicals, hospitals, packaging. Refresh KWAL, Timber Treatment, Crown Paints, Githunguri, Rivatex plus priority prospects. Verify fuels via ESIA/ESG reports.

## 2026-11-30 (Data steward run, W49, no new report)
- Observed: `reports/LATEST.md` still points to 2026-W46; no W47/W48/W49 report exists. Second consecutive Monday without a push. Wrote findings/2026-W49.md as a warning.
- Changed: nothing; rules stay at v1.0.0.
- Next: if a report is still missing, the server cron or its push credentials is the likely cause; a person must check. Once a report appears, run the full procedure and use that report's own week label.

## 2026-12-04 Prospecting (2026-W49)
- Hotspots: nairobi, thika-ruiru. Sectors: edible oil/soap, chemicals, hospitals, packaging, food. Added 5 prospects (L'Oréal East Africa, Kenafric, Orbit Chemical, Osho Chemical, Haco), refreshed 10 (oldest five plus priority set). Crown Paints rose to 75 on the Lukenya plant filing; Rivatex to 68. Pipeline now 37 active. First-Friday run: wrote drafts/market-update-2026-12.md.
- Worked: award and certification stories (L'Oréal resource-efficiency, KWAL EDGE) as boiler or energy evidence; the Standard's Dandora steam-plant piece; Kenyans.co.ke and Citizen Digital for EPRA price and electricity-charge facts.
- Wasted time: "<company> boiler" queries for Nairobi and Thika firms; KAM, Nation, Capital FM, JETRO and Fuzu fetches return 403; safetycentre.kam.co.ke does not resolve in this environment. Tender searches again return only expired notices.
- Insight: most large Nairobi boiler users are clients, existing prospects or already on biomass, so new Nairobi finds are thin and low confidence. Steam-as-a-service plants (Dandora, Lean Energy) are the channel to watch.
- Next week: nakuru-naivasha and athi-river; dairy, feed, packaging, chemicals. Refresh Moi Teaching Hospital, Chinga Tea, Kevian, Brookside, East African Paper Mills plus priority prospects. Verify fuel via ESIA/ESG reports.

## 2026-12-07 (Data steward run, W50, no new report)
- Observed: `reports/LATEST.md` still points to 2026-W46; no W47-W50 report exists. Third consecutive Monday without a push. Wrote findings/2026-W50.md as an "Action needed" warning.
- Changed: nothing; rules stay at v1.0.0.
- Next: a person must check the server cron and push credentials. Once a report appears, run the full procedure with that report's week label.

## 2026-12-11 Prospecting (2026-W50)
- Hotspots: nakuru-naivasha, athi-river. Sectors: chemicals, food, feed, dairy, packaging. Added only 3 prospects (Mars Wrigley Kenya, Elgon Kenya fertilizer plant, Capwell Mwea rice factory), below the 5 target; refreshed 11 (oldest five plus priority set). Pipeline now 40 active. Not the first Friday of the month, so no article draft.
- Worked: NEMA ESIA PDFs (saved from fetch, read with pdftotext) gave a primary fuel statement for Elgon (coal dryers, HFO rejected); AllAfrica reposts of Capital FM stories when Capital FM returns 403.
- Wasted time: "<town> factory boiler" queries for Nakuru and Athi River returned known firms; Standard articles are paywalled with no dates; NEMA old-folder PDFs block fetches. Tender searches returned only expired notices again.
- Insight: new Athi River/Mavoko demand is new-build plants where fuel is decided early; ESIA filings are a lead indicator. Coal is not in the rubric's fossil list.
- Next week: central-tea-dairy and eldoret; refresh Kentegra, Crystal Chillers, Browns Plantations, Nandi Creameries, Proctor & Allan plus priority. Search NEMA 2026 filings for those towns.

## 2026-12-14 (Data steward run, W51, no new report)
- Observed: `reports/LATEST.md` still points to 2026-W46; no W47-W51 report exists. Fourth consecutive Monday without a push. Wrote findings/2026-W51.md as an "Action needed" warning.
- Changed: nothing; rules stay at v1.0.0.
- Next: a person must check the server cron and push credentials. Once a report appears, run the full procedure with that report's week label.
