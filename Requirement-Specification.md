# Software Requirements Specification (SRS) v2.0
## Integrated Wealth Tracker: Dividend Portfolio + Crypto Holdings

**Version:** 2.0  
**Date:** October 19, 2025  
**Author:** Kaqfa  
**Change Summary:** Added layered portfolio strategy, crypto tracking, cash reserve management

---

## 1. Executive Summary

### 1.1 Purpose
Aplikasi journaling dan decision support untuk **integrated wealth accumulation strategy** yang menggabungkan:
1. Layered dividend stock portfolio (blue chip + high yield rotation)
2. Crypto accumulation via DCA (BTC + ETH)
3. Cash reserve management untuk liquidity & opportunity

### 1.2 Scope
**In Scope:**
- Multi-tier portfolio holdings tracking (Core/High-Yield/Growth)
- Dividend income journaling
- Automated health check dengan red/yellow/green flag system
- Rotation decision support with sector indicators
- Crypto DCA tracking & performance monitoring
- Cash reserve allocation & deployment tracking
- Integrated net worth dashboard

**Out of Scope:**
- Automated stock screening (dilakukan manual via Stockbit)
- Real-time price feeds (manual update)
- Tax calculation & reporting
- Multi-user collaboration

### 1.3 Target User
Personal use untuk retail investor dengan strategi wealth accumulation semi-active jangka panjang (5-10+ tahun).

---

## 2. System Overview

### 2.1 Core Value Proposition
Single platform untuk manage **complete wealth accumulation strategy** dari dividend investing sampai crypto DCA, dengan automated health monitoring dan intelligent rotation/rebalancing recommendation.

### 2.2 Investment Strategy Context

**Three-Tier Equity Portfolio:**
```
Tier 1: Core Holdings (40-50%)
├─ Blue chip dividend stocks (BBCA, BBRI, TLKM)
├─ Yield: 3-5%
├─ Purpose: Stability & consistent income
└─ Rotation: Minimal (2-3 tahun)

Tier 2: High Yield Rotation (40-50%)
├─ Cyclical dividend stocks (UNTR, TPMA, ADRO, AALI)
├─ Yield: 10-15%
├─ Purpose: Income maximization
└─ Rotation: Quarterly review

Tier 3: Growth/Opportunistic (0-10%)
├─ High growth stocks (GOTO, BUKA, AMMN)
├─ Yield: 0-2%
├─ Purpose: Capital appreciation
└─ Rotation: Aggressive
```

**Dividend Deployment Strategy:**
```
Dividend Received (100%)
    ↓
├─ 70-80% → Crypto DCA (BTC 80% + ETH 20%)
├─ 10-20% → Cash Reserve (emergency + opportunity)
└─ 10% → Reinvest ke stocks (compound)
```

**Crypto Strategy:**
```
Crypto Portfolio:
├─ 80% Bitcoin (store of value)
└─ 20% Ethereum (tech upside)

DCA Method: Micro-batch
├─ Frequency: Every 2 weeks or monthly
├─ Amount: Rp 50,000 - 250,000 per batch
└─ Duration: 3-5 months per dividend cycle
```

### 2.3 Key Workflows

**Workflow 1: Portfolio Setup & Maintenance**
1. Input holdings per tier (Core/High-Yield/Growth)
2. Assign sector & strategy tag
3. Monitor position value & tier allocation
4. Rebalancing alert when tier drift >10%

**Workflow 2: Dividend Management**
1. Log dividend received
2. Auto-calculate deployment split (crypto/cash/reinvest)
3. Track deployment execution
4. Monitor cumulative dividend income

**Workflow 3: Quarterly Health Check**
1. Input financial data per holding
2. System calculate health flags
3. Generate rotation recommendation by tier
4. Sector indicator review
5. Execute rotation & log transaction

**Workflow 4: Crypto DCA Execution**
1. Setup DCA schedule from dividend allocation
2. Log each DCA transaction
3. Track accumulation & average cost
4. Monitor portfolio value (crypto + stocks)

**Workflow 5: Cash Reserve Management**
1. Track cash reserve balance
2. Deploy on opportunity (market crash, major dip)
3. Replenish from future dividends
4. Emergency withdrawal tracking

---

## 3. Functional Requirements

### 3.1 Portfolio Management (Enhanced)

#### FR-1.1: Multi-Tier Holdings Management
**Priority:** P0 (Must Have)

**Description:** User dapat manage portfolio holdings dengan tier classification.

**Acceptance Criteria:**
- User dapat add holding dengan tier selection (Core/High-Yield/Growth)
- System track holdings per tier
- Calculate tier allocation percentage
- Alert when tier allocation drift >10% from target

