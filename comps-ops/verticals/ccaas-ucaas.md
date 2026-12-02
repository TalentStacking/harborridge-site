# Vertical: CCaaS & UCaaS

- Vertical name (for commit message): CCaaS/UCaaS
- Page: comparables/ccaas-ucaas.html (URL /comparables/ccaas-ucaas)
- Slack channel: #ccaas-ucaas-transactions (C0CFP3K22JW)

## Deal sources
1. web-search: the queries under "What to find" below
2. pitchbook / inven: deal search for UCaaS / CCaaS / unified communications / contact center software deals in the last 7 days, plus a look-back to the previous run (see "Missed deals" below)
3. sites: prnewswire.com, businesswire.com, globenewswire.com, newsfilecorp.com, investegate.co.uk (RNS)

## Context
Cyrus Maghami (Harbor Ridge Capital) advises Broadvoice (UCaaS/CCaaS provider owned by Teutonic Holdings) on a capital raise, restructuring and M&A. Broadvoice has a UCaaS business (B-Hive, mostly US) and a CCaaS business (GoContact) whose majority is in Europe (Iberia, plus LatAm BPO customers). European UCaaS and CCaaS deals are especially relevant, even small ones.

## What to find (last 7 days)
a. Anything involving Broadvoice or Teutonic Holdings (deal, financing, restructuring, refinancing, sale process news, lender action).
b. Any CCaaS (contact center as a service / contact center software), UCaaS, cloud PBX / hosted VoIP / business phone, or unified communications company. UCaaS and CCaaS count equally. Any size, any geography, public or private. Extra effort on Europe.

Counts: acquisitions, mergers, take-privates, majority or minority equity investments, growth/venture rounds, PE recaps, debt financings and refinancings, restructurings / recapitalizations / chapter 11 / debt-for-equity, divestitures of UC/CC business lines, SPAC deals. Signed or closed; credible reports of an active sale process may be included labeled "Reported". A telecom carrier buying a UCaaS/CCaaS software company counts (e.g. KPN / Xelion).
Does not count: product launches, partnerships/resellers, customer wins, earnings without a deal, analyst reports, exec hires, general AI/CX funding where the company is not a UCaaS/CCaaS/UC provider (conversational AI startups only if they sell contact-center software), carriers / fiber / towers / data centers as targets, BPO / outsourced call-center operators, pure CPaaS/SMS, AV hardware, deals announced earlier than 7 days ago (unless closing or approval news happened this week, labeled "Closed" or "Update", or the deal qualifies under "Missed deals" below).

Reference set (do not re-report): Sangoma / BRC Group; Intermedia / 26North; Gamma Communications / Epiris; Phone.com / Ooma; FluentStream / Ooma; Megacall / Zadarma; Starface / Gamma; OnSIP.
Public names to watch: 8x8, RingCentral, Five9, NICE, Verint, Vonage, Zoom, Ooma, Sangoma, Gamma, Dialpad, Nextiva, Talkdesk, Genesys, Mitel, Avaya, Net2Phone/IDT, GoTo, Intermedia, Crexendo, Kaleyra, LiveVox, Enghouse, Bandwidth (only when UC-related). European players: Gamma, Zadarma, Xelion, Enreach, Wildix, Puzzel, Content Guru, Odigo, Diabolocom, Ringover, Aircall, Placetel, Starface, NFON, Destiny, Voiceflex, Babelforce, Talkwise, Vocalcom, Altitude, Sabio, Foehn.

Search queries to run (separately): "Broadvoice", "Teutonic Holdings", "GoContact", "UCaaS acquisition", "UCaaS acquires", "CCaaS acquires", "contact center software acquisition", "unified communications acquired", "cloud phone system acquired", "VoIP provider acquisition", "UCaaS funding round", "contact center AI raises Series", "8x8 debt refinancing", "Avaya", "Mitel", "RingCentral acquisition", "Five9 acquisition", "Ooma acquires", "Sangoma", "Dialpad", "Nextiva", "Talkdesk", "Genesys", "UCaaS acquisition Europe", "cloud telephony acquisition UK", "contact centre software acquisition UK", "telefonía en la nube adquisición", "centralita virtual adquiere", "contact center adquisición España", "Cloud-Telefonie Übernahme", "telefonie overname", "Portugal contact center software aquisição", plus news-wire searches (prnewswire, businesswire, globenewswire, newsfilecorp, RNS / investegate).

## Missed deals (look-back)
Per Cy Nov 23 2026: also look back to the date of the previous run's Slack post (at least 14 days) for UCaaS / CCaaS deals that are on neither the page (DEALS) nor any earlier Slack post in the channel. Treat any such deal as new this week: add it to the page (if its type goes on the page) and include it in this week's Slack post, with its true announcement date. Only UCaaS / CCaaS / UC / contact center targets qualify under this rule; give priority to deals that disclose valuation data (EV, revenue, EBITDA or multiples). Example: Telia / Telavox (announced Nov 12 2026), missed on Nov 16 and added Nov 23.

## Slack post (always, one message)
- No qualifying transactions: post exactly: no transactions
- Otherwise: header "CCaaS / UCaaS transactions, week ending <date>", then one line per deal, Broadvoice items first:
  *Target / Acquirer or Investor* (Type: M&A / Financing / Restructuring; Announced date; country): size and multiple if disclosed; one short note on why it matters. <link>
- Short, non-technical. Post nothing else and to no other channel.


## Page placement
- On the page: M&A, mergers, take-privates, majority stakes, asset purchases and restructurings that change control.
- Slack and report only: venture / growth rounds, minority investments, debt, refinancings, "Reported" sale processes.

## Page rules
DEALS entry example:
{date:"2026-11-05", target:"Level AI", acquirer:"Five9", ev:325.0, rev:20.0, ev_rev:16.3, ebitda:null, ev_ebitda:null, vertical:"CCaaS / CX AI", categories:["CX AI"], desc:"...", url:"https://...", included:false},
vertical labels: "UCaaS", "CCaaS", "UCaaS (Europe)", "CCaaS / CX AI", "UCaaS / Cloud PBX (Europe)", "UC Software". CX AI deals (AI-native contact center / customer service targets such as Ada, Fin, Level AI, Cresta) are INCLUDED in the medians (per Cy, Dec 2 2026); the segment table shows CX AI separately. Only true outliers get included:false (e.g. Cognigy as a European target, Vyopta at 40x EBITDA).
categories (only these four, exactly ONE per deal; per Cy Nov 21 2026, never list a deal in two categories, pick the best fit; European targets always go in "Europe"): "CCaaS" if the vertical mentions CCaaS, CC, contact center or WEM; "UCaaS" if it mentions UCaaS, UC, cloud PBX or unified communications; "CX AI" if it mentions CX AI; "Europe" for European targets.
Methodology line format: "Last updated: <Month D, YYYY>" (keep any time suffix already on the page).
Hub card stat line: "<N> private deals · <X.X>x median EV/Rev · <Y.Y>x median EV/EBITDA".

## Contact center AI (per Cy, Dec 1 2026)
AI-native contact center / CX AI targets (e.g. Level AI / Five9, Cresta / Salesforce) go on this page in the "CX AI" category and are cross-listed on the AI page too. See Cross-listing in the PLAYBOOK.
