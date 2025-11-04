# Software Vision Document
## Integrated Wealth Tracker: Dividend Portfolio + Crypto Holdings

**Version:** 2.0  
**Date:** October 19, 2025  
**Author:** Kaqfa

---

## 1. Vision Statement

### 1.1 Product Vision

**"Menyederhanakan wealth accumulation strategy yang kompleks menjadi actionable decisions dalam hitungan menit, bukan jam."**

Integrated Wealth Tracker adalah personal wealth management platform yang mengintegrasikan dividend investing strategy dengan crypto accumulation dalam satu dashboard intuitif, memungkinkan investor semi-aktif untuk:

1. **Track** - Monitor complete net worth (stocks, crypto, cash) dalam single view
2. **Analyze** - Automated health check dengan tier-specific intelligence
3. **Decide** - Data-driven rotation & rebalancing recommendations
4. **Execute** - Streamlined dividend deployment & DCA scheduling
5. **Learn** - Historical performance insights untuk continuous improvement

---

### 1.2 Problem Statement

**Current Pain Points:**

**For Dividend Investors:**
- Manual spreadsheet tracking rawan error & time-consuming
- Quarterly review butuh 2-3 jam compile data dari berbagai sumber
- Rotation decision subjektif, sering influenced by emotion atau FOMO
- Sulit maintain tier allocation target (drift tidak terdeteksi)
- Dividend deployment ad-hoc, tidak konsisten

**For Crypto DCA Investors:**
- Tracking average cost manual & prone to mistakes
- DCA schedule sering missed atau inconsistent
- Tidak ada visibility bagaimana crypto fit dalam overall wealth picture
- Sulit evaluate apakah strategy profitable vs alternative

**The Core Problem:**
> **"Strategi investasi yang bagus (layered dividend + crypto DCA) menjadi tidak efektif karena execution complexity & lack of systematic tracking."**

---

### 1.3 Solution Overview

**Integrated Wealth Tracker solves this by:**

**1. Centralized Portfolio Management**
- Single source of truth untuk semua assets (stocks, crypto, cash)
- Real-time net worth calculation
- Clear visibility of asset allocation

**2. Intelligent Automation**
- Automated health check dengan tier-specific logic
- Flag-based decision system (red/yellow/green)
- Sector outlook integration untuk better rotation timing
- Rebalancing alerts when tier drift significant

**3. Systematic Dividend Deployment**
- Pre-configured split rules (crypto/cash/reinvest)
- One-click deployment execution
- Auto-generate DCA schedule dari dividend allocation
- Track deployment completion

**4. Disciplined DCA Execution**
- Schedule-based reminder system
- Transaction logging dengan average cost tracking
- Progress visualization (actual vs planned)
- Performance analysis (crypto ROI)

**5. Data-Driven Decision Support**
- Rotation recommendation based on health check + sector outlook
- Rebalancing simulation (preview impact before execute)
- Watchlist dengan tier-tagging untuk quick replacement
- Historical performance untuk validate strategy

---

## 2. Target User Profile

### 2.1 Primary User Persona

**Name:** The Semi-Active Dividend Rotator  
**Age:** 25-40  
**Investment Experience:** Pemula-Menengah (2-5 tahun)  
**Investment Capital:** Rp 50-500 juta  
**Monthly Contribution:** Rp 500k - 5jt  

**Characteristics:**
- 🎯 Goal-oriented: Target wealth accumulation jangka panjang (5-10+ tahun)
- 📊 Analytical: Suka research, baca laporan keuangan, ikuti podcast investasi
- ⏰ Time-constrained: Kerja full-time, tidak bisa monitor market every day
- 💡 Growth mindset: Mau belajar crypto tapi masih cautious
- 🔄 Semi-active: Mau rotasi quarterly, tapi tidak ingin day trading
- 📱 Tech-savvy: Comfortable dengan apps & spreadsheet

**Investment Behavior:**
- Review portfolio: Weekly (quick check), Quarterly (deep dive)
- Research frequency: 2-3x per week (evenings, weekends)
- Decision style: Data-driven dengan pertimbangan fundamental
- Risk tolerance: Moderat → Agresif (willing to take calculated risks)
- Preferred tools: Stockbit (screening), YouTube (education), Podcast (update)

**Pain Points:**
- "Spreadsheet saya makin kompleks, sulit maintain"
- "Sering lupa kapan terakhir review saham X"
- "DCA crypto sering miss schedule karena manual reminder"
- "Dividend deployment nggak konsisten, kadang lupa split-nya"
- "Nggak tahu portfolio saya underweight atau overweight di sector tertentu"