**Input Fields:**
- Ticker (text, required, uppercase)
- Quantity (integer, required, > 0)
- Average Price (decimal, required, > 0)
- Purchase Date (date, required)
- **Tier** (enum, required: Core / High-Yield / Growth)
- Sector (dropdown, required)
- Strategy Tag (text, optional: "Buy & Hold", "Quarterly Review", "Aggressive")
- Notes (text, optional)

**Business Rules:**
- Target allocation dapat di-set per tier (default: Core 45%, High-Yield 45%, Growth 10%)
- Alert jika actual allocation berbeda >10% dari target
- Core tier: Minimum hold period 1 year (soft reminder)
- High-Yield tier: Review mandatory setiap quarter
- Growth tier: No minimum hold, free rotation

---

#### FR-1.2: Integrated Dashboard
**Priority:** P0 (Must Have)

**Description:** Dashboard menampilkan complete wealth picture.

**Sections:**

**A. Net Worth Summary**
- Total Net Worth (Stocks + Crypto + Cash)
- Net Worth Growth (YTD, All-time)
- Asset Allocation (Stocks %, Crypto %, Cash %)

**B. Stock Portfolio Summary**
- Total Stock Value
- By Tier: Core value, High-Yield value, Growth value
- Total Dividend Received (YTD, All-time)
- Blended Yield
- Unrealized P/L

**C. Crypto Portfolio Summary**
- Total Crypto Value (BTC + ETH)
- BTC Holdings (amount, value, avg cost)
- ETH Holdings (amount, value, avg cost)
- Total DCA Invested
- Unrealized P/L

**D. Cash Reserve**
- Available Cash
- Reserved for DCA (scheduled)
- Target Reserve Level
- Status (Sufficient / Low / Critical)

**Visualization:**
- Donut chart: Asset allocation (Stock/Crypto/Cash)
- Line chart: Net worth over time
- Stacked bar: Income sources (Dividend + Capital Gain)
- Tier allocation pie chart (within stocks)

---

#### FR-1.3: Position Detail View (Enhanced)
**Priority:** P1 (Should Have)

**Description:** Detailed information per holding dengan tier context.

**Information Displayed:**
- Tier badge (Core/High-Yield/Growth)
- Current price & last update
- Position value & P/L
- Current dividend yield
- Dividends received from this position (lifetime)
- Health check status (latest)
- Hold duration
- **Tier contribution** (% of tier allocation)
- Next action date (for High-Yield tier: next quarterly review)

---

### 3.2 Dividend Management (Enhanced)

#### FR-2.1: Dividend Recording with Deployment Tracking
**Priority:** P0 (Must Have)

**Description:** Log dividend dengan auto-calculate deployment split.

**Input Fields:**
- Holding (dropdown, required)
- Ex-Dividend Date (date, required)
- Payment Date (date, required)
- Dividend Per Share (decimal, required)
- Total Amount (auto-calculated)
- Notes (text, optional)

**Auto-Calculation (After saving):**
System suggest deployment berdasarkan setting:
```
Total Dividend: Rp 1,000,000
    ↓
Suggested Split:
├─ Crypto DCA (75%): Rp 750,000
├─ Cash Reserve (15%): Rp 150,000
└─ Reinvest Stocks (10%): Rp 100,000

User dapat adjust percentage before confirm.
```

**Business Rules:**
- Default split dapat di-configure di Settings
- User dapat override per dividend
- Track deployment execution status (Pending/Deployed)

---

#### FR-2.2: Dividend Deployment Execution
**Priority:** P0 (Must Have)

**Description:** Track eksekusi deployment plan.

**Features:**
- Mark deployment as "Executed"
- Log ke mana dividend dialokasikan:
  - Crypto DCA → link to crypto transaction
  - Cash Reserve → add to cash balance
  - Reinvest → link to stock purchase transaction
- Monitor pending deployments
- Alert jika ada dividend belum di-deploy >30 hari

---

### 3.3 Health Check System (Enhanced)

#### FR-3.1: Tier-Based Health Check
**Priority:** P0 (Must Have)

**Description:** Health check dengan logic berbeda per tier.

**Core Tier Health Check:**
- **Simplified flags** (fokus long-term stability):
  - Dividend sustainability (payout ratio)
  - Earnings stability (no major drop)
  - Overall: Hold / Reduce / Exit
- **Review frequency:** Annual or when major concern

**High-Yield Tier Health Check:**
- **Detailed flags** (seperti existing):
  - Dividend yield (Red: <8%, Yellow: 8-10%, Green: >10%)
  - Earnings trend (4Q data)
  - Payout ratio sustainability
  - Overall: Sell / Watch / Hold
