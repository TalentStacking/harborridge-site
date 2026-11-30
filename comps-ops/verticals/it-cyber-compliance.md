# Vertical: IT Compliance & Cybersecurity

- Vertical name (for commit message): IT Compliance & Cybersecurity (renamed from IT & Cyber Compliance, Nov 30 2026; URL unchanged)
- Page: comparables/it-cyber-compliance.html (URL /comparables/it-cyber-compliance)
- Slack channel: #cyber-and-compliance-deals (C0B6NKBMGB1)

## Deal sources
1. web-search: the queries under "What to find" below, last 7 days.
2. pitchbook / inven: Inven deal search (build_deal_search, build_columns, run_deal_search), dealType acquisition, funding_round, buyout_lbo, recapitalization, growth_expansion; deal date last 7 days; North America + Europe; two target descriptions run separately: (1) "IT security and cyber compliance company specializing in GRC, audit services, and frameworks like SOC 2, HITRUST, ISO 27001, FedRAMP, CMMC, HIPAA, including MSSPs and managed compliance services" and (2) "IT services, IT consulting, managed IT services (MSP), govtech, defense IT". Prefer Inven deal stats when present.
3. sites (search only, per Cy Nov 30 2026; do NOT WebFetch these pages, many block automated reading): for each site, run WebSearch mode "extended" with allowed_domains set to that site, once for "acquires OR acquisition OR to acquire" and once for "raises OR investment OR funding", looking for items dated in the last 7 days. Sites: securityweek.com, cybersecuritydive.com, channele2e.com, crn.com, msspalert.com, channelfutures.com, govconwire.com, washingtontechnology.com, businesswire.com, globenewswire.com, prnewswire.com, sec.gov (8-K).
4. buyer watchlist (per Cy Nov 23 2026; search only per Cy Nov 30 2026, do NOT WebFetch newsrooms): for EACH buyer below run these separate WebSearch queries, mode "extended": (a) "<buyer> acquires", (b) "<buyer> acquisition", (c) "<buyer> acquired OR joins OR investment" with allowed_domains set to the buyer's own domain (in brackets), and (d) the same as (c) with allowed_domains businesswire.com, prnewswire.com, globenewswire.com, linkedin.com. Small bolt-ons by these buyers often appear only on the buyer's own site, so do not skip this step even if other sources look complete. Confirm each hit's date from the search result or a press wire copy. In the report, say the watchlist was checked by search and list any buyer whose searches returned an error.
   - Global TICC: SGS [sgs.com], Bureau Veritas [bureauveritas.com], Intertek [intertek.com], LRQA [lrqa.com], Kiwa [kiwa.com], DNV [dnv.com], TUV SUD [tuvsud.com], TUV Rheinland [tuv.com], BSI [bsigroup.com], Phenna Group [phennagroup.com], Amtivo [amtivo.com].
   - US compliance and assessment: A-LIGN [a-lign.com], Schellman [schellman.com], Coalfire [coalfire.com], Fortreum [fortreum.com], ControlCase [controlcase.com], Axiom GRC / IS Partners [axiomgrc.com, ispartnersllc.com], 360 Advanced [360advanced.com], Insight Assurance [insightassurance.com], Prescient Security [prescientsecurity.com], Sensiba [sensiba.com], Clearwater [clearwatersecurity.com].
   - GRC platforms: Vanta [vanta.com], Drata [drata.com], Secureframe [secureframe.com], Thoropass [thoropass.com], Hyperproof [hyperproof.io], RegScale [regscale.com].
   Search budget: a run gets 200 WebSearch calls in total, shared with any helper agents. Run steps 1, 3 and 4 yourself, one after another, not in parallel helpers, so the budget is not used up before the watchlist is done. Do the watchlist (step 4) before the generic queries in step 1.
Also read #cyber-and-compliance-deals for the last 8 days first: other agents post "PitchBook M&A" alerts there. Use those as extra candidates, and do not re-report deals already posted in a prior digest.

