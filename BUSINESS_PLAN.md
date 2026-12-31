# COUNTERWEIGHT — Business Plan
## Human Negotiation Intelligence for B2B Spend

---

## 1. Executive Summary

COUNTERWEIGHT is a platform that deploys vetted human negotiators to renegotiate long-tail indirect spend categories for SMB and mid-market companies. Unlike SaaS-procurement players (Vendr, Tropic) or analog cost-reduction franchises (Schooley Mitchell, ERA), COUNTERWEIGHT combines a modern platform with a proprietary benchmark intelligence database and audit-grade savings verification.

**The anti-AI moat:** negotiation requires human rapport, real-time judgment, and relationship capital with vendor representatives — none of which can be replicated by algorithms. AI serves as the productivity layer behind the human, never the product itself.

**Financial highlights:**
- Seed required: $600K (18-month runway)
- Break-even: Month 15–19
- Year 3: $3.8M revenue, $480K EBITDA (13%)
- CAC:LTV ratio: ~1:15–18 (best in portfolio)

---

## 2. Value Proposition

### For the Overwhelmed Ops Manager (SMB Wedge)
> "We'll renegotiate your waste, processing, and telecom contracts — you pay nothing unless savings land, and only 20–25% of year-one savings."

- **Zero budget approval needed:** Contingency pricing defeats procurement friction
- **Found money:** Savings come from spend you're already burning
- **No expertise required:** We bring category knowledge you don't have

### For the Lean-Machine CFO (Core Mid-Market)
> "Vendr covers your SaaS. We cover everything else — freight, insurance, utilities, waste — with audit-grade verification that feeds your board reporting."

- **Documented savings:** CPA-ready verification packs for board/audit requirements
- **Multi-category program:** One relationship, 4–6 categories over 2–3 years
- **Benchmark intelligence:** Real pricing data from thousands of negotiations

### For the PE Operating Partner (Highest-Leverage Channel)
> "One relationship → 10–40 portfolio companies. Portfolio-wide cost discipline with compounding benchmark data."

- **Portfolio-wide audits:** Free initial audit as beachhead offer
- **Cross-portfolio benchmarking:** Data compounds across portfolio companies
- **100-day plan alignment:** Immediate cost wins for new acquisitions

---

## 3. Market Analysis

### TAM / SAM / SOM

| Layer | Size | Basis |
|-------|------|-------|
| **TAM** | $10–13T/yr | Total US business spend on external goods/services |
| **Fee pool TAM** | ~$8–18B/yr | Long-tail indirect categories at 20–25% success fee |
| **SAM** | ~200–250K firms | US mid-market (200–5,000 employees) with $2–10M addressable indirect spend |
| **SOM (3yr)** | $25–45M | 300–500 clients × $60–120K/yr blended |

### Target Personas

| Persona | Profile | Trigger | Why They Say Yes |
|---------|---------|---------|------------------|
| **Overwhelmed Ops Manager** | 50–300 employees, procurement is 1 of 9 jobs | Auto-renewal notice, invoice spike | Zero budget approval; paid from savings |
| **Lean-Machine CFO** | 500–5,000 employees, 1–3 person procurement | Budget cycle, PE pressure | Audit-grade verification for board |
| **PE Operating Partner** | Manages 5–40 portfolio companies | New acquisition, 100-day plan | One sale = 10–40 clients |

### Competitive Landscape

| Competitor | Position | Vulnerability |
|------------|----------|---------------|
| **Vendr/Tropic** | SaaS-procurement leaders | SaaS-only; long tail requires different expertise |
| **Schooley Mitchell** | Franchise, exactly our categories | Analog, no benchmark network, quality variance |
| **ERA / SIB** | Contingency cost consultants | Enterprise-skewed, low tech, weak mid-market brand |
| **Big-4 consultancies** | Enterprise advisory | Won't take 500-employee contingency deals |
| **Category specialists** | Freight brokers, payment auditors | Often conflicted (paid by vendors) |

### Beachhead Market
**Categories:** Waste management + payment processing + telecom (clean launch, no licensing issues, verifiable within 90 days)
**Segment:** Companies with 100–1,000 employees and $10–100M revenue
**Channel:** 2–3 regional PE firms with 10+ portfolio companies each (free portfolio audit as wedge)