- **Review frequency:** Quarterly mandatory

**Growth Tier Health Check:**
- **Growth-focused flags:**
  - Revenue growth (QoQ, YoY)
  - Price momentum (technical)
  - Overall: Take Profit / Hold / Add
- **Review frequency:** Monthly or ad-hoc

**Implementation:**
- Input form adjusts based on tier
- Different flag colors/thresholds per tier
- Separate reports per tier

---

#### FR-3.2: Sector Indicator Integration
**Priority:** P1 (Should Have)

**Description:** Track macro indicators untuk sector rotation support.

**Features:**
- Manual input sector indicators:
  - Mining: Coal price, Nickel price
  - Plantation: CPO price
  - Automotive: BI Rate, Vehicle sales
  - Property: BI Rate, LTV policy
  - Banking: NIM, NPL
  
- Sector outlook (Bullish/Neutral/Bearish) - manual input

- **Rotation Signal Logic:**
  ```
  IF High-Yield holding sector = Bearish
  AND Position has "SELL" flag
  → STRONG SELL recommendation
  
  IF Sector = Bullish
  AND Position has "WATCH" flag
  → Consider HOLD (give more time)
  ```

**Dashboard:**
- Sector heatmap (color by outlook)
- Portfolio exposure vs sector outlook
- Alert: "Your portfolio 40% in Mining, but outlook Bearish"

---

### 3.4 Rotation & Rebalancing (New)

#### FR-4.1: Tier Rebalancing Recommendation
**Priority:** P1 (Should Have)

**Description:** System recommend rebalancing when tier drift significant.

**Logic:**
```
Target Allocation:
- Core: 45%
- High-Yield: 45%
- Growth: 10%

Current Allocation:
- Core: 35% ❌ (drift -10%)
- High-Yield: 55% ❌ (drift +10%)
- Growth: 10% ✅

Recommendation:
- Reduce High-Yield by Rp 10jt
- Add Core by Rp 10jt
- Suggest candidates from Watchlist
```

**Features:**
- Calculate drift from target
- Trigger alert when any tier drift >10%
- Suggest specific actions (which to sell, which to buy)
- Simulate post-rebalancing allocation

---

#### FR-4.2: Watchlist with Tier Tagging
**Priority:** P1 (Should Have)

**Description:** Watchlist candidates tagged by target tier.

**Input Fields:**
- Ticker
- Target Tier (Core/High-Yield/Growth)
- Current Yield (if applicable)
- Rationale
- Target Buy Price
- Priority (Low/Medium/High)

**Use Cases:**
- Post health-check: Add rotation candidates
- Sector rotation: Add stocks dari sector yang outlook improving
- Rebalancing: Quick access candidates untuk tier yang under-allocated

---

### 3.5 Crypto Portfolio Management (New)

#### FR-5.1: Crypto Holdings Tracking
**Priority:** P0 (Must Have)

**Description:** Track BTC dan ETH holdings separately.

**Features:**
- Separate tracking: BTC, ETH
- Display: Amount (crypto unit), Value (Rp), Average Cost
- P/L calculation (unrealized)
- Portfolio weight (% of total crypto, % of net worth)

**Input:**
- Manual update price (daily/weekly)
- Or: Manual input current portfolio value

---

#### FR-5.2: DCA Transaction Logging
**Priority:** P0 (Must Have)

**Description:** Log setiap DCA transaction dengan detail.

**Input Fields:**
- Asset (BTC/ETH)
- Date
- Amount (Rp)
- Price (Rp per unit)
- Quantity Bought (auto-calc: Amount / Price)
- Fee (Rp)
- Source (from dividend deployment or manual)
- Notes

**Display:**
- DCA history table
- Average cost per asset (weighted)
- Total invested
- DCA frequency visualization (calendar heatmap)

---

#### FR-5.3: DCA Schedule & Reminder
**Priority:** P2 (Nice to Have)

**Description:** Setup DCA schedule dan get reminder.

**Features:**
- Define DCA plan:
  - Total amount (from dividend)
  - Number of batches
  - Frequency (weekly/bi-weekly/monthly)
  - Start date
  - Asset split (BTC %, ETH %)

- Generate schedule calendar

- Reminder notification:
  - "Saatnya DCA ke-3 dari 10: Rp 100,000"
  - Mark as done → log transaction
  - Skip → mark skipped with reason

**Business Rules:**
- Schedule flexible (bisa adjust mid-execution)
- Track completion rate
- Alert if 2+ consecutive DCAs skipped

---

#### FR-5.4: Crypto Performance Dashboard
**Priority:** P1 (Should Have)

