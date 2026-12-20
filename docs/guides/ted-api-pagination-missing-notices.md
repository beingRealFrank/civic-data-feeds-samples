---
title: "TED Search API: why paging returns fewer notices than totalNoticeCount"
description: "Tested 20 December 2026: ITERATION paging with SORT BY publication-date DESC returned 990 of 1,225 notices. Sorting by publication-number, no sort, or PAGE_NUMBER returned all of them. Code to check your own count."
---
# TED Search API: why paging returns fewer notices than `totalNoticeCount`

If a TED v3 Search API loop ends with fewer notices than the `totalNoticeCount` it reported, and no error, check how you page and sort. I measured it on 20 December 2026.

## The test

Query: `classification-cpv=72* AND notice-type=cn-standard AND publication-date>=20261201 AND publication-date<=20261215` against `https://api.ted.europa.eu/v3/notices/search`, 250 notices per request, requesting only `publication-number`, counting distinct publication numbers until the API stopped returning notices.

| Paging | Sort clause | `totalNoticeCount` | Distinct notices received |
|---|---|---|---|
| `ITERATION` | none | 1,225 | 1,225 |
| `ITERATION` | `SORT BY publication-number DESC` | 1,225 | 1,225 |
| `ITERATION` | `SORT BY publication-date DESC` | 1,225 | **990** (19% missing) |
| `PAGE_NUMBER` | `SORT BY publication-date DESC` | 1,225 | 1,225 |

Sorting an `ITERATION` query on `publication-date` lost 235 notices with no error. Publication date is not unique, so many notices share a sort value, which is the likely reason iteration skips rows. A GitHub issue on another tool reported the same pattern for a different query (mvanhorn/printing-press-library#2525).

## What to do

- Do not sort `ITERATION` queries on `publication-date`. Leave the sort out, or sort on `publication-number`, which is unique.
- Or use `PAGE_NUMBER` paging, which returned everything here.
- Always compare the count you received with `totalNoticeCount` and warn when it is lower.

## Check your own count

```python
import json, urllib.request, time
q = "classification-cpv=72* AND notice-type=cn-standard AND publication-date>=20261201 AND publication-date<=20261215"
seen, tok, total = set(), None, None
while True:
    body = {"query": q, "fields": ["publication-number"], "limit": 250, "paginationMode": "ITERATION"}
    if tok: body["iterationNextToken"] = tok
    req = urllib.request.Request("https://api.ted.europa.eu/v3/notices/search", json.dumps(body).encode(), {"Content-Type": "application/json"})
    r = json.load(urllib.request.urlopen(req, timeout=60))
    total = r.get("totalNoticeCount"); ns = r.get("notices", [])
    seen.update(n["publication-number"] for n in ns)
    tok = r.get("iterationNextToken")
    if not ns or not tok: break
    time.sleep(2)
print("total", total, "received", len(seen))
```

Add ` SORT BY publication-date DESC` to `q` to reproduce the shortfall. Counts change as TED publishes late notices, so compare the two variants on the same day.

## Ready-made

The [EU & UK Public Tenders Monitor](https://apify.com/civic_data_feeds/public-tenders-monitor) pages through TED with `ITERATION` and no sort clause, so it is not affected, and returns clean JSON or CSV. See the [weekly sample](../public-tenders-monitor/index.md) and the [TED API guide](ted-tenders-api-csv.md).

Data source: TED, © European Union.