---

## 4. Technology & Architecture

### Platform Overview
Web-first (negotiators and clients are desktop workers) with three personas: client portal, negotiator workbench, and admin/ops.

**Key components:**
1. **Engagement State Machine** — intake → mandatory baseline capture (hashed, locked) → negotiator match → negotiation phases → settlement → savings verification → bonus calculation
2. **Baseline & Savings Ledger** — Hash-chained, WORM-style storage of incumbent quotes and final terms. Savings = documented baseline vs executed price, signed by client at close-out
3. **Negotiator Workbench** — Caseload dashboard, category playbooks, benchmark lookup, outreach sequencing, counteroffer tracking, AI co-pilot (drafts only; human decides)
4. **Category Intelligence Store** — Structured outcome data per category/vendor/region: conceded discounts, terms won, cycle times. The compounding IP asset
5. **Billing Engine** — Hybrid retainer + bonus, invoiced automatically from the ledger

### Trust & Safety
- **Immutable baseline capture:** Mandatory step-1; no baseline → engagement can't open
- **Conflict-of-interest disclosure:** Negotiators declare prior vendor relationships
- **Client sign-off gates:** Settlement terms and savings computation require client e-signature
- **Confidentiality architecture:** Need-to-know access; full audit trail

### Tech Stack
- **Web:** React + TypeScript (client portal + workbench as one SPA)
- **Backend:** TypeScript (Node/NestJS), PostgreSQL, S3-compatible doc store with WORM retention
- **Audit:** Append-only audit log with external hash anchoring
- **E-sign:** DocuSign or Dropbox Sign API
- **Payments:** Stripe + ACH

### MVP Scope (90 days)
One category, 3 negotiators, 15 engagements. Mandatory baseline capture, basic workbench, client portal, savings ledger. Target: ≥10 closed engagements, ≥60% average concession, zero attribution disputes.

---

## 5. Financial Plan

### Revenue Model

| Line | Pricing | Notes |
|------|---------|-------|
| Monitoring retainer | $1,500–3,000/mo | Covers ~50% of negotiator loaded cost |
| Contingency fee | 20–25% of verified savings | Billed monthly 1/12 as savings realized |
| Multi-category program | Retainer + % tier discount | LTV engine: 4–6 categories over 2–3 years |
| Partner network | 60/40 rev-share | Variable-cost scaling with semi-retired experts |

**Blended engagement fee:** $16–18K

### Unit Economics

| Metric | Salaried Model | Partner Network |
|--------|---------------|-----------------|
| Avg engagement fee | $17K | $17K |
| Direct cost | $8–9K | $10.2K (60% share) |
| Platform gross profit | $8K (~48%) | $6.8K (~40%) |
| Blended GM (with retainer) | ~55% | ~48% |
| CAC | $3–5K | $3–5K |
| LTV (GP basis) | $70–80K | $70–80K |
| **CAC:LTV** | **1:15–18** | **1:15–18** |

### 3-Year Projections

| | Year 1 | Year 2 | Year 3 |
|---|--------|--------|--------|
| Engagements completed | 22 | 65 | 130 |
| Retainer clients (exit) | 8 | 30 | 70 |
| Contingency revenue | $380K | $1.1M | $2.2M |
| Retainer revenue | $130K | $620K | $1.6M |
| **Total revenue** | **$510K** | **$1.72M** | **$3.8M** |
| Blended gross margin | 52% | 54% | 55% |
| EBITDA | −$190K | −$70K | **+$480K (13%)** |

### Capital & Break-Even
- **Seed:** $600K (negotiators $380K, benchmark data $80K, sales $90K, legal $50K)
- **Break-even:** ~10–12 concurrent engagements + 25 retainer clients → Month 15–19
- **Working capital rule:** ≥5 months of payroll in cash at all times
- **Kill-switch:** If avg verified savings <8% of addressable spend after 15 engagements → reprice or exit

---

## 6. Operations & Implementation