**Success Criteria:**
- "Quarterly review < 30 menit"
- "DCA execution rate >80%"
- "Rotation decision lebih confident & data-backed"
- "Portfolio return beat IHSG by 3-5%"

---

### 2.2 Secondary User Personas

**Persona 2: The Cautious Beginner**
- Baru mulai invest 6-12 bulan
- Portfolio < Rp 50 juta
- Butuh guidance lebih banyak
- Use Case: Simplified version (focus on Core tier only)

**Persona 3: The Advanced Optimizer**
- Experienced investor (5+ tahun)
- Portfolio > Rp 500 juta
- Want advanced features (backtesting, tax optimization)
- Use Case: Full feature access + advanced analytics

---

## 3. Product Positioning

### 3.1 Market Positioning

**Category:** Personal Wealth Management / Investment Portfolio Tracker

**Positioning Statement:**
> "For semi-active dividend investors who want to integrate crypto accumulation strategy, Integrated Wealth Tracker is the only portfolio management platform that combines automated health monitoring, intelligent rotation recommendation, and systematic DCA execution in one unified dashboard—making complex wealth strategies simple to execute."

**Differentiation:**

| Feature | Our Solution | Existing Tools |
|---------|-------------|----------------|
| **Asset Coverage** | Stocks + Crypto + Cash integrated | Siloed (separate apps for stocks & crypto) |
| **Health Check** | Automated with tier-specific logic | Manual analysis required |
| **Rotation Support** | Recommendation based on flags + sector | User decides everything manually |
| **DCA Management** | Schedule + reminder + tracking | Manual execution (exchange-dependent) |
| **Dividend Deployment** | Systematic split + tracking | Ad-hoc manual allocation |
| **Decision Support** | Data-driven recommendations | Informational dashboards only |

**Key Competitive Advantages:**
1. ✅ **Holistic View** - Single dashboard untuk complete net worth
2. ✅ **Intelligent Automation** - Reduce decision time dari jam ke menit
3. ✅ **Strategy-Aligned** - Built specifically untuk layered dividend + crypto DCA strategy
4. ✅ **Execution Focus** - Not just tracking, but support execution dengan reminders & checklists

---

### 3.2 Competitive Landscape

**Direct Competitors:** (Partial overlap)
- **Stockbit Portfolio:** Good for stock tracking, no crypto, no health check automation
- **RTI Business:** Stock analysis, no portfolio management
- **Pintu/Tokocrypto:** Crypto trading & DCA, no stock integration
- **Excel/Google Sheets:** Flexible but manual, no intelligence

**Indirect Competitors:**
- **Ajaib/Bibit:** Robo-advisor (passive, not for active rotation)
- **Personal Capital (US):** Comprehensive but not Indonesia-focused

**Our Niche:**
> "Portfolio tracker + decision support untuk strategi dividend rotation + crypto DCA—specifically for Indonesian retail investors."

**Market Gap We Fill:**
- No existing tool combines Indonesian stock dividend tracking dengan crypto DCA dalam single platform
- No tool provides automated health check dengan rotation recommendation
- No tool systematically manages dividend deployment workflow

---

## 4. Product Goals & Success Metrics

### 4.1 Primary Goals

**Goal 1: Reduce Portfolio Management Overhead**
- **Current State:** 2-3 jam per quarterly review
- **Target:** < 45 menit per quarterly review
- **Metric:** Average time to complete health check + rotation decision
- **Success Criteria:** 80% of reviews completed in <45 min

**Goal 2: Increase DCA Execution Consistency**
- **Current State:** 50-60% DCA execution rate (banyak yang missed)
- **Target:** >80% DCA execution rate
- **Metric:** (Executed DCA / Scheduled DCA) × 100%
- **Success Criteria:** User maintain >80% execution rate for 6+ months

**Goal 3: Improve Rotation Decision Quality**
- **Current State:** Rotation subjektif, sering regret decision
- **Target:** Data-backed rotation dengan clear rationale
- **Metric:** User confidence survey (1-10 scale)
- **Success Criteria:** Average confidence score >7/10 for rotation decisions

**Goal 4: Maintain Strategic Discipline**
- **Current State:** Tier allocation drift unnoticed
- **Target:** Keep tier drift <15% most of the time
- **Metric:** % of time tier allocation within ±15% of target
- **Success Criteria:** >80% of time within acceptable drift

---

### 4.2 Key Performance Indicators (KPIs)

