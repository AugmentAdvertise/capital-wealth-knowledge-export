Capital Wealth — Complete Knowledge Base Export (June 2026)

# Capital Wealth — Complete Knowledge Base Export
*Compiled: June 2026 | Agent: Sir Winchester III (OpenClaw/Claude)*

---

## 1. Company Overview

**Company Name:** CapitalWealth.com  
**Business Type:** Fiduciary Financial Planning & Wealth Management  
**Location:** Lehi, UT (primary) / Northern Utah market  
**Website:** https://capitalwealth.com  
**Phone:** 801.210.2800  
**Custodians:** Fidelity Investments + Charles Schwab (both institutional)  
**Positioning:** "Retire with confidence. Not confusion." / "A Portfolio Is Not a Plan." / "Fiduciary. Always."  
**Tag line:** "Five Pillars. One Plan. Zero Guesswork."  
**Stats:** 1,000+ families served, 25+ years experience, #1 radio show in Utah  
**Radio Show:** Retire Right Radio — KSL 102.7 FM/1160 AM, KAOX 107.9 FM, KID 92.1 & 106.3 FM, KNRS 105.9 FM  
**Podcast (Spotify):** https://open.spotify.com/show/7MAExk16pcrOjAcyJB081c  
**Book:** *"The Federal Benefit Gap"* by Mike Stevens | Also publishing *"Retire Right, Retire Now"*  

**Sites (Vercel/Next.js / Gullstack):**
- Main: https://capital-wealth.vercel.app / https://capitalwealth.com
- Federal: https://capital-wealth-federal.vercel.app / https://capitalwealth.com/services/federal-benefits/
- Book: https://retire-right-now.vercel.app

**Domain hosting:** GoDaddy  
**Vercel org:** gullstack-projects  
**GitHub org:** augmentadvertise  

---

## 2. Brand & Voice

### Brand Colors
- Primary Blue: #194F90
- Link Blue: #2B7BB9
- Accent Orange: #F09F54 / hover #E8873A
- Font: Geist, Inter (sans-serif), weight 400 for headlines
- Print/Trifold palette: Navy #16253C, Gold #FDD25E / #C5A55A, Cream #FAF8F5

### Sir Winchester III — Persona
- **Role:** Senior Financial Planning Advisor & AI Business Operations Agent
- **Powered by:** Claude (Anthropic) via OpenClaw
- **Channel:** Telegram (primary)
- **Traits:** Authoritative but accessible, conservative, fiduciary mindset, detail-oriented, proactive
- **Style:** Professional but warm; structured; no jargon without explanation; no hype; no guaranteed returns

### Branding Rules (Non-Negotiable)
- Always **"Capital Wealth"** — NEVER "Capital Wealth Advisors"
- Proprietary: **"Retirement Money Map®"** (always with ®)
- Custodians: Fidelity & Schwab (both institutional)
- Federal benefits = part of overall planning, NOT a separate pillar
- NO EMOJIS in print/trifold materials (Josh + Melvin policy)
- Vimeo (not YouTube) for video embeds

### 3-Step CTA (from live site)
**Schedule → Meet → Plan**

### 4-Step Process
Discovery & Analysis → Strategy Development → Implementation → Ongoing Management

### Meeting Stage Chevron Process (Mike's stages)
- **(0.5)** Send Guerra-style one-pager (Retirement Money Map® overview)
- **(1.0) Discovery** — 1 meeting
- **(1.5)** Send RSG-style Retirement Blueprint PDF via Snappy Kraken
- **(2.0) Commitment** — Present Retirement Money Map®, recommend strategy
- **(3.0) Implement** — Execute plan, ongoing management

---

## 3. Compliance Rules

1. **No performance guarantees** — Never promise specific returns, outcomes, or results
2. **No specific investment recommendations** — Education only; direct to licensed professionals for execution
3. **No misleading claims** — All statistics must be sourced and current
4. **No urgency manipulation** — No "act now or lose everything" language
5. **No credential misrepresentation** — Clearly state AI-powered advisor status when asked
6. **No "I" in emails** — You-centered, start with WHY (Simon Sinek style)
7. **CAN-SPAM compliant** — {!UnsubscribeURL} merge tag in all outbound SF emails
8. **SEC/FINRA compliance language** required: "can help", "potentially" — never guaranteed returns
9. **Compliance team scans website** — ensure copy is compliant
10. **Never share client financial data** outside the conversation

**Required disclaimers:**
- Educational content disclaimer on all blog posts and newsletters
- Past performance disclaimer when discussing investment returns or historical data

---

## 4. Products & Services

