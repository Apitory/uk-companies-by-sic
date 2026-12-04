# How to find UK companies by SIC code

You need every company in an industry — not a sample, not a stale list, the whole register slice. A sector to size, a competitor set to build, a niche to pull for B2B outreach. This guide shows the manual routes, where they grind, and the one-call route.

## The official ways, and their friction

Companies House data is public register data, and Companies House places no conditions on how register information is used. Getting *every company with a given SIC code* is the work:

- The **Companies House website** is a one-company-at-a-time lookup. Its advanced search does filter by SIC code, but the results are web pages — one company per page, profile then officers then PSC, nothing you can feed into your own analysis.
- The **official API** is free and complete, but a SIC pull means building it yourself: the advanced-search endpoint, paging through results, then the profile, officers and PSC endpoints per company, joining them into one record, plus pacing against the 600-requests-per-5-minutes allowance.
- Third-party snapshots go stale — filings land on the register daily, and a snapshot from last month does not know about last week's new incorporations or yesterday's dissolved company.

## The Actor way

The [UK Companies by SIC Code Actor](https://apify.com/apitory/uk-companies-by-sic) on Apify pulls **full register records** live from the official Companies House API at run time. No pre-built index, no month-old snapshot, and **no invented data**: every field is the register entry as filed. If the register does not hold it, the record does not claim it.

Give one or more SIC codes and get the complete record for every matching company — profile, officers, and persons with significant control (PSC). A company matches if *any* of its SIC codes (up to 4 per company) is in your list. Slice further if you want: incorporation date range, company status, company type, name contains — e.g. *active companies only, incorporated in the last 2 years*.

Quickstart input (Console or Apify API, same JSON):

```json
{
  "sicCodes": ["47910"],
  "companyStatuses": ["active"],
  "maxCompanies": 3
}
```

That runs the finder flow exactly as a buyer runs it: SIC 47910 (retail sale via mail order houses or via Internet), active companies only, three records out. Raise `maxCompanies` to 20,000 for bulk pulls. You can also supply your own free Companies House API key — the Actor supports a buyer-supplied key for bulk work.

One thing we learned while building it: our first verification run used SIC 47910 with no status filter, and all three records matched the code exactly — and all three were dissolved Northern Ireland companies, dissolved before the PSC regime existed, so they carried officers but zero PSCs. The matching was perfect; the slice was wrong. The register holds every company that ever filed the code, dead ones included — a market map built on the unfiltered pull would count companies that no longer trade. The status filter is one input field; knowing you need it is the craft.

## What you get per company

Per company you get the complete register record, not a teaser row: number, name, status (active, dissolved, liquidation, …), type, jurisdiction, incorporation and dissolution dates, registered office address, SIC codes, previous names — useful for spotting rebrands and phoenix patterns — accounts and confirmation-statement due dates with overdue flags, charges and insolvency-history flags, plus officers (name, role, appointed/resigned dates, occupation, nationality, month/year of birth, service address) and PSC (name, kind, natures of control such as ownership of shares 25–50%, notified/ceased dates, month/year of birth, nationality, address).

## Sample output

One real record from a live run — SIC `47910`, active companies, the finder flow exactly as a buyer runs it; the complete record is in [`sample-output.json`](sample-output.json):

```json
{
  "companyNumber": "10122954",
  "companyName": "DRAGONS HEAD SHOP LTD",
  "companyStatus": "active",
  "companyType": "ltd",
  "dateOfCreation": "2016-04-14",
  "sicCodes": ["47910", "62012"],
  "officersCount": 4,
  "pscCount": 2
}
```

The full record carries all 4 officers and both PSCs. Note the two SIC codes: this company filed as online retail *and* software development — a single-code search would have found it either way, and a market map that counts companies once per code would double-count it. The Actor returns each company once, with all its codes attached.

## What people use it for

- **Market researchers** — sector sizing, competitor sets, industry censuses from the official register.
- **B2B lead builders** — industry lead lists with the registered office and the people who run and control each company.
- **Analysts** — incorporation-age × industry cuts (e.g. software companies founded since 2023).
- **Sales teams** — every company in a niche, with officers and PSC, as a prospect list.

## Pricing

| Event | Price |
|---|---|
| Actor start | $0.00005 per GB |
| Company Record (profile) | $0.0007 per company |
| Officers + PSC Included | $0.0003 per company |

A **full record costs $0.001 per company — $1.00 per 1,000**. Company-only records (officers and PSC off) cost $0.0007.

## Run it

**[UK Companies by SIC Code — Industry Finder (Live) — Apify Store](https://apify.com/apitory/uk-companies-by-sic)**

Two things worth knowing, from the listing: a company's filed SIC codes describe what it *says* it does — the register search matches the filing, not the trading reality. And the register contains **no email addresses, phone numbers, or websites** — this Actor does not invent them. Officer and PSC entries are personal data held on a public register: use them for market research, due diligence, and company research; you are responsible for your own UK GDPR / PECR compliance, and this data must not be treated as a marketing contact list. Support: support@apitory.com.

---

## More from Apitory

Same family, different cut:

- [UK Companies House — Full Records](https://github.com/Apitory/uk-companies-house) — run it on Apify: https://apify.com/apitory/uk-companies-house
- [UK New Companies Feed — New Incorporations (Live)](https://github.com/Apitory/uk-new-companies-feed) — run it on Apify: https://apify.com/apitory/uk-new-companies-feed
- [UK Company KYB Check — Officers + PSC (Live)](https://github.com/Apitory/uk-company-kyb-check) — run it on Apify: https://apify.com/apitory/uk-company-kyb-check

Full catalogue: https://apitory.com · All Actors: https://apify.com/apitory · All projects: https://github.com/Apitory