**Usage Metrics:**
- Daily Active Usage: Target 10-15% (not daily-use app by design)
- Weekly Active Usage: Target 40-50%
- Monthly Active Usage: Target 90%+
- Quarterly Review Completion Rate: Target 95%+

**Feature Adoption:**
- Health Check Usage: 90%+ of users per quarter
- DCA Schedule Setup: 70%+ of users
- Dividend Deployment: 85%+ of dividend logged & deployed
- Watchlist Usage: 60%+ of users maintain active watchlist

**Outcome Metrics:**
- Portfolio Return vs IHSG: Target beat by 2-5% (user survey)
- Strategy Adherence: 80%+ users follow tier allocation guideline
- User Retention: 6-month retention >70%
- User Satisfaction (NPS): Target >50

---

## 5. Product Principles

### 5.1 Core Design Principles

**1. Simplicity Over Complexity**
- Prioritize clarity over feature richness
- If feature adds complexity without proportional value → skip atau defer
- UI should be self-explanatory (minimal tooltips needed)

**2. Execution Over Information**
- Not just "show data", but "guide action"
- Every insight should lead to clear next step
- Reduce decision paralysis dengan recommendation system

**3. Systematic Over Ad-hoc**
- Encourage consistent behavior (schedules, reminders, checklists)
- Make "doing the right thing" the path of least resistance
- Automate repetitive tasks

**4. Integrated Over Siloed**
- Single source of truth untuk all assets
- Show relationships (dividend → crypto DCA → net worth)
- Cross-asset insights (e.g., "deploy cash to rebalance tier")

**5. Progressive Disclosure**
- Start simple (core features for beginners)
- Gradually reveal advanced features as user grows
- Allow customization without overwhelming default experience

**6. Mobile-First, Desktop-Enhanced**
- Core workflows optimized for mobile (quick check, log transaction)
- Deep analysis better on desktop (quarterly review, performance analysis)
- Responsive design untuk seamless switching

---

### 5.2 User Experience Principles

**Speed:**
- Page load <2 sec
- Core action (log dividend, add holding) <30 sec
- Quarterly review completion <45 min

**Clarity:**
- Use visual indicators (🟢🟡🔴) instead of long text explanations
- Show numbers that matter, hide noise
- Clear call-to-action buttons

**Trust:**
- Transparent calculations (show formula, not just result)
- Allow user override (AI suggests, user decides)
- Data integrity (audit trail, undo capability)

**Flexibility:**
- Support diverse strategies (not one-size-fits-all)
- Configurable rules (deployment split, target allocation)
- Optional features (can skip Growth tier if not interested)

---

## 6. Product Roadmap

### 6.1 Version Timeline

**v1.0 - Foundation (MVP)** [Months 1-4]
- ✅ Core portfolio tracking (stocks with tiers)
- ✅ Basic health check (High-Yield tier focus)
- ✅ Dividend logging
- ✅ Crypto holdings tracking (BTC + ETH)
- ✅ DCA transaction log
- ✅ Cash reserve tracking
- ✅ Integrated dashboard

**v2.0 - Intelligence** [Months 5-7]
- 🔄 Automated health check (all tiers)
- 🔄 Rotation recommendation
- 🔄 Rebalancing logic
- 🔄 DCA schedule & reminder
- 🔄 Dividend deployment workflow
- 🔄 Sector indicators

**v3.0 - Optimization** [Months 8-10]
- 📋 Advanced analytics (CAGR, Sharpe, etc)
- 📋 Goal tracking
- 📋 Opportunity deployment
- 📋 Performance comparison (vs benchmark)
- 📋 Export & reporting (PDF, CSV)

**v4.0 - Automation** [Months 11-14]
- 🚀 Price API integration (Yahoo Finance)
- 🚀 Push notifications (reminders, alerts)
- 🚀 Mobile app (React Native)
- 🚀 Backtesting engine

**v5.0 - Intelligence+** [Months 15+]
- 🤖 ML-based rotation timing prediction
- 🤖 AI assistant (natural language queries)
- 🤖 Tax optimization suggestions
- 🤖 Risk analysis (Monte Carlo simulation)

---

### 6.2 Feature Prioritization Framework

**Must Have (P0):**
- Critical for core workflow
- Without this, strategy cannot be executed
- Examples: Holdings CRUD, Health Check, Dividend Deployment

**Should Have (P1):**
- Significantly improves user experience
- Reduces friction or saves time
- Examples: Rebalancing, Watchlist, DCA Schedule

