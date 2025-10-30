# Product Backlog

**Product:** Integrated Wealth Tracker
**Last Updated:** 2025-10-20

---

## Backlog Overview

**Total Stories:** 82 planned
**Total Story Points:** ~250 SP (estimated)

**Breakdown by Priority:**
- MVP (Sprint 1-2): 18 stories, ~60 SP
- P1 (Sprint 3-5): 25 stories, ~80 SP
- P2 (Backlog): 20 stories, ~60 SP
- P3 (Future): 19 stories, ~50 SP

---

## Sprint 1 (In Progress) - Foundation

**Status:** 🟢 In Progress
**Capacity:** 42 SP (updated from 35 SP)
**Stories:** 10 stories (added 2 reference data stories)
**Completed:** 8 SP (19%)

### Reference Data (New - 3 SP)
- [ ] US-000 - Setup Reference Data Tables (2 SP) 🆕
- [ ] US-000b - Seed Initial Reference Data (1 SP) 🆕

### Authentication & Portfolio (13 SP)
- [x] US-001 - User Registration & Login (3 SP) ✅
- [x] US-002 - Create Portfolio (6 SP - updated from 5 SP) ✅
- [ ] US-003 - Configure Portfolio Settings (5 SP)

### Holdings Management (16 SP)
- [ ] US-010 - Add Stock Holding (6 SP - updated from 5 SP)
- [ ] US-012 - View Holdings List (5 SP)

### Cash & Dashboard (14 SP)
- [ ] US-050 - Setup Cash Reserve (3 SP)
- [ ] US-052 - View Cash Balance (3 SP)
- [ ] US-060 - View Dashboard (8 SP)

---

## Sprint 2 (Next) - Dividend & Crypto

**Status:** ⚪ Not Started
**Planned Capacity:** 35-40 SP
**Stories:** 10 stories

### Dividend Management (16 SP)
- [ ] US-020 - Record Dividend Receipt (5 SP)
- [ ] US-021 - View Dividend History (3 SP)
- [ ] US-022 - Auto-Generate Deployment Plan (8 SP)

### Crypto Portfolio (15 SP)
- [ ] US-040 - Add Crypto Holding (5 SP) *(benefits from CryptoAsset reference table)*
- [ ] US-041 - Record Crypto Transaction (5 SP)
- [ ] US-042 - View Crypto Holdings (5 SP)

### Stock Management Enhancement (9 SP)
- [ ] US-011 - Edit Stock Holding (3 SP)
- [ ] US-013 - Update Stock Price (3 SP)
- [ ] US-014 - Sell Holding (3 SP)

### Analytics (10 SP)
- [ ] US-061 - View Tier Allocation (5 SP)
- [ ] US-062 - View Asset Allocation (5 SP)

---

## Sprint 3 - Deployment & DCA

**Status:** ⚪ Not Started
**Planned:** 35-40 SP

### Dividend Deployment (14 SP)
- [ ] US-023 - Execute Dividend Deployment (8 SP)
- [ ] US-024 - View Deployment Status (3 SP)
- [ ] US-051 - Record Cash Transaction (3 SP)

### DCA Management (18 SP)
- [ ] US-043 - Create DCA Schedule (8 SP)
- [ ] US-044 - Execute DCA Batch (5 SP)
- [ ] US-045 - View DCA Schedule & Progress (5 SP)

### Portfolio Details (8 SP)
- [ ] US-015 - View Holdings Detail (8 SP)

---

## Sprint 4 - Health Check

**Status:** ⚪ Not Started
**Planned:** 35-40 SP

### Health Check Workflow (26 SP)
- [ ] US-030 - Start Health Check Session (5 SP)
- [ ] US-031 - Input Financial Metrics (8 SP)
- [ ] US-032 - View Health Check Results (8 SP)
- [ ] US-034 - View Sector Indicators (5 SP)

