# Vertical: Software

- Vertical name (for commit message): Software
- Page: comparables/software.html (URL /comparables/software)
- Slack channel: none. Skip every Slack read and post step for this vertical.

## Deal sources
1. web-search: last 7 days. Queries to run (each separately): "software company to be acquired", "SaaS acquisition enterprise value", "take-private software per share in cash", "agrees to acquire software company", "acquires SaaS company ARR", "software acquisition times revenue", "cybersecurity company acquired enterprise value", "vertical software acquired", "Thoma Bravo acquires", "Vista Equity acquires", "Francisco Partners acquires", "Hg acquires", "Bending Spoons acquires", "Salesforce to acquire", "SAP to acquire". Use mode "extended" when results are thin.
2. standing take-private watch (every run): check whether any US-listed software company announced a definitive agreement to be acquired in the last 7 days (search "definitive agreement to be acquired" software, and SEC 8-K / DEFM14A / SC 14D9 filings via search). Take-privates almost always disclose enough to compute a multiple.
3. pitchbook / inven: Inven deal search, dealType acquisition, buyout_lbo, merger; last 7 days; US targets; target description "software, SaaS, enterprise applications, infrastructure software, data platforms, cybersecurity software, vertical software". Keep only deals with a reported deal value.
4. sites: softwareequity.com/saas-ma-deal-database (deal list, no multiples: use it only to find candidates, then look for terms elsewhere); First Analysis SaaS research (firstanalysis.com/research, monthly "vertical-saas" notes list notable deals with EV/revenue); Kroll Global Software Sector Update (quarterly, top deals with EV/LTM revenue); Business Wire, GlobeNewswire, PR Newswire.

## Fit rules
US TARGETS ONLY: the target must be headquartered in the United States (the buyer can be anywhere). Skip any deal whose target is based outside the US, and list it in the report as "Non-US, not added".
SCOPE: deals announced 2025 onward.
VALUATION REQUIRED: add a deal if an EV / revenue (or EV / ARR) or EV / EBITDA multiple was disclosed or can be computed from a disclosed enterprise value and a disclosed revenue, ARR or EBITDA figure. ALSO add a deal that discloses a deal value (enterprise value, or a cash-free, debt-free price) but no revenue, ARR or EBITDA (per Cy, Nov 30 2026): ev filled, rev / ebitda / ev_rev / ev_ebitda null, included:true; it shows a dash and does not affect the medians. Deals with no disclosed value at all are NOT added; list them in the report as "No value, not added". In the report, list value-only additions separately as "Added, no multiple".
PUBLIC TARGETS WITH ONLY AN EQUITY VALUE (per Cy, Nov 23 2026): when a US-listed target's deal discloses only an equity value (or per-share price), build the EV from the target's latest 10-Q / 10-K balance sheet: equity value + all debt (convertible notes at principal, term loans, drawn credit facilities) - cash, cash equivalents and short-term investments (exclude funds held for customers). Divide by LTM revenue (sum of the last four reported quarters, on the current/restated presentation if the company changed its revenue accounting). Add the deal to the page with that EV, rev and ev_rev. In the report, show the EV bridge, the multiple, and any analyst-quoted multiples found for comparison, and flag judgment calls (e.g. credit lines funding receivables).
FIT if the target is mainly a software product company: enterprise applications, infrastructure and data software, cybersecurity software, vertical software, or SMB software.
NOT a fit: IT services and consulting (that is Technology Services), CCaaS / UCaaS / CX software (that is CCaaS & UCaaS), cybersecurity software and services and compliance / GRC (that is IT Compliance & Cybersecurity, comparables/it-cyber-compliance.html, per Cy Nov 30 2026), AI-native companies whose core product is AI (that is the AI page, comparables/ai.html), hardware, semiconductors, AI model labs, fintech lenders and payment processors, consumer apps, venture rounds.

## Page placement
- On the page: control acquisitions and take-privates with a disclosed or computable multiple, or with a disclosed deal value (EV) but no multiple.
- Report only: everything else (minority stakes, venture rounds, deals with no disclosed value).

## Page rules
DEALS entry example:
{date:"2026-10-20", target:"Braze", acquirer:"Salesforce", buyer_type:"Strategic", ev:5660.0, rev:834, ev_rev:6.8, ebitda:null, ev_ebitda:null, vertical:"Customer Engagement Platform", categories:["Enterprise Applications"], desc:"Take-private at $47.50/share, 58% premium. Rationale: adds a real-time engagement engine Marketing Cloud lacked.", url:"https://...", included:true},
desc: one short description that states the multiple's basis when it is not trailing revenue (ARR, current-year or next-year estimate), then " Rationale: " and one sentence on why the buyer did the deal. Never mention any data source (report, bank, newsletter or database) anywhere on the page. LENGTH (per Cy, Nov 19 2026): keep the whole desc at about 150 characters max, so rows look uniform: one short fact clause (about 12 words: the key number, e.g. per-share price and premium, upfront price, or the multiple basis) plus a Rationale of about 12 words. Do not restate figures already shown in the table columns (EV, revenue, multiples), and leave out background detail; the press release link covers the rest.
buyer_type (only these three): "Strategic", "Private equity", "PE-backed strategic" (acquisition by a sponsor-owned company; name the sponsor in acquirer, e.g. "Proofpoint (Thoma Bravo)").
ev: enterprise value in US$M (equity value plus net debt when both are given). rev / ebitda: the figure the multiple is based on, if disclosed; otherwise null with ev_rev / ev_ebitda filled from the stated multiple.
No outlier exclusions: every deal with a multiple counts in the medians (per Cy, Nov 2026). Do not add mult_excl.
categories (only these five, one per deal): "Enterprise Applications", "Infrastructure & Data", "Cybersecurity", "Vertical Software", "SMB/Consumer". Cybersecurity software deals with a multiple are cross-listed here and on the IT Compliance & Cybersecurity page (per Cy, Dec 1 2026; see Cross-listing in the PLAYBOOK); copy figures exactly from that page if the deal is already there.
Dates: announcement date; if only the month is known, use the first of that month.
Write "&amp;" for "&" inside vertical, acquirer and desc text.
Methodology line format: "Last updated: <Month D, YYYY>".
Hub card stat line: "<N> private deals · 21 public comps · <X.X>x median private EV/Rev" (median over all deals with ev_rev).