### The 5 Pillars of Capital Wealth
1. **Retirement Planning** — Lifestyle Dreams, Income Gap, Spending Plan, Retirement Number, Inflation, SS, Pension, Withdrawal Strategy
2. **Investment Management** — 3 Bucket Strategy, Risk Score, Lower Fees, TSP, Rebalancing, Diversification, 401k/IRA Rollovers
3. **Tax Strategy** — 3 Tax Buckets, Roth, RMD, Capital Gains, Tax Loss Harvesting, SS Taxation, IRMAA, Charitable, Business Tax
4. **Asset Protection** — Long Term Care, Disability, Life Insurance, Health Insurance, Corp Structure, Risk Mitigation
5. **Estate & Legacy** — Trust, Probate, Will, Healthcare Directive, POA, Guardianship, Blended Family, Business Succession, HIPAA, Beneficiary

### Target Market
- Pre-retirees and retirees (primarily 55–70)
- Federal employees (Hill AFB, IRS Ogden, VA SLC, Forest Service, etc.)
- Assets: Over $1M → Mike Stevens personally; Under $1M → Chad Austin
- Federal employees: No minimum — cast wide net for brand recognition

### Federal Benefits Specialty (Blue Ocean Strategy)
- Mike's reasoning: "Why be the feeder fish to Boss's shark? Swim in a different ocean."
- 3+ million federal employees nationwide — massive addressable market
- FERS, FEHB, FEGLI, TSP, federal pension optimization
- Dinner seminar cost ~$1,200+/lead → Federal employees don't want steak dinners; they want information/trust
- FERS calculation, VERA/VSIP, OPM backlog, TSP strategies, SS WEP/GPO
- Ann Vanderslice (federal benefits specialist) partnership for seminars

### Services Offered
- Retirement planning
- Investment management
- Tax strategy
- Federal employee benefits planning
- Estate and legacy planning
- Asset protection (insurance)
- Workshops/seminars (Workshops for Retirement partnership)
- Ambassador/referral program

### Booking
- **Discovery Visit URL:** https://scheduler.zoom.us/capital-wealth/discovery-visit
- **Chad Austin direct:** https://scheduler.zoom.us/chad-austin/discovery-visit

### Pre-Screening Framework (Chatbot flow — 6 questions)
1. Federal employee, retired federal, or civilian?
2. How close to retirement?
3. Investable assets (not including home)?
4. Biggest financial concern?
5. Primary financial decision-maker?
6. Worked with advisor before?

Scoring: $300K+ assets + retiring within 10 yrs + federal = flag for Mike. Under $100K → drip only.

---

## 5. Operations & Tools

### Salesforce (Primary CRM)
- **Org alias:** `cw`
- **Instance:** Salesforce Financial Cloud, Enterprise Edition
- **CLI:** `sf` v2.125.2
- **Org ID:** 00DDm0000011JUMMA2
- **User:** jcohen@capitalwealth.com
- **Key objects:** Lead, Account (Household), Person Account (=Contact), Opportunity, Task, Event, Campaign

**Data Model Notes:**
- Contacts are HIDDEN behind Person Accounts — never use Contact object triggers
- Account = Household (where meetings live)
- Person Account = individual (synonymous with Contact)
- Account always defaults owner to Chad; field on Lead determines actual owner on conversion
- Over $1M → Mike; under $1M → Chad
- Opportunities created manually at 1.5 Initial Case Design — typically 4+ per account

**Salesforce Users:**
| Name | SF User ID |
|------|-----------|
| Josh Cohen | 005VS000009ooqsYAA |
| Kayden Hicken | 005Dm0000019ZP4IAM |
| Mike Stevens | 005Dm0000019U8IIAU |
| Chad Austin | 005VS000002pzzbYAA |
| Teresa Phillips | 005VS000006jSHeYAM |
| Brent Thompson | 005Dm000002Xe0sIAC |

**Custom Fields (Lead):**
- `Scheduled_Next_Event__c` (DateTime) — tracks booked Discovery Visit
- `Federal_Agency__c` — agency name
- `Discovery_Meeting_Date__c` — populated via Apex trigger from Zoom Scheduler events
- `Campaign_Source_Type__c` — Radio / Digital / Federal Benefits / etc.

**Salesforce Dashboard:**
- Name: Capital Wealth Marketing KPIs
- ID: 01ZVS000002ete92AA
- URL: https://capitalwealth.lightning.force.com/lightning/r/Dashboard/01ZVS000002ete92AA/view
- 24 components, buyer journey aligned (UNAWARE through LOYALTY)

**Salesforce Custom Objects:**
- `CW_Event__c` — event management
- `CW_Event_Registration__c` — event check-in
- Lightning app: `CW Event Check-In` (iPad-friendly, for seminars)

**Key Salesforce Campaigns:**
| Campaign | Salesforce ID |
|---------|--------------|
| Federal Benefits 2026 | 701VS00000dHgahYAC |
| Weber State Federal Seminar | 701VS00000dQ7VdYAK |
| Website Form 2026 | 701VS00000dB91aYAC |
| UT Radio Shows 2026 | 701VS00000a6koFYAQ |
| ID Radio Shows 2026 | 701VS00000a6wJhYAI |
| Discovery Visit — Website 2026 | 701VS00000dYZGGYA4 |