**Description:** Dedicated dashboard untuk crypto portfolio.

**Metrics:**
- Total Invested (cumulative DCA)
- Current Value
- Total Return (Rp & %)
- BTC Performance vs ETH Performance
- Average cost vs current price
- Yield on Cost (jika ada staking - future)

**Charts:**
- DCA accumulation chart (stacked area: BTC + ETH)
- Cost basis vs market price (line chart)
- Portfolio value over time

---

### 3.6 Cash Reserve Management (New)

#### FR-6.1: Cash Reserve Tracking
**Priority:** P0 (Must Have)

**Description:** Track cash reserve balance dan allocation.

**Features:**
- Current Balance
- Target Reserve (user-defined, e.g., 3-6 months dividend)
- Status indicator:
  - 🟢 Sufficient (>target)
  - 🟡 Moderate (50-100% of target)
  - 🔴 Low (<50% of target)

**Sources of Cash:**
- Dividend allocation (auto from deployment)
- Manual deposit
- Realized gains from stock/crypto sales

**Uses of Cash:**
- Emergency withdrawal (log reason)
- Opportunity deployment (buy dip)
- Scheduled DCA (reserved amount)

---

#### FR-6.2: Opportunity Deployment
**Priority:** P2 (Nice to Have)

**Description:** Track cash deployment saat opportunity (market crash, major dip).

**Features:**
- Quick action button: "Deploy Cash"
- Select target:
  - Buy stock (from watchlist)
  - Extra crypto DCA
  - Rebalance tier
- Log deployment:
  - Amount used
  - Rationale
  - Expected return/impact

**Business Rules:**
- Only available jika cash reserve >target (protect emergency fund)
- Maximum deployment: 50% of excess cash

---

### 3.7 Analytics & Reporting (Enhanced)

#### FR-7.1: Comprehensive Performance Dashboard
**Priority:** P1 (Should Have)

**Description:** Integrated view of complete portfolio performance.

**Sections:**

**A. Overall Performance**
- Total Return: Stocks + Crypto + Cash
- CAGR (if >1 year data)
- Best/Worst performing asset class
- Sharpe Ratio (advanced - future)

**B. Income Analysis**
- Total Dividend Income (YTD, All-time)
- Average monthly dividend
- Dividend growth rate (YoY)
- Dividend deployment effectiveness

**C. Asset Class Comparison**
- Return comparison: Stocks vs Crypto vs Benchmark
- Volatility comparison
- Correlation analysis (advanced)

**D. Tier Performance** (Stock Portfolio)
- Return by tier (Core vs High-Yield vs Growth)
- Rotation effectiveness (High-Yield tier)
- Core stability metrics

---

#### FR-7.2: Goal Tracking (New)
**Priority:** P2 (Nice to Have)

**Description:** Track progress toward financial goals.

**Features:**
- Define goals:
  - Goal name (e.g., "Down Payment Rumah")
  - Target amount (Rp 500jt)
  - Target date (2030)
  - Funding source (Crypto 50%, Stocks 50%)

- Progress tracking:
  - Current progress (Rp & %)
  - On-track status (based on current growth rate)
  - Required monthly saving/return

- Projection:
  - Estimated achievement date
  - Probability of success (based on historical return)

---

### 3.8 Transaction & Audit Trail

#### FR-8.1: Unified Transaction Log
**Priority:** P0 (Must Have)

**Description:** Single log untuk semua transactions (stocks, crypto, cash).

**Fields:**
- Transaction Type (Buy Stock/Sell Stock/Buy Crypto/Cash Deposit/Cash Withdrawal)
- Asset (ticker or BTC/ETH or Cash)
- Date
- Quantity
- Price
- Total Amount
- Fee
- Source (dividend deployment, manual, opportunity)
- Category (Tier for stocks)
- Notes

**Features:**
- Filter by type, date range, asset
- Export to CSV
- Monthly summary report

---

#### FR-8.2: Realized Gain/Loss Tracking
**Priority:** P1 (Should Have)

**Description:** Track realized P/L dari semua sell transactions.

**Logic:**
- Calculate gain/loss: (Sell Price - Avg Cost) × Quantity
- Tax implication notes (for reference only)
- Aggregate: Total realized gain YTD, All-time

**Use Case:**
- Year-end review
- Tax preparation support (informational only)

---

## 4. Data Model (Updated)

### 4.1 New/Modified Tables

