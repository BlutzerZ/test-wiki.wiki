# Sprint 1 - Foundation

**Sprint Goal:** Implement core authentication, portfolio setup, dan basic CRUD untuk holdings dengan integrated dashboard

**Duration:** 2 minggu (10 working days)
**Start Date:** [TBD]
**End Date:** [TBD]

**Team Capacity:** ~40 SP (solo developer, 4 SP/day)

---

## Sprint Backlog (35 SP)

### Authentication & Setup (11 SP)
- [x] **[[../stories/US-001|US-001]]** - User Registration & Login **3 SP** ✅ Done
- [x] **[[../stories/US-002|US-002]]** - Create Portfolio (Broker) **5 SP** ✅ Done
- [ ] **US-003** - Configure Portfolio Settings **5 SP** ⚪ Todo
- [ ] **US-004** - Setup User Profile **3 SP** ⚪ Todo (cut to Sprint 2)

### Stock Portfolio Management (13 SP)
- [ ] **[[../stories/US-010|US-010]]** - Add Stock Holding **5 SP** ⚪ Todo
- [ ] **[[../stories/US-012|US-012]]** - View Holdings List (by Tier) **5 SP** ⚪ Todo
- [ ] **US-013** - Update Stock Price **3 SP** ⚪ Todo (cut to Sprint 2)

### Cash & Basic Tracking (6 SP)
- [ ] **US-050** - Setup Cash Reserve **3 SP** ⚪ Todo
- [ ] **US-052** - View Cash Balance & Status **3 SP** ⚪ Todo

### Dashboard (8 SP)
- [ ] **[[../stories/US-060|US-060]]** - View Dashboard (Net Worth) **8 SP** ⚪ Todo

---

## Sprint Objectives

### Week 1 (Days 1-5)
**Focus:** Authentication & Foundation

- [ ] **Day 1-2:** Setup project, implement US-001 (Auth)
  - Django project structure
  - Database setup (PostgreSQL)
  - User registration & login
  - Admin panel configuration

- [ ] **Day 3:** Implement US-002 (Create Portfolio)
  - Portfolio model
  - PortfolioSettings auto-creation (signal)
  - Portfolio creation flow

- [ ] **Day 4:** Implement US-050 & US-052 (Cash Reserve)
  - CashReserve model
  - Basic cash tracking
  - Integration with portfolio

- [ ] **Day 5:** Master data & testing
  - Seed sector data
  - Unit tests untuk authentication
  - Integration tests untuk portfolio creation

### Week 2 (Days 6-10)
**Focus:** Holdings CRUD & Dashboard

- [ ] **Day 6-7:** Implement US-010 (Add Holdings)
  - Holding model
  - Add holding form dengan HTMX validation
  - Tier classification
  - P/L calculations

- [ ] **Day 8:** Implement US-012 (View Holdings)
  - Holdings list view
  - Tier-based grouping
  - Sorting & filtering

- [ ] **Day 9:** Implement US-060 (Dashboard)
  - Net worth calculation (service layer)
  - Asset allocation
  - Tier allocation with drift detection
  - HTMX partial refresh

- [ ] **Day 10:** Testing, bug fixes, documentation
  - Integration tests
  - UI polish
  - Sprint review preparation

---

## Technical Tasks (Not User Stories)

### Infrastructure Setup
- [ ] Django project initialization
- [ ] PostgreSQL database setup
- [ ] HTMX + Tailwind CSS integration
- [ ] Base template & navigation
- [ ] Django Debug Toolbar setup
- [ ] Initial migrations

### DevOps
- [ ] requirements.txt finalized
- [ ] .env.example created
- [ ] Git repository setup
- [ ] README.md updated

### Testing Infrastructure
- [ ] Test structure setup
- [ ] Factory fixtures (factories.py)
- [ ] Coverage configuration

---

## Definition of Done

**For Each Story:**
- [ ] Code implemented & follows style guide
- [ ] Unit tests written & passing
- [ ] Integration tests passing (where applicable)
- [ ] HTMX interactions working smoothly
- [ ] Mobile responsive
- [ ] No console errors
- [ ] Documentation updated (if needed)
- [ ] Code reviewed (self-review minimal)
- [ ] Merged to develop branch

**For Sprint:**
- [ ] All committed stories completed
- [ ] Sprint demo prepared
- [ ] Retrospective conducted
- [ ] Next sprint planned

---

## Risks & Mitigation

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| HTMX learning curve | Medium | Medium | Allocate extra time for US-010 (first HTMX feature) |
| PostgreSQL setup issues | High | Low | Have SQLite fallback for dev |
| Scope creep (nice-to-have features) | Medium | High | Strict adherence to AC, defer extras |
| Underestimated complexity (dashboard) | Medium | Medium | US-060 is 8 SP, can cut features if needed |

---

## Sprint Metrics

**Planned Capacity:** 40 SP
**Committed:** 35 SP
**Buffer:** 5 SP (12.5%)

**Velocity Target:** Complete 35 SP
**Stretch Goal:** Start US-003 & US-004 from backlog

---

## Dependencies

**External:**
- None (self-contained sprint)

**Inter-Story:**
```
US-001 (Auth)
  ↓
US-002 (Portfolio)
  ↓
US-010, US-050, US-052
  ↓
US-012, US-060
```

**Blockers:**
- None identified

---

## Daily Standup Questions

**What did I complete yesterday?**
**What will I work on today?**
**Any blockers?**

---

## Sprint Review Checklist

- [ ] Demo US-001: Registration & Login flow
- [ ] Demo US-002: Create portfolio
- [ ] Demo US-010: Add holdings dengan tier
- [ ] Demo US-012: View holdings list (grouped by tier)
- [ ] Demo US-060: Dashboard dengan net worth
- [ ] Show test coverage report
- [ ] Discuss what went well
- [ ] Discuss what to improve
- [ ] Plan Sprint 2

---

## Sprint Retrospective

**What went well?**
- [To be filled after sprint]

**What could be improved?**
- [To be filled after sprint]

**Action items for next sprint:**
- [To be filled after sprint]

---

## Notes

**Tech Stack Decisions:**
- Django 4.2+ (LTS version)
- PostgreSQL 14+ (production-ready)
- HTMX 1.9+ (for dynamic interactions)
- Tailwind CSS 3.x (styling)
- Alpine.js minimal (for lightweight interactivity)

**Code Quality Standards:**
- Black for code formatting
- Flake8 for linting
- 80% test coverage minimum
- Type hints where applicable (mypy)

---

**Created:** 2025-10-20
**Status:** Planning
**Updated:** 2025-10-20