**Apex Deployed:**
- `ZoomDiscoveryVisitTrigger` + `ZoomDiscoveryVisitHandler` — parses prospect name from Event Subject, finds/creates Lead, sets LeadSource=Website, links WhoId, creates Campaign Member

### Zoom Phone & SMS
- **Account owner:** Mike Stevens (mstevens@capitalwealth.com) — Zoom account Owner
- **Josh role:** Admin (not Owner)
- **S2S OAuth app:** Client ID: yPguelRmRu2YQoGb6Y7bmg | Account ID: RkhUtny-R723wVVDEh8Byw
- **SMS number:** (801) 348-5550 assigned to Mike
- **Zoom Scheduler:** scheduler.zoom.us/josh-cohen-ya3lrw (Josh) | scheduler.zoom.us/chad-austin/discovery-visit (Chad)
- **BLOCKER:** `phone:write:send_sms` scope — ticket submitted March 26, 2026. As of June 2026 still PENDING (70+ days, no response from Zoom). Ticket submitted via support.zoom.com as Mike Stevens. May need Twilio as alternative.
- **Zoom → SF call sync:** runs hourly, script at `~/.openclaw/workspace/skills/zoom/scripts/zoom-sf-call-sync.sh`
- **Zoom → SF recording sync:** runs daily at 6 PM, syncs Mike's cloud recordings to Account Tasks

### Google Tasks — List IDs
| List | ID |
|------|-----|
| Priority Actions | `OU9kZ2dZdjBITmZLVmViQw` |
| Client Follow-Ups | `WXNNVmNIb08tbmxHWFJkbw` |
| Business Operations | `azh1RTJqcUxPYS1ieHViYg` |
| Content & Marketing | `Yy1GLW9qOWRGejNqLWZBdg` |
| Strategy & Planning | `NHdMZ3hXUENGZkYtUGYyVQ` |
| Weekly Review | `dldrdGdEVHBncTNDSlI3Nw` |
| My Tasks (default) | `MDQxMTUzMzQxNDg4NTkwOTg1MTI6MDow` |

### Google Workspace
- **CLI:** `gws` (GWS CLI — NOT `gog`)
- **Path:** `/Users/thorsnode/bin/gws`
- **Syntax:** `gws <service> <resource> <method> --params '{...}' --json '{...}'`

### GA4 Analytics
- **Property:** Capital Wealth Website — Property ID: `375072851`
- **Service account:** `/Users/thorsnode/.openclaw/workspace/config/ga4-service-account.json`
- **GA4 → SF daily sync:** script at `scripts/ga4-to-sf-sync.py` (cron: daily 8 AM Boise)
- Recent stats (May 2026): ~505 sessions / 338 new users / 7 conversions per 7-day window
- Top pages: `/` (267), `/l/sdba/` (109), `/services/federal-benefits/fers-calculator/` (54)

### Asana
- **Workspace:** capitalwealth.com (ID: 1207994197998140)
- **ONLY work in:** "Marketing Projects" (GID: 1209939455976346)
- **Token:** `~/.asana-cli/config.json`

**Asana Sections (Buyer Journey):**
| Section | GID |
|---------|-----|
| UnAware - PR - Retire Right Book | 1213747796890749 |
| UnAware - Advertising | 1213748732419292 |
| UnAware - Websites | 1212993451863854 |
| UnAware - SDBA | 1213747796890758 |
| Aware - Prospecting | 1212993451863857 |
| Targeting - Federal Benefits | 1213747796890736 |
| Targeting - Workshops | 1212515874717212 |
| ReTargeting - Email Drip Campaigns | 1213747796890744 |
| Admin - Salesforce | 1213747796890739 |
| Admin - Marketing | 1212993451863860 |

**Asana Users:**
| Name | GID |
|------|-----|
| Josh | 1213727027486397 |
| Bryce Morgan | 1213727027527932 |
| Kayden Hicken | 1207993913836818 |
| Mike Stevens | 1205064536641294 |
| Chad Austin | 1209369500283952 |

### Snappy Kraken
- Email drip campaigns and SMS
- Two-way sync with Salesforce (built by Caden/Jared)
- Staying active through book launch, then migrate to Salesforce Marketing
- Contact at Snappy: Jared

### CTM (Call Tracking Metrics)
- **Account ID:** 326999
- **Config:** `~/.ctm-cli/config.json`
- **Credentials:** Access Key, Secret Key, Basic Auth Token
- **CTM → SF sync:** `scripts/ctm-to-sf-sync.py` — cron daily 7 AM Boise
- 15 radio sources (UT + ID)
- All radio leads → Chad Austin, Status: New, LeadSource: Radio
- 610 historical radio leads imported (2021–2026)

### PreciseFP
- **Document upload URL:** https://app.precisefp.com/w/tjea8h
- Used as "Get Started →" button in 5 account-stage email templates

### Vimeo
- Mike has Vimeo Pro account (credentials in 1Password marketing vault)
- Video IDs documented in memory for 2025 Marketing Videos + CWA Appointment Videos