**holdings** (modified)
- id (PK)
- portfolio_id (FK)
- ticker (varchar)
- quantity (decimal)
- avg_price (decimal)
- purchase_date (date)
- **tier** (enum: core, high_yield, growth) ← NEW
- sector_id (FK)
- strategy_tag (varchar, nullable) ← NEW
- status (enum: active, sold)
- notes (text, nullable)
- created_at (timestamp)
- updated_at (timestamp)

**crypto_holdings** (new)
- id (PK)
- portfolio_id (FK)
- asset (enum: BTC, ETH)
- quantity (decimal, high precision)
- avg_cost (decimal)
- total_invested (decimal)
- notes (text, nullable)
- created_at (timestamp)
- updated_at (timestamp)

**crypto_transactions** (new)
- id (PK)
- crypto_holding_id (FK)
- transaction_date (date)
- asset (enum: BTC, ETH)
- amount_idr (decimal)
- price_per_unit (decimal)
- quantity (decimal)
- fee (decimal)
- source (enum: dividend, manual, opportunity)
- notes (text, nullable)
- created_at (timestamp)

**cash_reserve** (new)
- id (PK)
- portfolio_id (FK)
- current_balance (decimal)
- target_reserve (decimal)
- last_updated (timestamp)

**cash_transactions** (new)
- id (PK)
- portfolio_id (FK)
- transaction_date (date)
- type (enum: deposit, withdrawal, allocation, deployment)
- amount (decimal)
- source (varchar) - "dividend", "manual", etc
- purpose (varchar) - "emergency", "opportunity", "dca_reserve"
- notes (text, nullable)
- created_at (timestamp)

**dividend_deployments** (new)
- id (PK)
- dividend_id (FK)
- crypto_allocation (decimal)
- cash_allocation (decimal)
- reinvest_allocation (decimal)
- status (enum: pending, executed)
- executed_date (date, nullable)
- notes (text, nullable)

**dca_schedules** (new)
- id (PK)
- portfolio_id (FK)
- total_amount (decimal)
- batches (integer)
- frequency (enum: weekly, biweekly, monthly)
- start_date (date)
- btc_percentage (decimal)
- eth_percentage (decimal)
- status (enum: active, completed, cancelled)
- created_at (timestamp)

**dca_schedule_items** (new)
- id (PK)
- dca_schedule_id (FK)
- scheduled_date (date)
- amount (decimal)
- status (enum: pending, executed, skipped)
- crypto_transaction_id (FK, nullable)
- notes (text, nullable)

**health_checks** (modified)
- ... existing fields ...
- **tier** (enum: core, high_yield, growth) ← NEW
- **sector_outlook** (enum: bullish, neutral, bearish, nullable) ← NEW

**portfolio_settings** (new)
- id (PK)
- portfolio_id (FK)
- core_target_pct (decimal, default 45)
- high_yield_target_pct (decimal, default 45)
- growth_target_pct (decimal, default 10)
- dividend_crypto_pct (decimal, default 75)
- dividend_cash_pct (decimal, default 15)
- dividend_reinvest_pct (decimal, default 10)
- btc_allocation_pct (decimal, default 80)
- eth_allocation_pct (decimal, default 20)
- cash_reserve_target_months (integer, default 3)
- updated_at (timestamp)

---

## 5. User Interface Design (Updated)

### 5.1 Updated Navigation Structure

```
├─ Dashboard (Home) - Integrated net worth
├─ Stock Portfolio
│  ├─ Holdings (with tier filter)
│  ├─ Dividends & Deployment
│  ├─ Health Check
│  │  ├─ Core Tier Review
│  │  ├─ High-Yield Tier Review
│  │  └─ Growth Tier Review
│  ├─ Rotation & Rebalancing
│  └─ Watchlist
├─ Crypto Portfolio (NEW)
│  ├─ Holdings (BTC + ETH)
│  ├─ DCA Transactions
│  ├─ DCA Schedule
│  └─ Performance
├─ Cash Reserve (NEW)
│  ├─ Balance & Target
│  ├─ Transactions
│  └─ Opportunity Deployment
├─ Analytics
│  ├─ Net Worth Tracking
│  ├─ Performance by Asset Class
│  ├─ Income Analysis
│  └─ Goal Tracking
├─ Transactions (Unified Log)
└─ Settings
   ├─ Portfolio Allocation Targets
   ├─ Dividend Deployment Rules
   ├─ DCA Preferences
   ├─ Sectors & Indicators
   └─ Data Management
```

### 5.2 Key Screen Updates

