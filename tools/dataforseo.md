# DataForSEO

Pay per call, which is why the cost rules matter. Many builders reach it through an MCP server or the API. Endpoint names differ between the API and an MCP server, so look them up in the tool list. The jobs below are the same everywhere.

## Jobs and the cheap way to do each

| Job | What to call | Cost habit |
|---|---|---|
| Wide candidate list | Keyword suggestions or keyword ideas for each seed group, with a volume floor and a limit | One pull per group, sorted by volume |
| Bulk volume, trend, difficulty | Keyword overview, or Google Ads search volume, for 700 to 1,000 keywords per call | Never loop one keyword at a time |
| Bulk difficulty | Bulk keyword difficulty | Use only to throw out the worst (above about 40) |
| Intent | Search intent endpoint, in bulk | One call for the whole filtered list |
| Live results page | Organic live SERP, one per cluster, survivors only | One pull serves all sibling keywords. Record AI answer, widgets and page types |
| Weak or strong domains | Bulk backlink ranks, whois overview | Only for domains on page one of survivors |
| Small winners | Ranked keywords for a small rival domain, or keywords for site | The best source of new ideas |
| Second volume source | Clickstream data (inside the keyword overview) | Finalists only. Plan with the lower of Google Ads and clickstream |
| Locations | Locations endpoints | Find the country code once, then reuse |
| Trends | Trends explore | Only when the free Google Trends check is not enough |

## Rules

1. Log every call in `research/calls.md` (endpoint, main input, date, rows, rough cost).
2. Save the answer to `research/data/<stage>-<topic>.csv` or `.json` before reading it.
3. Filter on the server: volume floor, a limit of 100 rows or fewer, sort by volume.
4. A call that answered "may have already executed" must never be retried. Check the saved file and the log first.
5. A trial or small balance can go negative without warning. Check the balance before a large call. Stop and report at the budget.
6. Helpers never call the same thing. Split the keyword list before helpers start.
7. Do not run a research round twice. Refresh once every 6 months at most.
8. YouTube search, transcripts and page parsing are also available. Use them for rival study only when needed.