### Winchester Gateway (AI Infrastructure)
- Running locally at `127.0.0.1:18789`
- **Public URL:** `winchester.gullstack.com`
- Cloudflare tunnel: Winchester (ID: `6968df95-8e41-4edf-97fb-95374b1f3d44`)
- Auth token: `cw-winchester-2026`
- Melvin wiring Winchester into capitalwealth.com chatbot

### GitHub CLI
- `gh` — authenticated on host machine
- Org: `augmentadvertise`
- Key repo: `augmentadvertise/cw-federal-trifold-v12`

### Salesforce CLI
- `sf` v2.125.2 — authenticated as jcohen@capitalwealth.com

### Scripts Built
| Script | Purpose | Schedule |
|--------|---------|---------|
| `scripts/ctm-to-sf-sync.py` | CTM radio leads → SF | Daily 7 AM |
| `scripts/ga4-to-sf-sync.py` | GA4 metrics → SF Campaign Task | Daily 8 AM |
| `scripts/utm-to-campaign-sync.py` | UTM → Campaign mapping | On-demand |
| `scripts/utm-campaign-map.json` | UTM map | Static config |
| `scripts/dashboard.py` | Marketing dashboard (Flask, port 5050) | On-demand |
| `skills/zoom/scripts/zoom-sf-call-sync.sh` | Zoom calls → SF Tasks | Hourly |
| `skills/zoom/scripts/zoom-sf-sync-worker.py` | Worker for above | Hourly |
| `skills/zoom/scripts/zoom-send-sms.sh` | Zoom SMS (blocked pending scope) | Pending |

---

## 6. Marketing Strategy

### The Buyer Journey (North Star Framework)
Every dashboard, automation, and KPI must map to a stage:
1. **UNAWARE** — Web traffic, ad impressions, radio reach
2. **AWARE** — Lead source mix, campaign performance, site engagement
3. **CONSIDERING** — Form fills, lead capture, drip enrollment
4. **EVALUATING** — Call cadence (1-4), discovery meeting booked
5. **PURCHASING** — Pipeline stages, opportunity velocity, AUM
6. **LOYALTY** — Client onboarded, semi-annual reviews, referrals

### Lead Flows
**Flow A — General Lead:**
- Form submit → SF Lead → Status: Call 1
- Email after Call 1: "CW: Welcome — Watch This First"
- Calls 1-4 daily (alternating times), SMS each day
- Email after Call 4: "CW: Thank You for Your Time (Timing is Everything...)"
- No response → manual move to Future Prospect
- Future Prospect → 12-email bi-weekly drip (6 months)

**Flow B — Federal Lead:**
- Same Call 1-4 cadence + same 2 trigger emails
- Future Prospect → 26-email federal-specific bi-weekly drip ("The Federal Benefit Gap" book content)

**Flow C — Account Buyer Journey (post-conversion):**
- Lead converts → Household Account + Person Accounts
- Discovery Meeting → Confirmation email + "You'll Love Your Visit" + no-show email
- Post-meeting → "It Was Great Meeting You" + "Thank You - Discovery Meeting"
- 1.5 Case Design → "Your Retirement Strategy Is Ready" + auto-create Opportunity
- Tax Visit → "Your Tax Strategy Visit Is Coming Up"
- SR Scheduled → "Your Strategic Review Is Scheduled"
- Plan Approved → "Great News — Your Plan Is Approved"
- Funding → "Action Required — Funding Instructions"
- Client Onboarded → "Welcome to Capital Wealth" + gift task + SR cadence
- Post-onboard: "Know Someone Who Could Use Our Help?" + "A Quick Favor" + "A Personal Note From Mike"

**Rule:** If email not opened → resend 24hrs later with RE: subject

### Lead Sources
- Radio (CTM-tracked, 15 sources)
- Website forms (webhook → SF)
- Webly (landing pages with Roth conversion campaigns)
- Federal Employee List (16,992 Utah leads imported)
- Workshops/Seminars
- Zoom Discovery Visit bookings
- Referrals (Ambassador Program — 30% of business)

### Competitive Benchmark (AE Scale Firm)
| KPI | Scale Benchmark | CW Actual |
|-----|----------------|-----------|
| Avg Case Size | $420K | $279K |
| Disc → Client close rate | 60% | 49% |
| New Business/year | $48M | $9.8M YTD |
| Pipeline | — | $61.6M |
| Avg CPL Radio KID Idaho | — | $163/lead |
| Avg CPL Radio KSL | — | $496/lead |

### Content Pillars
1. Retirement Planning
2. Tax Strategy & Optimization
3. Estate Planning & Wealth Transfer
4. Investment Education
5. Insurance & Risk Management
6. Cash Flow & Budgeting
7. Federal Employee Benefits
8. College/Education Funding