**Screen 1: Integrated Dashboard (NEW)**
```
┌─────────────────────────────────────────────────────────┐
│ NET WORTH SUMMARY                                        │
│ Total: Rp 500,000,000  │  YTD: +15%  │  All-time: +45% │
│                                                          │
│ ┌────────────────┐  ┌────────────────┐  ┌────────────┐│
│ │ Stocks 60%     │  │ Crypto 30%     │  │ Cash 10%   ││
│ │ Rp 300jt       │  │ Rp 150jt       │  │ Rp 50jt    ││
│ │ ↑ +12%         │  │ ↑ +35%         │  │ Target: ✓  ││
│ └────────────────┘  └────────────────┘  └────────────┘│
│                                                          │
│ [Net Worth Chart - Line Graph]                          │
│                                                          │
│ QUICK ACTIONS                                           │
│ [Log Dividend] [DCA Reminder] [Health Check] [Deploy]  │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│ STOCK PORTFOLIO - BY TIER                               │
├───────────────┬──────────┬─────────┬──────────┬────────┤
│ Tier          │ Value    │ Target  │ Actual   │ Status │
├───────────────┼──────────┼─────────┼──────────┼────────┤
│ Core          │ 120jt    │ 45%     │ 40% 🟡   │ Add    │
│ High-Yield    │ 150jt    │ 45%     │ 50% 🟡   │ Reduce │
│ Growth        │ 30jt     │ 10%     │ 10% 🟢   │ Hold   │
└───────────────┴──────────┴─────────┴──────────┴────────┘
```

**Screen 2: Dividend Deployment (NEW)**
```
┌─────────────────────────────────────────────────────────┐
│ DIVIDEND DEPLOYMENT                                      │
│                                                          │
│ Dividend Received: Rp 1,000,000                         │
│ Date: 2025-10-15 | From: UNTR                          │
│                                                          │
│ DEPLOYMENT PLAN                                         │
│ ┌────────────────────────────────────────────────────┐ │
│ │ Crypto DCA        75%   Rp 750,000   [Adjust ▼]   │ │
│ │ ├─ BTC (80%)           Rp 600,000                 │ │
│ │ └─ ETH (20%)           Rp 150,000                 │ │
│ │                                                    │ │
│ │ Cash Reserve      15%   Rp 150,000   [Adjust ▼]   │ │
│ │                                                    │ │
│ │ Reinvest Stocks   10%   Rp 100,000   [Adjust ▼]   │ │
│ └────────────────────────────────────────────────────┘ │
│                                                          │
│ [Save Plan] [Execute Now] [Cancel]                      │
│                                                          │
│ EXECUTION TRACKING                                      │
│ ☐ Create DCA schedule (10 batches @ Rp 75k)            │
│ ☐ Add to cash reserve                                   │
│ ☐ Mark stocks for reinvestment                          │
└─────────────────────────────────────────────────────────┘
```

**Screen 3: Crypto DCA Dashboard (NEW)**
```
┌─────────────────────────────────────────────────────────┐
│ CRYPTO PORTFOLIO                                         │
│                                                          │
│ ┌──────────────────────┐  ┌──────────────────────────┐ │
│ │ BTC                  │  │ ETH                      │ │
│ │ 0.0125 BTC           │  │ 0.15 ETH                 │ │
│ │ Rp 120,000,000       │  │ Rp 30,000,000            │ │
│ │ Avg: Rp 9.6B/BTC     │  │ Avg: Rp 200M/ETH         │ │
│ │ P/L: +25% 🟢         │  │ P/L: +15% 🟢             │ │
│ └──────────────────────┘  └──────────────────────────┘ │
│                                                          │
│ DCA SCHEDULE (Active)                                   │
│ From Dividend: Rp 750,000 | Progress: 3/10 batches     │
│ Next DCA: 2025-10-28 (Rp 75,000)                       │
│                                                          │
│ [Execute DCA] [View Schedule] [Add Manual Buy]          │
│                                                          │
│ ACCUMULATION CHART                                      │
│ [Stacked Area Chart: BTC + ETH over time]               │
└─────────────────────────────────────────────────────────┘
```

