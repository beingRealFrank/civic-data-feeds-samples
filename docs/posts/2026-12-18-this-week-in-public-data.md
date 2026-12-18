---
title: "This week in public data: 748 IT tenders in the EU, 79 new Canadian notices"
description: "A short data note from official sources: EU IT tender counts by country, new US grants by agency, and Canadian federal tenders by category."
---
# This week in public data (18 December 2026)

Three numbers from official public sources, each counted in a way you can repeat yourself.

## EU IT services tenders: 748 open competitions in a week

On [TED](https://ted.europa.eu), 748 contract notices in CPV division 72 (IT services) were published between 10 and 17 December 2026 (notice types `cn-standard`, `cn-social` and `cn-desg`). By buyer country:

| Country | Notices |
|---|---|
| Poland | 116 |
| Germany | 110 |
| Spain | 64 |
| France | 54 |
| Czechia | 54 |
| Norway | 28 |
| Belgium | 27 |

Poland edged ahead of Germany this week, after trailing it in November. The count comes from one TED Search API query on `classification-cpv`, `publication-date` and `notice-type`.

## US federal grants: 25 new opportunities in 7 days

Grants.gov listed 25 newly posted opportunities in the 7 days to 18 December. The National Institutes of Health posted 8, the Health Resources and Services Administration 3, and ARPA-E and the Department of Education 2 each. A daily alert for one topic will mostly stay quiet, then matter when something fits.

## Canada: 79 new federal tender notices

The CanadaBuys new-notice file lists 79 notices published 15 to 18 December: 33 goods, 28 services, 16 construction and 3 services related to goods. Ontario and Quebec are the buyers of most of them.

## Get the data yourself

I publish four Apify Actors that return these sources as clean JSON or CSV: [EU & UK Public Tenders](https://apify.com/civic_data_feeds/public-tenders-monitor), [US Federal Grants](https://apify.com/civic_data_feeds/us-grants-monitor), [CanadaBuys Tenders](https://apify.com/civic_data_feeds/canadabuys-tenders-monitor) and [US Power Plant Pipeline](https://apify.com/civic_data_feeds/us-power-plant-pipeline). Importable [n8n workflows](https://github.com/beingRealFrank/civic-data-feeds-workflows) post new records to Slack.

Sources: TED (© European Union), Grants.gov (US public domain), CanadaBuys (Open Government Licence - Canada). Counts as of 18 December 2026. — Frank Gilroy