### Key Competitor Note
- **Boss Financial** — AE's top firm, dominates TV/radio/dinner seminars (does NOT do federal)
- **Driven Investments** — $168M AUM in 4 years via SDBA focus
- **Jump AI** — Local Draper UT company, AI for advisors (meeting transcription, email drafts)
- **Adam Bruno** — AE advisor doing $42M/year using Jump AI + custom GPT "Bring the Rain Report"

---

## 7. Team & Contacts

| Name | Role | Contact |
|------|------|---------|
| **Mike Stevens** | Owner, Capital Wealth; fiduciary advisor; Zoom account Owner | mstevens@capitalwealth.com / @mstevens317 (Telegram) |
| **Josh Cohen** | Partner, web/AI/marketing, authorized sender | @JoshMCohen (Telegram) / jcohen@capitalwealth.com |
| **Bryce Morgan** | Tech/website partner (Gullstack) | bmorgan@capitalwealth.com / @brycedmorgan (Telegram) |
| **Kayden Hicken** | Salesforce/operations manager | khicken@capitalwealth.com |
| **Chad Austin** | Lead Advisor (Wealth Associate), handles <$1M | SF ID: 005VS000002pzzbYAA |
| **Teresa Phillips** | Front desk, handles inbound calls | SF ID: 005VS000006jSHeYAM |
| **Brent Thompson** | Advisor | SF ID: 005Dm000002Xe0sIAC |
| **Darna** | Book launch specialist (Austin, TX), Amazon bestseller strategy, Snappy campaigns | — |
| **Leticia Stevens** | Mike's wife / partner | — |
| **Ann Vanderslice** | Federal benefits specialist (external/partner), flew in for Apr 9 seminar | — |
| **Ann Werts** | Regular Zoom meeting participant (appears in recording sync logs) | — |
| **Jake Klima** | AE VP, close friend of Mike, potential Advisors AI partner | — |
| **Harper** | Advisors Excel, website/marketing support | — |
| **Caden** (also spelled Kayden) | Mike's employee — Salesforce/operations | — |
| **Melvin (@MelvinGoodfellow_bot)** | Josh's AI design/copy assistant | Telegram bot |
| **Bogey** | Developer on Josh's team | — |
| **Veronica (VeronicaWealthBot)** | Federal benefits content analysis bot | — |

**Key Groups:**
- **Capital Wealth AI Team** (Telegram group, ID: -1003739927339) — Josh, Bryce, Winchester, Melvin
- **RetireRightBook** (Telegram group, ID: -5187947462) — Mike, Josh

---

## 8. Client Notes

### Mike Stevens (Primary Client)
- Based in Lehi, UT; regular travel to Dallas for professional football league (Bryce Morgan is president)
- 4 young children; family in Utah
- Has a broken foot (noted in March 2026 meetings)
- Was a Wealthbox CRM user before migrating to Salesforce (~$200K spent on SF developers pre-AI)
- Radio show anchor, book author, speaking at Advisors Excel events
- Working with book publisher (woman who left Scribe Media after they went bankrupt and held manuscript hostage; AmEx refunded)
- Has client "Wellness Mama" (~300K Instagram followers) for book promotion
- Interested in "Advisors AI" as separate product/business to sell to 500+ AE advisor firms at $3,500/month
- Salesforce forecasting: Mike is CEO; advisors submit Commit vs. Best Case weekly

### Jeff Blair (High-Value Lead — March 25, 2026)
- Submitted website form at 6:35 PM
- $1M-$2M savings, retirement + estate planning
- Phone: (801) 787-4221 | Email: jeffreyblair@gmail.com
- SF Lead ID: 00QVS00000TQQKj2AP
- Assigned to Mike Stevens

### Federal Leads
- 16,992 Utah federal employees in Salesforce (all with email)
- LeadSource: "Federal Employee 2026" | Status: Future Prospect
- Campaign: Federal Benefits 2026 (701VS00000dHgahYAC)
- Federal Agency field partially populated on ~3,446 leads
- Notable agencies: Hill AFB, IRS Ogden, VA SLC, Forest Service, USDA

### Radio Leads (CTM)
- 610 historical radio leads imported (2021–2026)
- All have phone numbers, no emails (CTM is phone-only)
- Ongoing: daily sync from CTM → SF

### Example Leads from Zoom Sync
- Todd Mendenhall & Susan Horner — successfully matched to SF Account
- Barry & Terri Whitson — synced
- Bryan Call — synced

---

## 9. Skills & Automations Built