## What to find (last 7 days)
The Slack digest covers HRC's full cyber / compliance / IT services universe; only the "Fit rules" subset goes on the page.
- Core cyber and compliance: TICC certifiers and assessors (LRQA, SGS, Bureau Veritas, Intertek, Amtivo, Phenna, etc.); CMMC RPOs, C3PAOs, federal compliance assessors (A-LIGN, Schellman, Fortreum, ControlCase, StackArmor, etc.); GRC SaaS and compliance automation (Drata, Vanta, Secureframe, Sprinto, Thoropass, Hyperproof, RegScale, etc.); FedRAMP managed compliance; compliance-focused MSPs / MSSPs (CMMC, FedRAMP, SOC 2, HITRUST, HIPAA, ISO 27001, PCI).
- Broader HRC coverage (Slack digest only, not the page unless it meets Fit rules): IT services and IT consulting (founder-led, $5 to 75M revenue), MSPs, MSSPs, govtech, defense IT and federal cyber.
- Geography: North America and Europe, primarily US targets; cross-border when buyer or target is US.
- Counts: M&A, mergers, divestitures, take-privates, LBOs / MBOs / recaps, PE growth or minority investments of $5M+, capital raises of $10M+. Skip seed and small Series A under $10M unless squarely compliance.
Search queries to run (separately): "CMMC acquisition", "C3PAO acquired", "FedRAMP acquisition", "SOC 2 audit firm acquired", "HITRUST assessor acquired", "ISO certification body acquired", "GRC software acquisition", "compliance automation raises", "TICC acquisition", "MSSP acquisition", "MSP acquisition", "managed services provider acquires", "IT services acquisition", "govtech acquisition", "federal IT acquisition", "defense IT acquisition", "A-LIGN acquires", "Schellman acquires", "Vanta acquires", "Drata acquires", "LRQA acquires", plus the sites above with site: filters.

## Slack post (always, one message, channel C0B6NKBMGB1)
Header "*Cyber & Compliance Deal Digest, week of <Mon DD to DD, YYYY>*", then a 1 to 2 sentence headline, then deals grouped under these headers (omit empty ones): "Compliance / GovTech", "Cybersecurity", "IT Services & MSP", "Defense IT", "Other notable". Per deal: *Target / Buyer* (ticker or sponsor), one sentence on the target, one sentence rationale, stats (EV, revenue, EBITDA, multiples or "not disclosed"), press release link, and "On site: added" or "On site: not a page fit". Tag compliance-critical deals (CMMC, FedRAMP, HIPAA, SOC 2, HITRUST, ISO 27001, govtech) with "Compliance-critical". Close with 2 to 4 "What to watch" bullets. If nothing qualified, post exactly: no transactions. Keep under 5,000 characters (overflow in a thread reply). Post to no other channel.

## Zoho enrichment (Leads module only; Accounts is not accessible)
For each deal in the Slack digest, search Zoho Leads (searchRecords, word = company name) for the target / funded company and the buyer / lead investor.
- Target found: set Priority = Low.
- Buyer or lead investor found: set Strategic = true; set Industry to Cybersecurity (cyber / MSSP / MDR / FedRAMP / CMMC focus), Compliance (TICC / GRC / pure compliance), Technology (IT services / MSP buyer) or Defense (defense IT / federal cyber); add a note (createNotesModule, Parent_Id module Leads) titled "Deal: <Buyer> -> <Target> (<Mon YYYY>)" with the deal facts and press release URL.
- Neither found: say so in the report. Never create new Leads.

## Fit rules
FIT if the target is mainly in IT or cyber compliance: compliance audit and assessment firms (3PAO, C3PAO, CMMC RPO, SOC / ISO / HITRUST / PCI / IRAP / FedRAMP assessors), compliance and GRC software, GRC-as-a-service and cyber compliance advisory, CMMC / FedRAMP specialists, TICC certification platforms, and offensive security bought by a compliance player (e.g. A-LIGN / Pathfynder). Include growth or minority investments into such firms (say so in Note, as with Insight Assurance / Marlin Equity).
ALSO FIT (per Cy, Nov 30 2026): cybersecurity software and cybersecurity services. See "Cybersecurity scope" below.
NOT a fit: general MSPs without a security focus, federal IT integrators and defense contractors without a compliance or security core, cyber insurtech, training / certification-of-people companies, megacap tuck-ins unrelated to compliance.