### Watchlist (12 SP)
- [ ] US-070 - Add to Watchlist (3 SP)
- [ ] US-071 - View Watchlist (3 SP)
- [ ] US-072 - Update Watchlist Entry (3 SP)
- [ ] US-073 - Mark as Purchased (3 SP)

---

## Sprint 5 - Intelligence

**Status:** ⚪ Not Started
**Planned:** 35-40 SP

### Rotation & Rebalancing (26 SP)
- [ ] US-033 - Get Rotation Recommendation (13 SP)
- [ ] US-063 - Rebalancing Alert (8 SP)
- [ ] US-053 - Set Cash Reserve Target (3 SP)

---

## Sprint 6+ - Optimization & Advanced Features

**Status:** ⚪ Backlog

### Advanced Analytics (P2) - ~30 SP
- [ ] US-064 - Performance Chart (13 SP)
- [ ] US-065 - Dividend Income Chart (8 SP)
- [ ] US-066 - Export Portfolio Report (8 SP)

### DCA Enhancements (P2) - ~8 SP
- [ ] US-046 - Skip/Pause DCA Batch (3 SP)
- [ ] US-054 - Cash Flow History (5 SP)

### Health Check History (P2) - ~10 SP
- [ ] US-035 - Health Check History (5 SP)
- [ ] US-025 - Customize Deployment Split (5 SP)

### Multi-Portfolio (P2) - ~26 SP
- [ ] US-080 - Switch Between Portfolios (5 SP)
- [ ] US-081 - Aggregate View (8 SP)
- [ ] US-082 - Cross-Portfolio Transaction (13 SP)

### Future Features (P3) - TBD
- [ ] US-074 - Watchlist Alerts (5 SP)
- [ ] Push notifications untuk reminders
- [ ] Price API integration (Yahoo Finance)
- [ ] Mobile app (React Native)
- [ ] ML-based rotation timing
- [ ] Backtesting engine
- [ ] Tax optimization suggestions

---

## Prioritization Criteria

**Must Have (MVP):**
- Critical for core workflow
- Cannot execute strategy without it
- User cannot track portfolio without it

**Should Have (P1):**
- Significantly improves UX
- Reduces manual work
- Supports key decisions (health check, rotation)

**Nice to Have (P2):**
- Adds value but not essential
- Can be deferred without impact
- Enhancement features

**Won't Have This Version (P3):**
- Low ROI or niche use case
- Requires significant effort
- Can be added if demand emerges

---

## Story Points Reference

| Points | Complexity | Examples |
|--------|------------|----------|
| 1 SP | Trivial | Text changes, simple config |
| 3 SP | Simple | Basic CRUD, simple validation |
| 5 SP | Medium | Feature with business logic |
| 8 SP | Complex | Multiple integrations, calculations |
| 13 SP | Very Complex | Consider breaking down |

---

## Backlog Grooming Schedule

**Weekly Review:**
- Review top 20 stories
- Refine story points
- Update acceptance criteria
- Identify dependencies

**Monthly Planning:**
- Prioritize next 2 sprints
- Create detailed stories
- Update roadmap

---

## Metrics Tracking

**Velocity (Rolling Average):**
- Sprint 1: 8 SP completed of 42 SP (19% complete, in progress)
- Sprint 2: TBD
- Sprint 3: TBD

**Burndown:**
- Total backlog: ~257 SP (updated from 250 SP, added reference data stories)
- Completed: 8 SP
- Remaining: 249 SP

**Completion Rate:**
- Stories completed: 2/84 (2.4%) - updated from 2/82
- MVP progress: 2/20 (10%) - updated from 2/18 due to added US-000, US-000b

---

## Related Documents

- [[User-Story-Map.md]] - Full story map
- [[sprints/Sprint-1.md]] - Current sprint
- [[../software-vision.md]] - Product vision
- [[../srs.md]] - Requirements specification

---

**Maintained By:** Kaqfa
**Next Review:** Weekly