**Screen 4: Tier-Based Health Check (UPDATED)**
```
┌─────────────────────────────────────────────────────────┐
│ QUARTERLY HEALTH CHECK - HIGH YIELD TIER                │
│                                                          │
│ ┌─────────────────────────────────────────────────────┐│
│ │ Holdings: 5 stocks                                  ││
│ │ Sector Outlook: Mining 🔴 | Plantation 🟢          ││
│ └─────────────────────────────────────────────────────┘│
│                                                          │
├────┬────────┬───────┬──────────┬────────┬──────────────┤
│    │ Ticker │ Yield │ Earnings │ Payout │ Action       │
├────┼────────┼───────┼──────────┼────────┼──────────────┤
│ 🔴 │ TPMA   │ 🔴 7% │ 🔴 -3Q   │ 🟡 85% │ SELL (High)  │
│    │        │       │ Sector:🔴│        │              │
│ 🟡 │ ADRO   │ 🟢 12%│ 🟡 -2Q   │ 🟢 70% │ WATCH        │
│    │        │       │ Sector:🔴│        │              │
│ 🟢 │ AALI   │ 🟢 11%│ 🟢 Flat  │ 🟢 65% │ HOLD         │
│    │        │       │ Sector:🟢│        │              │
└────┴────────┴───────┴──────────┴────────┴──────────────┘
│                                                          │
│ RECOMMENDATIONS                                         │
│ • Strong SELL: TPMA (red flags + sector bearish)       │
│ • Consider rotation to Plantation sector (bullish)      │
│ • Candidates from Watchlist: LSIP, SIMP                │
│                                                          │
│ [Generate Report] [Execute Rotation] [Save & Continue]  │
└─────────────────────────────────────────────────────────┘
```

**Screen 5: Rebalancing (NEW)**
```
┌─────────────────────────────────────────────────────────┐
│ TIER REBALANCING                                         │
│                                                          │
│ CURRENT vs TARGET ALLOCATION                            │
│ ┌────────────────────────────────────────────────────┐ │
│ │ Core       [████████░░] 40%  Target: 45%  Δ -5%   │ │
│ │ High-Yield [████████████] 50%  Target: 45%  Δ +5% │ │
│ │ Growth     [██░░░░░░░░] 10%  Target: 10%  ✓       │ │
│ └────────────────────────────────────────────────────┘ │
│                                                          │
│ REBALANCING ACTIONS                                     │
│ 1. REDUCE High-Yield by Rp 15jt (5%)                   │
│    Suggested: Sell TPMA (already flagged SELL)         │
│                                                          │
│ 2. INCREASE Core by Rp 15jt (5%)                       │
│    Suggested from Watchlist:                            │
│    • BBRI (Rp 10jt) - High priority                    │
│    • TLKM (Rp 5jt) - Medium priority                   │
│                                                          │
│ POST-REBALANCING PROJECTION                             │
│ Core: 45% ✓ | High-Yield: 45% ✓ | Growth: 10% ✓       │
│                                                          │
│ [Simulate] [Execute Rebalancing] [Dismiss]              │
└─────────────────────────────────────────────────────────┘
```

---

## 6. Technical Considerations

### 6.1 Data Relationships

**Complex Relationships:**
- Dividend → Deployment → Multiple destinations (Crypto/Cash/Stocks)
- DCA Schedule → Multiple crypto transactions
- Health Check → Consider tier + sector outlook
- Rebalancing → Cross-tier optimization

**Data Integrity:**
- Ensure sum of deployment = total dividend
- DCA schedule execution tracking (prevent double-execution)
- Tier allocation always sum to 100%

### 6.2 Calculation Logic

**Average Cost Calculation (Crypto):**
```
New Avg Cost = (Total Invested + New Amount) / (Total Quantity + New Quantity)
```

**Tier Allocation:**
```
Tier % = (Sum of Holdings in Tier) / (Total Stock Portfolio Value)
```

**Blended Yield (Weighted):**
```
Blended Yield = Σ(Holding Value × Yield) / Total Portfolio Value
```

**Net Worth:**
```
Net Worth = Stock Portfolio + Crypto Portfolio + Cash Reserve
```

---

## 7. Development Roadmap (Updated)

### Phase 1: Core Foundation (Week 1-6)
- [ ] Basic portfolio CRUD with tier support
- [ ] Dividend logging & deployment planning
- [ ] Integrated dashboard (net worth)
- [ ] Transaction log (unified)
- [ ] Basic crypto holdings tracking

### Phase 2: Intelligence Layer (Week 7-10)
- [ ] Tier-based health check
- [ ] Rotation recommendation
- [ ] Rebalancing logic
- [ ] DCA schedule management
- [ ] Cash reserve tracking

### Phase 3: Advanced Features (Week 11-14)
- [ ] Sector indicators
- [ ] Performance analytics
- [ ] Goal tracking
- [ ] Opportunity deployment
- [ ] Export & reporting

### Phase 4: Polish & Optimize (Week 15-16)
- [ ] Mobile optimization
- [ ] UX refinement
- [ ] Performance tuning
- [ ] Comprehensive testing

---

## 8. Success Criteria (Updated)

### Functional Success
- [ ] Complete dividend → deployment → execution workflow < 5 menit
- [ ] Quarterly review semua tiers < 45 menit
- [ ] DCA tracking accurate (zero discrepancy vs exchange)
- [ ] Rebalancing recommendation actionable dan clear