**Nice to Have (P2):**
- Adds value but not essential
- Can be deferred without impacting core value
- Examples: Goal Tracking, Advanced Charts, Backtesting

**Won't Have (This Version):**
- Out of scope or low ROI
- Can be added later if demand emerges
- Examples: Social features, Multi-currency, Tax filing

---

## 7. Technical Vision

### 7.1 Architecture Principles

**1. Modular & Maintainable**
- Clean separation of concerns (UI / Business Logic / Data)
- Reusable components
- Clear naming conventions
- Minimal tech debt

**2. Scalable (Within Reason)**
- Support single user with 50+ holdings without performance issue
- Can extend to multi-user in future (but not v1.0 priority)
- Database design allows historical data retention (5+ years)

**3. Offline-Capable (Future)**
- Core features work offline (read-only in v1.0)
- Sync when online (for cloud-based deployment)
- Local-first architecture (if desktop app)

**4. Secure & Private**
- User data privacy (no data sharing without consent)
- Secure storage (encryption at rest for sensitive data)
- Backup & restore capability

**5. Developer-Friendly**
- Clear documentation
- Consistent code style
- Easy to extend (plugin architecture for future integrations)

---

### 7.2 Technology Strategy

**Phase 1 (MVP):** Keep It Simple
- **Stack:** Next.js (full-stack) + PostgreSQL (Supabase) + Tailwind
- **Deployment:** Vercel (frontend) + Supabase (backend/DB)
- **Why:** Fast iteration, low maintenance, single developer friendly

**Phase 2 (Scale):** Optimize as Needed
- Add caching layer (Redis) if performance issue
- Background jobs (for scheduled tasks like reminders)
- Mobile app (React Native) if web adoption strong

**Phase 3 (Intelligence):** Add AI/ML Layer
- Python microservice untuk ML models
- Separate service untuk backtesting & simulation
- API-first design untuk extensibility

**Non-Negotiables:**
- ✅ Must be mobile-responsive (not optional)
- ✅ Must have data export (user owns their data)
- ✅ Must be fast (no slow queries, optimize early)

---

## 8. Success Vision (3-Year Outlook)

### 8.1 Year 1: Foundation & Validation
**Goal:** Build MVP, validate product-market fit

**Metrics:**
- Active users: 1 (you!) → validate strategy works
- Features: Complete v1.0-v2.0 roadmap
- Feedback: Iterate based on real usage
- Outcome: Portfolio return beat IHSG, strategy proven effective

**Success Looks Like:**
- "Quarterly review sekarang 30 menit, dulu 3 jam"
- "DCA execution rate 90%, nggak pernah miss lagi"
- "Rotation decision lebih confident, ada data backing"

---

### 8.2 Year 2: Optimization & Growth
**Goal:** Polish product, potential expand to close friends/family

**Metrics:**
- Active users: 1-5 (trusted circle)
- Features: Complete v3.0 (analytics, goal tracking)
- Performance: Validate strategy across different market conditions
- Automation: Reduce manual work by 70%+

**Success Looks Like:**
- "App jalan otomatis, tinggal approve recommendations"
- "Dividend deployment 1-click, done"
- "Net worth visible real-time, kapanpun butuh"

---

### 8.3 Year 3: Intelligence & Scale (Optional)
**Goal:** Add AI/ML, consider broader rollout

**Metrics:**
- Active users: 5-50 (if opened to public/paid)
- Features: Complete v4.0-v5.0 (ML predictions, mobile app)
- Revenue: Optional monetization (if scaled)
- Impact: Help more retail investors succeed

**Success Looks Like:**
- "App predict kapan waktu bagus untuk rotasi sector"
- "Backtesting shows strategy beat buy-and-hold by 8% annually"
- "Community of disciplined dividend + crypto investors"

**Note:** Scale-up is OPTIONAL. Primary focus tetap personal use & strategy validation.

---

## 9. Risks & Mitigation

### 9.1 Product Risks

**Risk 1: Over-engineering (High Probability, Medium Impact)**
- **Description:** Build terlalu banyak features, delay MVP
- **Mitigation:** Strict adherence to MVP scope, defer P2 features
- **Contingency:** Regular scope review, cut features if timeline slip

**Risk 2: Poor UX leads to abandonment (Medium, High)**
- **Description:** App too complex, user prefer manual spreadsheet
- **Mitigation:** User testing (with yourself!), iterate on UX early
- **Contingency:** Simplify ruthlessly, focus on 3-5 core workflows

