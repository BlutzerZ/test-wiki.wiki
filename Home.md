# 💰 Jurnal Investasi - Project Documentation

**An integrated wealth tracker for dividend investing strategies combined with crypto accumulation.**

---

## 🎯 Quick Navigation

> 💡 **Navigation Tip:** Check the **sidebar** (left panel) for organized page structure and custom ordering

### 📋 Getting Started
- **[Software Vision](Software-Vision)** - Product goals, target users, and business strategy
- **[Technical Architecture](Technical-Architectures)** - System design, technology stack, and architecture diagrams

### 🏗️ Development Guide
- **[Django + HTMX Coding Standards](standards/Django-HTMX-Coding-Standards)** - Code patterns, component architecture, best practices
- **[UI/UX Standards](standards/UI-UX-Standards)** - Design system, components, responsive patterns
- **[Database Schema](Database-Schema)** - Data models, relationships, and entity descriptions

### 📊 Project Planning
- **[User Story Map](User-Story-Map)** - Complete feature breakdown, dependencies, release phases
- **[Sprint 1 Planning](sprints/Sprint-1)** - Current sprint goals, weekly tasks, definition of done
- **[Product Backlog](sprints/Backlog)** - All stories, priority levels, story points

### 📖 User Stories
- **[US-001: User Registration & Login](stories/US-001)** - Authentication system
- **[US-002: Create Portfolio](stories/US-002)** - Multi-portfolio setup
- **[US-010: Add Stock Holding](stories/US-010)** - Stock position tracking
- **[US-060: View Dashboard](stories/US-060)** - Portfolio overview

### 📄 Documentation
- **[Requirements Specification](Requirement-Specification)** - Complete functional and non-functional requirements

---

## 📌 Key Information

### What is Jurnal Investasi?

An integrated wealth management platform designed for semi-active dividend investors in the Indonesian market. The app combines:

- **Stock Portfolio Tracking** - Manage dividend-yielding stocks with tier-based allocation (Core, High Yield, Growth)
- **Crypto Accumulation** - BTC/ETH holdings with Dollar-Cost Averaging (DCA) scheduling
- **Cash Reserve Management** - Track cash balances and automated dividend deployment
- **Health Checks** - Quarterly reviews with rebalancing recommendations
- **Analytics** - Performance tracking and portfolio insights

### Target User
Semi-active investor (25-40 years old, 2-5 years experience) who:
- Reviews portfolio weekly (quick) and quarterly (deep dive)
- Makes data-driven decisions
- Seeks to reduce quarterly review time from 2-3 hours to <45 minutes

### Tech Stack
```
Backend:    Django 4.2+ | PostgreSQL 14+
Frontend:   HTMX 1.9+ | Tailwind CSS 3.x | Alpine.js 3.x
Deployment: Self-hosted (docker-ready)
Database:   PostgreSQL with row-level security
```

---

## 🚀 Development Workflow

### 1. Before Starting Work
1. Read [Software Vision](Software-Vision.md) for context
2. Check [User Story Map](User-Story-Map.md) for dependencies
3. Open relevant user story in [/stories](stories/) folder
4. Review [Django + HTMX Coding Standards](standards/Django-HTMX-Coding-Standards.md)

### 2. During Development
1. Follow [Django + HTMX Coding Standards](standards/Django-HTMX-Coding-Standards.md)
2. Use components from [UI/UX Standards](standards/UI-UX-Standards.md)
3. Reference [Database Schema](Database-Schema.md) for models
4. Write tests covering data isolation (see standards doc)

### 3. Code Structure
```
apps/
├── accounts/    # User authentication
├── portfolio/   # Stock holdings, dividends, health checks
├── crypto/      # Crypto holdings, DCA scheduling
├── cash/        # Cash reserve tracking
├── analytics/   # Performance reporting
└── settings/    # User/portfolio configuration

templates/
├── base.html    # Main layout
├── portfolio/   # Portfolio app templates
│   ├── holdings_list.html
│   ├── components/
│   └── partials/
└── ...

wiki/
├── standards/   # Coding & design standards
├── stories/     # Individual user stories
└── sprints/     # Sprint planning
```