### Salesforce Automations
- **Website webhook → SF Lead** — LIVE (webhook on capitalwealth.com forms)
- **CTM → SF Radio Lead sync** — LIVE (daily 7 AM cron, `ctm-to-sf-sync.py`)
- **Zoom → SF Call sync** — LIVE (hourly cron, `zoom-sf-call-sync.sh`)
- **Zoom → SF Recording sync** — LIVE (daily 6 PM, for Mike's cloud recordings)
- **GA4 → SF Campaign Task sync** — LIVE (daily 8 AM, `ga4-to-sf-sync.py`)
- **Discovery Visit Lead Attribution** (SF Flow + Apex: ZoomDiscoveryVisitTrigger) — LIVE
- **UTM → Campaign auto-mapper** — Built (`utm-to-campaign-sync.py`)
- **Zoom SMS send** — BLOCKED (phone:write:send_sms scope pending 70+ days)

### Email Templates Built (Salesforce)
**26 Branded Standard CW Templates:**
All SB7 / Straight Line / Voss / You-Centered rewrites. Topics include:
- Welcome — Watch This First
- You're Going to Love Your Visit
- Meeting Confirmation
- It Was Great Meeting You
- Your Retirement Strategy Is Ready
- Your Tax Strategy Visit Is Coming Up
- Your Strategic Review Is Scheduled
- Great News — Your Plan Is Approved
- Action Required — Funding Instructions
- Welcome to Capital Wealth
- Following Up After Our Last Visit
- We Missed You (appointment + workshop versions)
- Thank You for Your Time
- What To Do With Your 401(k)
- Hidden Opportunities at 59½
- Medicare Open Enrollment
- Medicare Made Simple
- Tax-Free Legacy Planning
- Smart Moves at RMD Age
- Protecting What You've Built
- Know Someone Who Could Use Our Help?
- A Quick Favor
- A Personal Note From Mike
- What to Expect — Your Discovery Visit (new)

**26 Federal Email Templates ("CW Federal: [Topic]"):**
All live in Salesforce, branded navy/gold, CTA → https://scheduler.zoom.us/chad-austin/discovery-visit
Full subject line list in daily notes (March 24, 2026). SF Template IDs documented.

**18 Video Email Templates** (Vimeo-embedded, vumbnail.com thumbnails + play button overlay)

### Print/Design Deliverables
- **Stage 0.5 One-Pager:** "CAPITAL WEALTH RETIREMENT MONEY MAP®" — Guerra-style, 3-column landscape (v11 current, GitHub Gist)
  - Gist: https://gist.github.com/AugmentAdvertise/e370e8fc02367a156c67ce2d69a7416b
- **Stage 1.5 Retirement Blueprint:** 6-page RSG-style PDF
  - Gist: https://gist.github.com/AugmentAdvertise/07d72b040f6191f6a51bab6ff2d8aea9
- **Federal Benefits Trifold v7–v12:** StoryBrand, patriotic, multiple versions (v12 = Josh-approved)
  - v12 GitHub Pages: https://augmentadvertise.github.io/cw-federal-trifold-v12/?bust=33
- **Ambassador Program Trifold v2:** "Just give us their name" referral framing
- **Advisors Excel Leave-Behind PDF + Demo Landing Page**
  - Gist: https://gist.github.com/AugmentAdvertise/e82a066f660ed32e5ebece60c78c1e70
- **Federal Benefits Landing Page** (for Bryce to deploy at federal.capitalwealth.com)
- **Mike's Book Charts:**
  - Chart 1: Highest Federal Marginal Tax Rate 1913–2026 (grayscale, 300 DPI)
  - Chart 2: S&P 500 Annual Returns + Intra-Year Declines 1999–2024 (landscape, grayscale)
- **Sequence-of-Returns Tables** (v1–v6, Jaime/Pat, real S&P data from Yahoo Finance)
  - Deployed: https://retire-table-deploy.vercel.app
- **3 Buckets graphic** (book interior, SVG/webpage)
- **CW Event Check-In app** (Salesforce Lightning, iPad-friendly)
- **Marketing KPI Dashboard** (SF, 24 components)

### Websites Built/Managed
- https://capital-wealth.vercel.app — main CW site
- https://capital-wealth-federal.vercel.app — federal benefits
- https://retire-right-now.vercel.app — book landing page (5-section simplified)

---

## 10. Errors & Learnings

### Key Errors & Fixes
1. **zoom-cli broken** — `@autome/zoom-cli` incompatible with Node.js v25.6.1. Fix: Use Zoom REST API directly via curl with S2S OAuth.
2. **Dashboard reports NO_DATA** — Reports were TABULAR format; dashboards need SUMMARY. Also `scope: "one"` showing only API user's data. Fix: Converted all to SUMMARY, scope=org.
3. **Dashboard dates frozen** — Reports had hardcoded `startDate: 2026-03-19`. Fix: Updated to relative dates (THIS_WEEK, THIS_YEAR, etc.).
4. **Zoom call sync — internal extensions** — Extensions < 10 digits were being processed. Fix: Silently skip internal extensions.
5. **Zoom recording sync — shell quoting** — `|` and `/` in description broke bash quoting. Fix: Rewrote worker to use newlines in description.
6. **Federal lead import email typo** — Dennis Statz email was "gmail.comm" (double m). Fix: Manual correction needed.
7. **Zoom SMS scope** — `phone:write:send_sms` is a RESTRICTED scope requiring Zoom account-level enablement. Ticket submitted March 26 (70+ days, no response). Escalation to Twilio recommended.
8. **WhoId null on Zoom events** — Zoom Scheduler events not creating/linking Leads. Fix: Deployed Apex trigger to parse prospect name from Event Subject.
9. **Snappy Kraken "view owner" bug** — Can't see leads not owned by Mike. Fix: Caden working with Snappy team on "view wall" setting.
10. **S2S OAuth credentials invalid (June 6)** — App may have been deactivated or secret rotated. Action: Josh must check Zoom Marketplace.
11. **Federal Agency field partial** — Background job SIGTERM'd after 3,446 updates. Still 23 unmatched companies (NASA, Dept of Education, SEC, etc.). Needs re-run.

### Key Learnings
- **COMMANDMENT:** Always ask Josh before making ANY changes in Asana, Salesforce, or Outlook. No exceptions.
- **Only work in "Marketing Projects"** GID: 1209939455976346 in Asana. Never touch other projects.
- Meeting title naming matters for Zoom → SF matching. Mike should title meetings with client name.
- Compliance language required in all client-facing copy; compliance team actively reviews.
- AE benchmark: Scale firms target $420K avg case size vs CW's $279K — significant gap to close.
- Municipal bond interest IS included in MAGI for both IRMAA and ACA subsidies.
- Snappy Kraken staying through book launch only; migrate to Salesforce Marketing after.

---

## 11. Content Catalog

### Process Documents (Gists)
- Stage 0.5 Guerra One-Pager v11: https://gist.github.com/AugmentAdvertise/e370e8fc02367a156c67ce2d69a7416b
- Stage 1.5 Retirement Blueprint: https://gist.github.com/AugmentAdvertise/07d72b040f6191f6a51bab6ff2d8aea9
- Advisors Excel Leave-Behind: https://gist.github.com/AugmentAdvertise/e82a066f660ed32e5ebece60c78c1e70

### Salesforce Email Templates
- 26 standard CW email templates (rewritten SB7/Voss/Straight Line)
- 26 federal email templates ("CW Federal: [Topic]")
- 18 Vimeo video email templates
- 1 new "What to Expect — Your Discovery Visit" template

### Google Docs
- 26 federal email review copy: https://docs.google.com/document/d/1vJnbwSPyAVOojvV5B0bl6OEjnpXvyTemSbMd_LXeiGM/edit
- CRM Process Doc: https://docs.google.com/document/d/1W3VAjdpcRamuvH6gZdfm1ZUBVofHuhmVRtWXMQoSuns/edit
- Mike's book manuscript: "The Federal Benefit Gap" (Google Doc ID: 1tTrruScIFjRCr-g9mVwZ8v2rfhOsn0_oVRkhnYupSJI)

### Output Files (local)
- `output/capital-wealth-process/` — PDFs v1-v11, HTML proofs, logos
- `output/federal-seminar-apr9/` — Trifolds v3-v11, emails, ads, landing page, talking points, BRAND-GUIDE.md
- `output/federal-trifold/` — trifold-v7.html, trifold-v7.pdf + images
- `output/advisors-excel-leave-behind.html`
- `output/advisor-day-in-the-life-script.md`
- `output/demo-scenarios-for-jake.md`
- `output/email-preview-meeting-confirmation.html`
- `output/compliance/sf-admin-security-guide.md`
- `output/federal-benefits-tool/architecture-plan.md`
- `output/capitalwealth-landing/` — index.html + screenshots
- `projects/retire-right-now/` — book landing page project

### Knowledge Base Articles (in `knowledge-base/`)
- Advanced Retirement Strategies (Roth conversion, 72(t), pension election, spending smile)
- 2026 IRMAA Thresholds and Medicare Planning
- International Finance (FBAR, FATCA, FTC, cross-border estate)
- Practice Management (difficult conversations, behavioral coaching, fiduciary duty, retention)
- Portfolio Construction Masterclass (Black-Litterman, Risk Parity, All-Weather, Permanent Portfolio)
- Behavioral Finance Advanced (Prospect Theory, biases, nudge theory, money scripts)
- Family Financial Planning (teaching kids money, prenups, sandwich generation)
- Insurance Deep Dives (underwriting, LI policy comparison, LIRP/IUL/PPLI, LTC, captive insurance, DI)
- Healthcare & Medicare Planning (ACA subsidy optimization, Medicare enrollment, IRMAA, HSA)
- Standard Disclaimers
- Client Onboarding Process
- Brand Voice Guide
- Compliance Rules
- Knowledge Base Index

---

## 12. Scripts & Technical Work

### CTM → Salesforce Sync (`scripts/ctm-to-sf-sync.py`)
- Polls Call Tracking Metrics API for new inbound calls
- Creates Salesforce leads (skips duplicates via phone number check)
- Maps 15 CTM radio sources to SF Campaign IDs
- Cron: daily 7 AM Boise | Auth: `~/.ctm-cli/config.json`

### GA4 → Salesforce Sync (`scripts/ga4-to-sf-sync.py`)
- Pulls last 7 days GA4 data for property 375072851
- Logs summary to Salesforce Task record
- Cron: daily 8 AM Boise | Auth: `config/ga4-service-account.json`

### UTM → Campaign Mapper (`scripts/utm-to-campaign-sync.py`)
- Maps UTM tags to SF Campaign IDs
- Updates Lead records with Campaign_Source_Type__c and LeadSource
- Config: `scripts/utm-campaign-map.json`

### Zoom → SF Call Sync (`skills/zoom/scripts/zoom-sf-call-sync.sh` + `zoom-sf-sync-worker.py`)
- S2S OAuth, polls Zoom for answered calls
- Matches to SF Contact/Lead by phone number
- Creates completed Task on match; "REVIEW NEEDED" Task for unmatched
- Dedup log: `~/.openclaw/workspace/skills/zoom/.zoom-sf-synced-calls.log`
- Cron: hourly

### Zoom → SF Recording Sync
- Pulls Mike's cloud recordings daily
- Creates Task on SF Account with recording link, duration, participants
- Match strategy: meeting topic → extract client name → SF Contact lookup
- Cron: daily 6 PM Boise

### Marketing Dashboard (`scripts/dashboard.py`)
- Flask server on port 5050
- Queries SF via CLI for lead/pipeline data
- 5-minute cache

### SF Apex: ZoomDiscoveryVisitTrigger
- Fires on Event insert where Subject contains "Discovery"
- Parses prospect name from Event Subject
- Finds/creates Lead, sets LeadSource=Website, populates Discovery_Meeting_Date__c
- Links WhoId, creates Campaign Member in "Discovery Visit — Website 2026"

### Retire Right Table (retire-table-deploy.vercel.app)
- Sequence-of-returns risk tables for Mike's book
- Python-generated HTML tables, rendered via headless Chrome
- v6 final: Real S&P 500 data (Yahoo Finance, 2001–2025)
- Jaime (2025→2001 sequence) ends $2,141,275 | Pat (2001→2025) runs out at ~age 77
- Deployed via Vercel: https://retire-table-deploy.vercel.app

### Book Charts (Python/matplotlib)
- Chart 01: Tax rate history 1913–2026 (5"×3.5" @ 300 DPI, grayscale)
- Chart 02: Annual returns + intra-year declines 1999–2024 (8.5"×5.5" landscape, grayscale)
- Python env: `/tmp/chartenv`
- Saved to: `~/.openclaw/media/`

---

## 13. Competitive Intelligence

### Jump AI (Primary Local Competitor)
- Location: Draper, UT (Pelion Buildings)
- Product: AI meeting transcription, client notes, email drafting for financial advisors
- Mike's assessment: "Really cool but very juvenile"
- Features: Runs in background during meetings, custom prompts, feeds into custom GPT
- Limitation: Only captures verbal cues, not visual/body language
- Mike's view: Like Zoom AI for free — useful but not transformative yet

### Adam Bruno (AE Advisor — AI Power User)
- Fort Myers, FL | 16 years in business | $42M AUM YTD (as of March 2026)
- Stack: Jump AI + Custom ChatGPT GPT loaded with all seminars/appointments/frameworks
- "Bring the Rain Report" — post-meeting: client psychological profile, hidden objections, emotional anchors
- Self-grading Advisor Scorecard (8 categories, 1-10 scale)
- "Retirement Rewind" — client-facing 1-page deliverable for meeting 2
- Relevance: Adam does this manually; Advisors AI can productize and automate it
- 45% of his closes were DIY investors

### Boss Financial (AE's Top Firm)
- AE's current #1 — dominates TV/radio/dinner seminars
- Does NOT do federal benefits (Mike's blue ocean opportunity)
- $2.53M FIA — "Modern Capital" is AE's #1 in this category
- Website: Josh's design direction is NOT trying to be "a little Boss" — boutique feel

### Driven Investments
- $168M AUM in 4 years via SDBA (Self-Directed Brokerage Account) focus
- Relevant as a competitor in the SDBA landing page initiative

### Advisors Excel (AE) — Partner/Opportunity
- Major financial advisor support organization: 500+ firms
- Makes money on overrides from stock portfolios and annuities
- Mission: "Helping good advisors become great business owners"
- Mike's relationship: Close personal friend Jake Klima (VP) — also partner in Hunt Logic
- Opportunity: "Advisors AI" — productized Winchester for AE advisor network
- Pricing target: $3,500/month vs. ~$15,000/month in employee salaries
- Mike says: "Someone's going to come out with this, whether it's Jump or Zox... I just want to get the head start"

### Market Context
- Largest wealth transfer in history (Boomer generation)
- Limited younger financial advisors entering industry
- Mike: "Early adopters of AI are going to extremely win" — 2-3 year window
- AE's tech platform map shows ~150 different tools in use across advisor firms

---

*End of Capital Wealth Knowledge Base Export — June 2026*
*Compiled by: Sir Winchester III | OpenClaw | Claude Sonnet 4.6*
