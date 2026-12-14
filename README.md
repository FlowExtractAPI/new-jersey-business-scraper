**[New Jersey Business Entity Search](https://apify.com/dz_omar/new-jersey-business-scraper?fpr=smcx63)** searches the **New Jersey Division of Revenue business entity register** and the **New Jersey UCC lien index** and returns clean, structured data. Search businesses by **business name, keywords or 10-digit entity ID**, exactly as on the state's own Business Entity Name Search, and get the **entity ID, name, city, entity type and incorporation date**, with each entity's **own UCC filings** (filing number, Active / Lapsed status, filing date, page count) added automatically. Or search the UCC lien index directly by **debtor organization, individual debtor or filing number**.

It is built for **lenders, MCA and equipment-finance teams** checking existing liens, **KYB and compliance teams**, **lead generation** on New Jersey LLCs and corporations, and **data teams** who need New Jersey records in bulk instead of one search at a time on the state portal.

## What does New Jersey Business Entity Search do?

- 🔎 **The state's three search forms, in bulk**: Business Name, Keyword Search (up to five keywords) and Entity Id, one value per line
- 📎 **Each entity's UCC filings in the same row**: the lien index is searched for the entity's exact name and its filings are attached
- 🏦 **The UCC lien search itself**: debtor organization name, individual debtor (last, first, middle name) or any number of filing numbers, with or without lapsed filings
- 🧩 **Past the 500-result limit**: a business name or debtor organization search that matches more than the portal lists is split automatically until every match is listed
- 📄 **Every page of the UCC results**, not just the first ten rows
- ✅ **Clear rows**: every entity says whether its UCC lookup ran, and anything that could not be listed is explained in a notice row that is never charged

Running it on Apify also gives you **API access**, **scheduling** (re-check a watchlist of companies for new liens every week), **integrations** with Make, Zapier, n8n, Google Sheets and webhooks, and exports to **JSON, CSV and Excel**.

### What data can you extract from New Jersey business records?

| Group | Fields |
|---|---|
| 🆔 Entity | business name, 10-digit entity ID, city, entity type (in words and as the state's code, e.g. LLC, DP, FR), incorporation date |
| 📎 Entity's UCC filings | filing number, status (Active / Lapsed), filing date, page count, debtor name and city |
| 🏦 UCC lien search rows | debtor organization, or individual last / first / middle name, debtor city, filing number, status, filing date, page count |
| 🧭 Context | the search that found the row, the date the UCC index is current to, UCC lookup status, source, time of extraction |

### Why use New Jersey Business Entity Search on Apify?

The state's portal answers one search at a time, stops at 500 matches, shows UCC results ten rows per page, and keeps entities and liens on two separate sites. This Actor takes whole lists of names, IDs, debtors and filing numbers, goes past the limits, joins every entity to its own UCC filings and delivers one dataset you can schedule, export or call over the API.

## How to search New Jersey businesses and UCC liens

1. Click **Try** to open the Actor in Apify Console (or add it to your account).
2. **Business entity search:** enter **business names** (one per line, e.g. `Tesla`), up to five **keywords** that must all appear, or 10-digit **entity IDs** (e.g. `0450575885`).
3. Keep **Add each entity's UCC filings** on (the default) to get every entity's liens in its row, or turn it off for the entity list only.
4. **UCC lien search:** enter **organization names**, an individual's **last name** (with first and middle name if you know them), or **filing numbers**. Add a **debtor city** to narrow organization and individual searches, and tick **Include lapsed filings** to see lapsed liens too.
5. Set **Maximum results** (start small, the default is 50; 0 means no limit) and click **Start**.
6. Download the results from the **Output** tab as JSON, CSV or Excel, or fetch them over the API.

> 💡 The portal adds a wildcard at the end of every name: `Tesla` also finds "Tesla Care LLC". In a business name, `%` is a wildcard anywhere (`%electric%`). Entity IDs that lost their leading zeros in a spreadsheet are fixed automatically.

## How much does it cost to search New Jersey businesses?

This Actor uses **pay-per-event** pricing: you pay for entities and UCC filings delivered, not for compute time.

| Event | FREE | BRONZE | SILVER | GOLD |
|---|---|---|---|---|
| Run start (per GB of memory; the default counts as one) | $0.003 | $0.0025 | $0.002 | $0.002 |
| Entity found (name, entity ID, city, type, incorporation date) | $0.001 | $0.0009 | $0.0008 | $0.0007 |
| UCC filing (a UCC lien search row, or a filing added to an entity) | $0.002 | $0.0018 | $0.0016 | $0.0014 |

**Example costs on the FREE plan:**

- One company with 3 UCC filings: $0.003 + $0.001 + 3 × $0.002 = **$0.010**
- 100 entities, 20 UCC filings among them: $0.003 + $0.10 + $0.04 = **$0.143**
- 1,000 entities, UCC filings turned off: about **$1.00**
- A UCC search returning 140 filings: $0.003 + 140 × $0.002 = **$0.283**

An entity without UCC filings costs only the entity. Set **Max cost per run** in the run options and the Actor stops cleanly at that budget.

## Input and output examples

### Input

```json
{
    "businessNames": ["Tesla"],
    "includeUccFilings": true,
    "uccLastName": "Smith",
    "uccFirstName": "John",
    "uccIncludeLapsed": true,
    "maxResults": 100
}
```

| Input | What it does |
|---|---|
| `"entityIds": ["0450575885"]` | Returns the entity with this ID (and its UCC filings) |
| `"keywords": ["garden", "state"]` | Every entity whose name contains both words |
| `"businessNames": ["%electric%"]` | Every entity with "electric" anywhere in its name |
| `"uccOrganizationNames": ["Tesla Concrete Cutting"]`, `"uccIncludeLapsed": true` | Every Active and Lapsed UCC filing of debtors whose name starts with that text |
| `"uccFilingNumbers": ["56191233", "58095023"]` | Status, filing date and page count of these filings |

### Output

One record per entity (real output):

```json
{
    "type": "entity",
    "entityName": "TESLA CONCRETE CUTTING LLC",
    "entityId": "0450575885",
    "city": "MATAWAN",
    "entityType": "Domestic Limited Liability Company",
    "entityTypeCode": "LLC",
    "initialFilingDate": "2020-12-09",
    "uccFilings": [
        { "fileNumber": "56191233", "status": "Active", "filingDate": "2022-09-20", "pageCount": 2, "debtorName": "TESLA CONCRETE CUTTING LLC", "debtorLocation": "MORGANVILLE" },
        { "fileNumber": "55502463", "status": "Lapsed", "filingDate": "2021-10-13", "pageCount": 1, "debtorName": "TESLA CONCRETE CUTTING LLC", "debtorLocation": "MORGANVILLE" },
        { "fileNumber": "58095023", "status": "Active", "filingDate": "2025-11-28", "pageCount": 1, "debtorName": "TESLA CONCRETE CUTTING LLC", "debtorLocation": "MATAWAN" }
    ],
    "_meta": {
        "source": "business_entity_search",
        "search": { "form": "Business Name", "value": "Tesla" },
        "ucc": { "status": "ok", "asOf": "2026-12-10" },
        "sourceUrl": "https://www.njportal.com/DOR/BusinessNameSearch/",
        "scrapedAt": "2026-12-14T20:18:03.605Z"
    }
}
```

One record per UCC lien search row:

```json
{
    "type": "uccFiling",
    "fileNumber": "51656300",
    "status": "Active",
    "filingDate": "2016-04-29",
    "pageCount": 3,
    "debtorType": "individual",
    "debtorName": null,
    "debtorLastName": "SMITH",
    "debtorFirstName": "JOHN",
    "debtorMiddleName": "J",
    "debtorLocation": "TUCKERTON",
    "_meta": {
        "source": "ucc_search",
        "search": { "searchType": "Individual", "lastName": "Smith", "firstName": "John", "middleName": null, "city": null, "includeLapsedFilings": true },
        "asOf": "2026-12-10",
        "sourceUrl": "https://www.njportal.com/UCC/Search/NonCertifiedSearch.aspx",
        "scrapedAt": "2026-12-14T20:19:48.145Z"
    }
}
```

Every row of a type carries every field (null when the portal does not show it), so CSV and Excel columns line up; the **Entities** and **UCC filings** tabs of the Output show the flat columns. `_meta.ucc.status` on an entity is `ok` (its filings are included, possibly none), `not_requested` (you turned the lookup off), `unavailable` (the UCC index did not answer in this run; the entity is still delivered), `partial` (the lookup stopped early) or `not_charged` (your budget ran out before all filings). `_meta.asOf` / `_meta.ucc.asOf` is the date the state's UCC index is current to.

## Other Actors you might need

<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[California Business & UCC Lien Search](https://apify.com/dz_omar/california-bizfile-scraper?fpr=smcx63)** | California business entities & UCC liens: status, registered agent and filings |
| **[Delaware Business Search](https://apify.com/dz_omar/delaware-corporations-scraper?fpr=smcx63)** | Registered Agents & Bulk Lookup |
| **[Texas Business Search](https://apify.com/dz_omar/texas-business-scraper?fpr=smcx63)** | Registered Agent, Officers & Locations |
| **[Florida UCC Lien & Business Search](https://apify.com/dz_omar/florida-sunbiz-scraper?fpr=smcx63)** | Florida UCC liens & Sunbiz business records: debtors, secured parties, officers, agent |
| **[realestate.com.au Agents Scraper](https://apify.com/dz_omar/realestate-com-au-agents-scraper?fpr=smcx63)** | Agents & agencies by suburb or postcode: emails, phones, listing counts & median sold price |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### Is it legal to scrape New Jersey business records?

The Actor reads only what the State of New Jersey publishes to every visitor on its public, logged-out search pages: business entity search results and the public UCC search results. It never orders a paid report or document. As with any data, how you use it (for example contacting people) is your responsibility; check the laws that apply to you.

### Do I need a New Jersey account or a login?

No. No account, cookies or login are needed.

### Why is there no status, registered agent or address?

New Jersey publishes those only in its paid business records service (status reports and certificates). This Actor returns everything the public search shows: name, entity ID, city, type and incorporation date.

### Why are secured party and collateral missing from UCC filings?

The public UCC search shows the debtor, city, filing number, status, filing date and page count. The secured party, collateral and lapse date are only in the paid UCC status report, which this Actor does not order.

### How are an entity's UCC filings matched?

The UCC index is searched for the entity's exact name, and only filings whose debtor name is the same once punctuation and spacing are ignored are attached ("TESLA CONCRETE CUTTING, L.L.C." matches "TESLA CONCRETE CUTTING LLC"; "TESLA CONCRETE CUTTING SERVICES" does not). Filings filed under another spelling of the name are not attached; search that spelling under **UCC lien search** to see them.

### How does it handle very common names?

The portal lists at most 500 entities per search and about 500 UCC filings per search. A business name or debtor organization that matches more is split into narrower searches automatically until every match is listed. A keyword search cannot be split; when it reaches 500 an uncharged notice row says so.

### How fresh is the data?

Every run reads the portal live. The UCC index is current to the date the portal shows (in `asOf`, usually a few days behind).

### Can I use it through the API or on a schedule?

Yes. Every Apify Actor can be started through the Apify API, scheduled in Apify Console, and connected to Make, Zapier, n8n, Google Sheets or a webhook.

### What happens if a run stops part-way?

Everything collected so far stays in the dataset and is charged; nothing else is. If the portal does not answer for one search, the run continues with the others and an uncharged error row names the search that could not be completed.

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data only**: data visible to any visitor, no login, no cookies, no paid reports.
- **Rate limiting**: modest request rates with back-off.
- **Data protection**: no storage of personal information or unauthorized data collection.
- **Commercial use**: suitable for business intelligence and research.
- No affiliation with or endorsement by the State of New Jersey or its Division of Revenue and Enterprise Services is implied.

---

*New Jersey Business Entity Search by FlowExtract API. Turn any website into structured data.*