## Page placement
- On the page: M&A, majority deals, and growth or minority investments in services firms.
- Report only: pure venture / seed / Series rounds into software startups (list as "Venture rounds, not added").

## Page rules
DEALS entry example:
{date:"2026-11-09", target:"Insight Assurance", acquirer:"Marlin Equity Partners", ev:null, rev:null, ev_rev:null, ebitda:null, ev_ebitda:null, vertical:"Audit / Assessment (SOC, CMMC, FedRAMP)", categories:["Audit & Assessment"], desc:"Growth investment in a SOC, CMMC, FedRAMP and HITRUST attestation firm; its first institutional capital.", url:"https://...", included:true},
vertical labels: "Audit / Assessment (SOC, ISO)", "CMMC Compliance Services", "Compliance SaaS (GRC)", "GRC Services", "Cyber Services (Offensive Security)", "TICC (Europe)".
categories (only these seven, exactly ONE per deal; per Cy Nov 21 2026, never list a deal in two categories, pick the best fit; European targets always go in "Europe"): "Cybersecurity Software" (security software and platforms: identity, cloud, endpoint, network, OT / IoT, data security, threat intelligence, security for AI), "Audit & Assessment" (assessors, auditors, attestation, certification bodies), "Compliance SaaS" (compliance / GRC software), "Cyber & GRC Services" (GRC advisory, managed compliance, MSSP / MDR / offensive security and other cyber services), "CMMC / FedRAMP" (CMMC, FedRAMP, NIST 800-171, DoD / federal compliance), "TICC" (testing, inspection, certification and compliance roll-ups and global TIC players), "Europe".
Methodology line format: "Last updated: <Month D, YYYY>, 5:00 PM PT".
Hub card name "IT Compliance & Cybersecurity"; stat line: "<N> private deals · <M> public comps · <X.X>x median cyber software EV/Rev · <Y.Y>x median EV/EBITDA" (EV/Rev median over the Cybersecurity Software category only; EV/EBITDA over all deals).

Per Cy (Nov 25 2026): any EV / EBITDA (or other multiple) that is not publicly disclosed, i.e. estimated from industry research, must carry est:true on the deal row. The page then shows the hover note "Estimated based on industry research, not publicly available information". Harbor Ridge-advised deals (Core Business Solutions, Qmulos) are actuals and do not get est:true.

## Cybersecurity scope (per Cy, Nov 30 2026)
The Software page no longer covers cybersecurity: all cyber deals and the cyber public comps (CrowdStrike, Zscaler, Okta, Qualys, Rubrik) moved here. Every deal goes on exactly ONE page.
- Cybersecurity Software (category "Cybersecurity Software"): US-based security software targets, 2025 onward, control acquisitions and take-privates. Same valuation rule as the Software page: add only if an EV / revenue, EV / ARR or EV / EBITDA multiple was disclosed or can be computed from disclosed figures, or a deal value was disclosed (ev filled, multiples null). No value at all: report only. Rows need ev, rev, ev_rev (and ebitda / ev_ebitda when known); never est:true unless the multiple is an estimate. No outlier exclusions in this category. desc: about 150 characters, one fact clause plus " Rationale: <one sentence>".
- Cybersecurity services (MSSP, MDR, SOC-as-a-service, offensive security, incident response): category "Cyber & GRC Services"; price not required, same as compliance services.
- AI tiebreak: the target decides the page, never the buyer. If the target's product is AI itself (models, agents, AI infrastructure, AI observability), it goes on the AI page even when a security company buys it (e.g. CrowdStrike / Fiddler AI). If the product's job is security, including security for AI (prompt-injection guardrails, AI firewalls, model scanning), it goes here under Cybersecurity Software.
- Extra searches each run: "cybersecurity acquisition", "security software acquires", "identity security acquisition", "cloud security acquisition", "take-private cybersecurity", "MSSP acquired", "MDR acquisition", "AI security startup acquired", plus the Kroll Cybersecurity Sector Update (quarterly) for multiples.
- Slack digest: cyber deals go under the existing "Cybersecurity" header and are now "On site: added" when they meet the rules above.