### User Experience
- [ ] Onboarding portfolio + first deployment < 10 menit
- [ ] Mobile usability: 90% features accessible
- [ ] Dashboard load < 2 detik

### Strategic Success
- [ ] User maintain target tier allocation (drift <15%)
- [ ] DCA execution rate >80% (completion vs scheduled)
- [ ] Cash reserve maintained >target 90% of time
- [ ] User confidence: Prefer app vs manual tracking

---

## 9. Migration Path (from v1.0)

**For Existing Users:**
1. Holdings migration: Assign tier to existing holdings (default: High-Yield)
2. Add crypto portfolio section (initialize with current holdings)
3. Setup cash reserve (initialize current cash balance)
4. Configure deployment rules in Settings
5. Optional: Backfill historical crypto DCA transactions

**Data Import:**
- Provide migration wizard
- CSV import support for bulk data

---

## 10. Future Enhancements (v3.0+)

### Planned Features
- **API Integration:** Yahoo Finance for price updates
- **Mobile App:** React Native version
- **Notifications:** Push notifications untuk DCA reminder, health check
- **Advanced Analytics:** 
  - Monte Carlo simulation
  - Backtesting rotation strategy
  - Tax optimization suggestions
- **AI Assistant:** 
  - Natural language queries
  - Automated insights
- **Multi-Currency:** Support USD/USDT holdings
- **Social Features:** Compare performance (anonymized)

---

## 11. Appendix

### A. Tier Strategy Guidelines

**Core Tier:**
- **Purpose:** Stability dan konsistensi
- **Holding period:** 2-3+ years
- **Review:** Annual atau major concern
- **Candidates:** BBCA, BBRI, BBNI, TLKM, UNVR
- **Max per stock:** 15% of core tier

**High-Yield Tier:**
- **Purpose:** Income maximization
- **Holding period:** 6-18 months
- **Review:** Quarterly mandatory
- **Candidates:** UNTR, TPMA, ADRO, AALI, MPMX
- **Max per stock:** 20% of high-yield tier
- **Max per sector:** 40% of tier

**Growth Tier:**
- **Purpose:** Capital appreciation (bonus)
- **Holding period:** Flexible (3-24 months)
- **Review:** Monthly atau ad-hoc
- **Candidates:** GOTO, BUKA, AMMN, BRIS
- **Max per stock:** 30% of growth tier
- **High risk tolerance**

### B. Sample Portfolio

**Total Portfolio: Rp 300jt (Stocks only)**

**Core Tier (Rp 135jt - 45%):**
- BBCA: Rp 50jt (yield 4%)
- BBRI: Rp 45jt (yield 5%)
- TLKM: Rp 40jt (yield 4.5%)

**High-Yield Tier (Rp 135jt - 45%):**
- UNTR: Rp 40jt (yield 12%)
- ADRO: Rp 35jt (yield 13%)
- AALI: Rp 30jt (yield 11%)
- MPMX: Rp 30jt (yield 10%)

**Growth Tier (Rp 30jt - 10%):**
- GOTO: Rp 15jt (yield 0%)
- BUKA: Rp 15jt (yield 0%)

**Blended Yield:** ~7.5%
**Annual Dividend:** ~Rp 22.5jt

### C. Crypto DCA Example

**Scenario: Received Rp 1jt dividend**

**Deployment:**
- Crypto DCA: Rp 750,000
- Cash Reserve: Rp 150,000
- Reinvest: Rp 100,000

**DCA Schedule (10 batches, bi-weekly):**
```
Batch 1 (Oct 20): Rp 75k → BTC Rp 60k + ETH Rp 15k
Batch 2 (Nov 3):  Rp 75k → BTC Rp 60k + ETH Rp 15k
Batch 3 (Nov 17): Rp 75k → BTC Rp 60k + ETH Rp 15k
...
Batch 10 (Feb 9): Rp 75k → BTC Rp 60k + ETH Rp 15k

Total BTC: Rp 600k invested
Total ETH: Rp 150k invested
Duration: ~20 weeks (5 months)
```

---

**Document Control**
- **Version:** 2.0
- **Previous Version:** 1.0 (October 18, 2025)
- **Major Changes:**
  - Added multi-tier portfolio strategy
  - Added crypto portfolio management (BTC + ETH)
  - Added cash reserve management
  - Enhanced health check with tier-specific logic
  - Added rebalancing recommendation
  - Integrated dividend deployment workflow
  
- **Status:** Ready for development
- **Next Steps:**
  - [ ] Technical architecture design
  - [ ] Database schema implementation
  - [ ] UI/UX mockup finalization
  - [ ] Development sprint planning