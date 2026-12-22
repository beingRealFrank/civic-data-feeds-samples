---
title: "This week in public data: 669 IT tenders in the EU, 33 new US grants"
description: "A short data note from official sources: EU IT tender counts by country, new US grants by agency, and open Canadian federal tenders by category."
---
# This week in public data (22 December 2026)

Three numbers from official public sources, each counted in a way you can repeat yourself.

## EU IT services tenders: 669 open competitions in a week

On [TED](https://ted.europa.eu), 669 contract notices in CPV division 72 (IT services) were published between 15 and 21 December 2026 (notice types `cn-standard`, `cn-social` and `cn-desg`). That is down from 748 the week before, as buyers slow down toward the holidays. By buyer country:

| Country | Notices |
|---|---|
| Germany | 89 |
| Poland | 85 |
| France | 59 |
| Spain | 54 |
| Czechia | 45 |
| Norway | 31 |
| Belgium | 29 |
| Netherlands | 27 |

Germany is back ahead of Poland. The count comes from one TED Search API query on `classification-cpv`, `publication-date` and `notice-type`, paged and grouped by `buyer-country`.

## US federal grants: 33 new opportunities in 7 days

Grants.gov listed 33 newly posted opportunities with an open date in the 7 days to 22 December (from the 500 most recently opened posted opportunities, via the `search2` API). The National Institutes of Health posted 4, the Bureau of Justice Assistance and the Health Resources and Services Administration 3 each, and the Forest Service and the National Institute of Corrections 2 each.

## Canada: 164 federal tender notices from the last week are still open

The CanadaBuys open-notice file lists 164 notices published 15 to 21 December that are still open: 73 services, 63 goods, 21 construction and 5 services related to goods.

## Get the data yourself

I publish four Apify Actors that return these sources as clean JSON or CSV: [EU & UK Public Tenders](https://apify.com/civic_data_feeds/public-tenders-monitor), [US Federal Grants](https://apify.com/civic_data_feeds/us-grants-monitor), [CanadaBuys Tenders](https://apify.com/civic_data_feeds/canadabuys-tenders-monitor) and [US Power Plant Pipeline](https://apify.com/civic_data_feeds/us-power-plant-pipeline). Importable [n8n workflows](https://github.com/beingRealFrank/civic-data-feeds-workflows) post new records to Slack.

Sources: TED (© European Union), Grants.gov (US public domain), CanadaBuys (Open Government Licence - Canada). Counts as of 22 December 2026. — Frank Gilroy