### Operating Model
1. **Onboarding (Week 0–2):** Client connects AP data + contract vault. Flagging engine surfaces renewals, auto-renewal clauses, surcharge anomalies
2. **Pod assignment:** 2–3 negotiators per client per category. 90-min kickoff with priority matrix
3. **Negotiation sprint:** Deal file with benchmark pack, alternative-vendor shortlist. Person-to-person negotiation only
4. **Close & verify:** Terms documented; 2 invoice cycles tracked; savings confirmed vs pre-agreed benchmark; CPA pack issued

### Supply-Side Strategy
- **Archetype A:** Former category buyers/procurement managers (15+ yrs, relationship books intact)
- **Archetype B:** Vendor-side alumni (ex-carrier pricing managers, ex-waste-hauler sales) — **secret weapon**
- **Archetype C:** Contract attorneys for disputes/recovery
- **Recruiting:** ISM, CSCMP, logistics alumni networks, fractional-exec platforms
- **Compensation:** Base + bonus tied to client-verified savings (never gross claimed)

### Quality Control
- Benchmark DB governance: quarterly review by category council
- 20% of closed deals re-audited for scope-equivalence
- CPA verification pack on every engagement
- Vendor-side reputation tracking (bad-faith vendors flagged across pods)
- Independent savings verification function (separate from negotiating pods)

### Key Partnerships
| Partner | Role |
|---------|------|
| CPA firms | Referral channel + third-party verification stamp |
| Ramp/Brex/Coupa/QuickBooks | Invoice data feed, marketplace listing |
| Freight brokers/3PLs | Alternative-vendor bench |
| ISM/CSCMP | Negotiator supply + member outreach |
| Insurance brokers | Premium co-negotiation (partner, not direct) |

### 90-Day Pilot Plan
- **Days 1–20:** Benchmark methods for 3 categories, engagement letter templates, hire 4 negotiators
- **Days 21–45:** Sign 5 clients via CPA referrals, complete onboarding, open 8–12 engagements
- **Days 46–75:** ≥4 closed negotiations, ≥$150K aggregate verified savings
- **Days 76–90:** CPA packs issued, NPS measured, gate metrics reviewed

### Team (Year 1)
Managing Director (1), Category Leads (3), Negotiators (6→12), Savings Verification Analysts (2), Client Success (1), Ops/Platform (1)

---

## 7. Innovation & Differentiation

### The Real Innovation: Benchmark Flywheel
Every negotiation feeds a proprietary pricing-intelligence base: real contract terms, real rates, real concession patterns. After 100 freight negotiations, COUNTERWEIGHT knows what the carrier will concede before the call starts. **Negotiation is the data-collection event.**

### Honest Positioning
> "Category is served; the experience is prehistoric. We are the modernization play, not the creation play."

The long-tail categories ARE served by Schooley Mitchell, ERA, and regional brokers. The white space is the **form factor**: no player combines platform UX + benchmark intelligence + contingency pricing + vetted specialist negotiators.

### Defensibility / Moat
1. **Proprietary benchmark data** by category/region — compounds with every deal
2. **Negotiator-side relationship capital** — human rapport with vendor reps, years to build
3. **Verified-outcome track record** — published win-rate becomes a trust asset
4. **Switching costs via baseline documentation** — embedded in client's renewal calendar

### Why Now
1. Post-2021 vendor price inflation across freight, insurance, utilities
2. Vendors deploying AI pricing/renewal engines — creating the asymmetry we sell against
3. Vendr/Tropic proved the contingency model while leaving the long tail empty
4. SMB cost pressure makes "pay from savings" the most sellable B2B price model

---

## 8. Risks & Mitigations

| Risk | Severity | Mitigation |
|------|----------|------------|
| Savings verification disputes | HIGH | Mandatory baseline lock; benchmark-method clause in SOW; independent verification pod; CPA packs |
| Negotiator scarcity | HIGH | Partner network (60/40 rev-share); vendor-side alumni recruiting; playbooks for ramp |
| Revenue lumpiness | MEDIUM | Hybrid retainer; monthly billing of contingency; ≥5 months payroll cash buffer |
| Vendr category expansion | MEDIUM | Move fast into long tail; benchmark data moat compounds |
| Insurance licensing | MEDIUM | Partner with independent brokers; never direct placement advice |
| Incumbent franchise copy | LOW-MED | Platform + data moat; franchise quality variance is our wedge |

---

*Prepared by the Kvasir Innovation Team. December 2026.*
