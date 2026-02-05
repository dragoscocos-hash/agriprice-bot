# AgriPrice Bot - Project Specification

## 📋 Project Overview
**Name:** AgriPrice Bot  
**Tagline:** WhatsApp-based agricultural price information for Indian farmers  
**Core Value:** Daily free price check + pay-per-use for additional queries  
**Target Market:** 150M Indian farmers (60% smartphone penetration)  
**Phase:** Research & Validation (Pre-MVP)

## 🎯 Problem Statement
Indian farmers lose 20-40% of income due to:
1. **Price asymmetry** - Don't know real market prices
2. **Information lag** - Rely on middlemen/traders
3. **App fatigue** - Multiple apps, poor connectivity
4. **Language barrier** - English-dominated interfaces

## 💡 Solution
**WhatsApp bot** providing:
- **Free daily price check** (any crop, any market)
- **Pay-per-use** for additional queries (₹1/check)
- **Weather alerts** (free with premium)
- **Vernacular support** (12+ Indian languages)
- **No app install required**

## 📊 Business Model

### Revenue Streams:
1. **Pay-per-use:** ₹1/additional price check (after free daily)
2. **Subscription:** ₹10/month (50 checks), ₹20/month (unlimited)
3. **Affiliate marketing:** Agri-inputs, equipment, financial services (5-15% commission)
4. **Data licensing:** Aggregated market insights to businesses

### Cost Structure:
- **WhatsApp API:** ₹0.13/message (utility category)
- **Data APIs:** Free (government e-NAM, AGMARKNET)
- **Servers:** ₹10,000/month (scalable)
- **Support:** ₹50,000/month (10 agents)
- **Marketing:** ₹100,000/month (scaling)

## 🛠️ Technical Architecture

### Data Sources:
1. **e-NAM API** (1,000+ mandis, real-time prices)
2. **AGMARKNET** (3,000+ markets, daily prices)
3. **IMD Weather API** (real-time forecasts)
4. **Cache strategy:** Daily fetch for stable crops, real-time for perishables

### Core Components:
1. **WhatsApp Bot** (Twilio/WhatsApp Business API)
2. **Price Engine** (data processing & caching)
3. **Wallet System** (Paytm/UPI integration)
4. **User Management** (profiles, preferences, balance)
5. **Analytics Dashboard** (usage, revenue, trends)

## 🚀 Go-to-Market Strategy

### Phase 1: Validation (2 weeks)
- **API integration test** (e-NAM, AGMARKNET)
- **WhatsApp bot prototype** (basic price lookup)
- **Farmer survey** (200 respondents, willingness to pay)
- **Pricing test** (₹1 vs ₹2 per check)

### Phase 2: Pilot (1 month)
- **Launch in 1 district** (Punjab or Maharashtra)
- **Target:** 1,000 farmers
- **Metrics:** Daily active users, conversion rate, revenue
- **Affiliate partnerships:** 2-3 agri-input companies

### Phase 3: Scale (3-6 months)
- **Expand to 5 states** (Punjab, Maharashtra, UP, Karnataka, Tamil Nadu)
- **Target:** 100,000 farmers
- **Revenue goal:** ₹1M/month
- **Team growth:** 20 support agents, 5 developers

## 📈 Success Metrics

### Validation Phase (Exit Criteria):
1. **Willingness to pay:** ≥40% of surveyed farmers
2. **API reliability:** ≥95% uptime
3. **Data accuracy:** ≥90% match with actual prices
4. **User retention:** ≥70% weekly active users

### Business Metrics:
- **Customer Acquisition Cost:** <₹50/farmer
- **Lifetime Value:** >₹200/farmer
- **Monthly Recurring Revenue:** ₹1M at 100,000 users
- **Gross Margin:** ≥60%

## ⚠️ Risks & Mitigation

### Technical Risks:
1. **API rate limits** → Cache strategy, multiple data sources
2. **WhatsApp policy changes** → Multi-channel strategy (SMS backup)
3. **Data inaccuracy** → Crowdsourced validation, farmer reports

### Market Risks:
1. **Government competition** → Better UX, faster updates
2. **Farmer resistance to pay** → Free tier, clear value proposition
3. **Low digital literacy** → Voice-based interface, local support

### Operational Risks:
1. **Cash flow** → Prepaid wallet, auto-top-up
2. **Support scalability** → AI chatbot, community moderators
3. **Regulatory compliance** → Legal review, transparent pricing

## 🎯 Competitive Landscape

### Direct Competitors:
1. **Kisan Suvidha** (Government) - Free, poor UX, infrequent updates
2. **AgriApp** (Private) - 5M+ downloads, app install required
3. **IFFCO Kisan** - Brand trust, promotional content

### Competitive Advantage:
1. **No app install** (WhatsApp native)
2. **Pay-per-use model** (matches farmer usage patterns)
3. **Vernacular support** (12+ languages)
4. **Hybrid revenue** (multiple streams reduce risk)

## 💰 Financial Projections

### Year 1:
- **Users:** 100,000 farmers
- **Paying users:** 30,000 (30% conversion)
- **Revenue:** ₹1.8M/month (€19,800)
- **Costs:** ₹1.2M/month
- **Profit:** ₹600,000/month (€6,600)

### Year 3:
- **Users:** 1M farmers
- **Paying users:** 300,000 (30% conversion)
- **Revenue:** ₹18M/month (€198,000)
- **Costs:** ₹10M/month
- **Profit:** ₹8M/month (€88,000)

## 🧑‍💻 Team Requirements

### Immediate (3 months):
- **1 Full-stack developer** (Node.js, WhatsApp API)
- **1 Data engineer** (API integration, caching)
- **2 Support agents** (farmer communication)
- **1 Marketing lead** (user acquisition)

### Scale (6-12 months):
- **3 Developers** (backend, frontend, mobile)
- **5 Support agents** (24/7 coverage)
- **1 Product manager**
- **1 Business development** (affiliate partnerships)

## 📅 Timeline

### Week 1-2: Validation
- API testing, survey design, prototype
- **Decision point:** Proceed based on survey results

### Week 3-4: MVP Development
- Basic bot, wallet system, admin dashboard
- **Launch:** Pilot with 100 farmers

### Month 2: Pilot Optimization
- Feature refinement, pricing optimization
- **Scale:** 1,000 farmers

### Month 3-6: Regional Expansion
- Add languages, affiliate partnerships
- **Goal:** 10,000 farmers, ₹100,000/month revenue

## 🎯 Next Immediate Actions

1. **Test e-NAM API** (check data availability, rate limits)
2. **Design farmer survey** (willingness to pay, usage patterns)
3. **Create WhatsApp bot prototype** (basic price lookup)
4. **Research payment gateways** (Paytm, UPI integration)
5. **Identify pilot district** (based on smartphone penetration, crop diversity)

## 📝 Notes & Decisions

### Key Decisions Made:
1. **Primary channel:** WhatsApp (not app)
2. **Revenue model:** Pay-per-use + subscription hybrid
3. **Data strategy:** Cached daily prices + real-time for perishables
4. **Monetization:** Multiple streams (usage fees, affiliates, data)

### Open Questions:
1. Exact pricing points (₹1 vs ₹2 per check)
2. Free tier features (weather included?)
3. Affiliate partner selection criteria
4. Pilot district selection

---

**Last Updated:** 2026-02-02  
**Status:** Research Phase  
**Next Review:** 2026-02-05 (after API testing & survey results)