### 4. Pushing Code
```bash
# Create feature branch
git checkout -b feature/story-name

# Make changes following standards
# Commit with story reference
git commit -m "feat: implement feature - closes US-XXX"

# Push and create merge request
git push origin feature/story-name
```

---

## 📚 Important Sections

### For Backend Developers
1. Start with [Django + HTMX Coding Standards](standards/Django-HTMX-Coding-Standards.md)
2. Review [Database Schema](Database-Schema.md) for models
3. Check [Technical Architecture](Technical-Architectures.md) for system design
4. Read relevant user story for acceptance criteria

### For Frontend Developers
1. Study [UI/UX Standards](standards/UI-UX-Standards.md)
2. Understand HTMX patterns in [Django + HTMX Coding Standards](standards/Django-HTMX-Coding-Standards.md)
3. Use component examples from standards docs
4. Follow responsive design checklist

### For Product/Planning
1. Check [User Story Map](User-Story-Map.md) for roadmap
2. Review [Sprint 1 Planning](sprints/Sprint-1.md) for current sprint
3. See [Product Backlog](sprints/Backlog.md) for prioritization
4. Reference individual stories for details

---

## 🎨 Design System

**Color Palette:**
- Primary Blue: `#3B82F6` - Main actions, links
- Status Green: `#10B981` - Success, on-target
- Status Yellow: `#F59E0B` - Warnings, drift
- Status Red: `#EF4444` - Errors, critical

**Spacing:** 8px base unit (xs:4px, sm:8px, md:16px, lg:24px, xl:32px, 2xl:48px)

**Responsive Breakpoints:**
- Mobile: < 640px (default)
- Tablet: 640px - 1024px
- Desktop: 1024px+

See [UI/UX Standards](standards/UI-UX-Standards.md) for complete design system.

---

## 🔒 Critical Security Rules

**Data Isolation (MUST follow):**
- Always filter by `request.user` in queries
- Never query without user filter
- Test data isolation in unit tests
- See [Django + HTMX Coding Standards](standards/Django-HTMX-Coding-Standards.md#data-isolation) for examples

**Authentication:**
- Use Django's built-in auth system
- Require `@login_required` on all views
- Check user ownership on every object access

---

## 📈 Current Status

**Phase:** v1.0 Foundation (MVP)

**Sprint 1 Goals:**
- [ ] User authentication system
- [ ] Multi-portfolio setup
- [ ] Stock holdings CRUD
- [ ] Cash reserve tracking
- [ ] Dashboard with net worth

**Next Phase (v2.0):**
- Automated health checks
- Rotation recommendations
- Dividend deployment automation
- DCA schedule execution

See [Sprint 1 Planning](sprints/Sprint-1.md) for detailed breakdown.

---

## 📞 Getting Help

**For Questions About:**

- **Architecture & Design** → See [Technical Architecture](Technical-Architectures.md)
- **Code Standards** → See [Django + HTMX Coding Standards](standards/Django-HTMX-Coding-Standards.md)
- **UI/UX Components** → See [UI/UX Standards](standards/UI-UX-Standards.md)
- **What to Build** → See [User Story Map](User-Story-Map.md) or specific story in [/stories](stories/)
- **Database Models** → See [Database Schema](Database-Schema.md)
- **Feature Dependencies** → See [User Story Map](User-Story-Map.md) dependency section

---

## 🔗 External Links

- **Repository:** https://gitlab.com/kaqfa/jurnal-investasi
- **Django Docs:** https://docs.djangoproject.com/
- **HTMX Docs:** https://htmx.org/
- **Tailwind CSS:** https://tailwindcss.com/

---

## 📝 Wiki Maintenance

- Update [Product Backlog](sprints/Backlog.md) when sprint velocity changes
- Update [Sprint 1 Planning](sprints/Sprint-1.md) at end of each day
- Create new story files in [/stories](stories/) for new features
- Update this Home page when major sections change

---

**Last Updated:** 2025-10-20
**Documentation Version:** 1.0
**Maintained By:** Development Team

---

> 💡 **Pro Tip:** Use Ctrl+F to search within this wiki. Most answers are here!