**Risk 3: Strategy tidak work (Low, Critical)**
- **Description:** Layered dividend + crypto strategy underperform
- **Mitigation:** This is investment strategy risk, not product risk
- **Note:** App success ≠ investment success (app tracks strategy, not guarantee returns)

**Risk 4: Data accuracy issues (Medium, High)**
- **Description:** Calculation errors, data loss
- **Mitigation:** Comprehensive testing, audit trail, backup
- **Contingency:** Manual override capability, export frequently

---

### 9.2 Technical Risks

**Risk 1: Database performance (Low, Medium)**
- **Mitigation:** Index properly, optimize queries, pagination
- **Contingency:** Upgrade Supabase tier if needed

**Risk 2: Third-party dependency failure (Medium, Low)**
- **Mitigation:** Fallback to manual input if API down
- **Contingency:** Multiple data sources, graceful degradation

**Risk 3: Security breach (Low, Critical)**
- **Mitigation:** Follow security best practices, encrypt sensitive data
- **Contingency:** Local backup, no credit card/broker credentials stored

---

## 10. Measuring Success

### 10.1 Definition of Success (6 Months Post-Launch)

**Product Success:**
- ✅ All P0 features working without major bugs
- ✅ Quarterly review completion time <45 min (vs 2-3 hr baseline)
- ✅ DCA execution rate >80%
- ✅ Zero data loss incidents

**User Success:**
- ✅ User (you) prefer app over spreadsheet 100% of time
- ✅ Rotation decisions feel more confident (subjective 8/10)
- ✅ Portfolio adherence to strategy >90%
- ✅ Net worth growth tracked accurately

**Strategic Success:**
- ✅ Portfolio return beat IHSG by 2%+ (validate strategy works)
- ✅ Dividend income growing YoY
- ✅ Crypto accumulation on track (DCA consistency)
- ✅ Financial goals progress measurable

**Learning Success:**
- ✅ Data insights drive better decisions (e.g., "Sector X consistently underperform, reduce allocation")
- ✅ Strategy refinement based on backtested data
- ✅ Continuous improvement of investment process

---

### 10.2 What Success Does NOT Mean

❌ **NOT Success:** App has 100 users (not the goal for personal use)  
❌ **NOT Success:** Every feature imaginable is built (focus > features)  
❌ **NOT Success:** Portfolio always green (market risk is inherent)  
❌ **NOT Success:** Zero time required (semi-active by design)  

✅ **IS Success:** App makes investing process systematic, data-driven, and less stressful

---

## 11. Conclusion

### 11.1 The North Star

**"Turn complex wealth accumulation strategy into simple, repeatable habits."**

This software exists to answer one fundamental question:

> **"How do I consistently execute a disciplined investment strategy when I have limited time and cognitive bandwidth?"**

By systematizing the process—from health checks to dividend deployment to DCA scheduling—this app transforms good intentions into consistent actions.

---

### 11.2 Why This Matters

**Personal Impact:**
- Financial goals (rumah, retirement, financial freedom) jadi lebih achievable
- Reduced anxiety & decision fatigue around investing
- More time untuk fokus ke hal lain (pekerjaan, keluarga, hobi)
- Confidence dalam investment decisions

**Broader Impact (if scaled):**
- Help retail investors adopt systematic approach (vs emotional/impulsive)
- Promote long-term investing mindset (vs speculation)
- Bridge traditional (stocks) dengan emerging (crypto) asset classes
- Demonstrate that disciplined strategy beats market timing

---

### 11.3 The Journey Ahead

**Phase 1:** Build the tool that YOU need  
**Phase 2:** Validate that the strategy works  
**Phase 3:** Refine based on real-world usage  
**Phase 4:** (Optional) Share with community  

This is a marathon, not a sprint. The goal is sustainable wealth accumulation over 5-10+ years, supported by a tool that grows with you.

---

**"Great software solves real problems. This software solves YOUR problem."**

Let's build it. 🚀

---

**Document History**
- **v1.0** (Oct 18, 2025): Initial vision for dividend tracker
- **v2.0** (Oct 19, 2025): Expanded vision for integrated wealth tracker (stocks + crypto + cash)

**Related Documents:**
- [SRS v2.0](SRS_DividendPortfolioTracker_v2.md) - Technical requirements
- [Investment Strategy](Investment_Strategy.md) - Detailed investment approach (to be created)

**Next Steps:**
- [ ] Review & validate vision with stakeholder (you!)
- [ ] Finalize tech stack decision
- [ ] Create detailed UI mockups
- [ ] Begin MVP development

---

_"Vision without execution is hallucination. Execution without vision is busy work. Together, they create impact."_ 