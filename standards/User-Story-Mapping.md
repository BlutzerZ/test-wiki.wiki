---
title: "User Story Mapping Guide"
created: 2025-10-18
last_updated: 2025-10-18
tags:
  - "#guide"
  - "#user-story"
  - "#agile"
---

# User Story Mapping Guide

Panduan praktis User Story Mapping untuk organizing product backlog, sprint planning, dan feature prioritization.

**When to use:**
- Single software/app (not multi-module systems)
- Need clear prioritization & release planning
- Complex workflows with many features
- Need visual backlog organization

**For multi-module systems:** [[Project-Documentation-Guide|Project Documentation Guide]]

---

## 🎯 What & Why

**User Story Mapping:**
- Visualizes user activities & workflows (horizontal axis)
- Prioritizes features vertically (MVP → Release 2 → Backlog)
- Creates structured product backlog
- Facilitates sprint planning & release planning

**Replaces:** Traditional flat backlog list, feature lists, basic release plans

**Does NOT replace:** Architecture docs, API specs, test plans, deployment guides

---

## 📂 Recommended Folder Structure

```
project/
├── User-Story-Map.md          # Main map
├── stories/
│   ├── US-001.md
│   ├── US-002.md
│   └── US-XXX.md
└── sprints/
    ├── Sprint-1.md
    ├── Sprint-2.md
    └── Backlog.md
```

---

## 🚀 Workflow

### Step 1: Create Story Map
```markdown
# User Story Map: [Product Name]

## 1. Activity: [User Activity]
> Goal: [What user wants to achieve]

- [ ] **US-001 - [Title]** #sprint-1 #mvp #5sp → [[US-001]]
- [ ] **US-002 - [Title]** #sprint-1 #mvp #3sp → [[US-002]]
- [ ] **US-003 - [Title]** #sprint-2 #p1 #8sp → [[US-003]]

## 2. Activity: [User Activity]
> Goal: [...]

- [ ] **US-010 - [Title]** #backlog #p2 #5sp → [[US-010]]
```

**Key elements:**
- Activities = high-level user journeys (horizontal)
- Stories under activities = features (vertical, by priority)
- Tags show: sprint assignment, priority, story points

### Step 2: Create Individual Stories
Reference: [[../../99-META/Templates/user-story|User Story Template]]

```markdown
# US-001: [Title]

**Priority:** #mvp
**Estimate:** 5 SP

## User Story
As a **[user type]**
I want to **[action]**
So that **[benefit]**

## Acceptance Criteria
- [ ] [AC 1]
- [ ] [AC 2]

## Dependencies
- Blocks: [[US-005]]
- Blocked by: [[US-002]]
```

### Step 3: Sprint Planning
Reference: [[../../99-META/Templates/sprint|Sprint Template]]

```markdown
# Sprint 1 - Foundation

**Goal:** Implement core authentication
**Duration:** [Dates]

## Stories (15 SP)
- [[US-001]] 5 SP 🟡 In Progress
- [[US-002]] 3 SP 🟢 Done
- [[US-003]] 8 SP ⚪ Todo (blocked by US-002)

## Progress
- [ ] Objective 1
- [ ] Objective 2
```

---

## 🏷️ Tagging Strategy (Quick Reference)

| Tag Type | Tags | Usage |
|---|---|---|
| **Sprint** | `#sprint-1`, `#sprint-2`, `#backlog` | Which sprint |
| **Priority** | `#mvp`, `#p1`, `#p2`, `#p3` | Importance |
| **Estimate** | `#1sp`, `#3sp`, `#5sp`, `#8sp`, `#13sp` | Story points |
| **Status** | `#todo`, `#in-progress`, `#done`, `#blocked` | Current state |

**Example tags on story:**
```
#sprint-1 #mvp #5sp
```

---

## 💡 Obsidian Tips

**Graph View:**
- View → Graph View to see dependency relationships
- Filter by tags to visualize sprint or priority

**Backlinks Panel:**
- Quickly see which stories reference which
- Track cross-story dependencies

**Search Operators:**
```
tag:#sprint-1          - All stories in sprint 1
tag:#mvp NOT tag:#done - Incomplete MVP items
tag:#blocked           - Blocked stories
```

**Dataview Queries:**
```
LIST
FROM #user-story
WHERE tag contains "#sprint-1" AND status != "done"
```

---

## 📋 Release Planning Example

**MVP (Sprint 1-2):**
- US-001: Login ✅
- US-002: Profile ✅
- US-003: Basic workflow ✅

**Release 2 (Sprint 3-4):**
- US-010: Advanced search
- US-011: Collaboration features
- US-012: Reporting

**Backlog (Future):**
- US-020: AI suggestions
- US-021: Mobile app
- US-022: Advanced analytics

---

## ✅ Best Practices

**Do:**
- Use consistent story format
- Always link related stories
- Update sprint status daily
- Document dependencies early
- Review map bi-weekly

**Don't:**
- Create stories > 13 SP (break down)
- Leave stories as "todo" indefinitely
- Ignore cross-story dependencies
- Mix user stories with technical tasks
- Create stories without AC

---

## 🔗 Integration Points

**What complements USM:**
- [[../../99-META/Templates/technical-spec|Technical Specifications]] - For complex features
- [[../../99-META/Templates/adr|Architecture Decision Records]] - For technical decisions
- Test plan - For QA validation

**Example cross-reference:**
```markdown
# US-045: Payment Processing

## Related Docs
- Technical: [[Payment-Gateway-Integration]]
- ADR: [[ADR-008 Payment Provider Selection]]
- Architecture: [[System-Architecture#Payment Module]]
```

---

## 📊 Metrics

**Track:**
- Velocity: Story points completed per sprint
- Cycle time: How long from "todo" to "done"
- Burndown: Stories completed vs sprint target

**Query for metrics:**
```
Completed per sprint = count(stories where status=done) per sprint
Avg cycle time = (completion_date - creation_date) average
```

---

**Related:**
- [[../../99-META/Documentation-Standards|Documentation Standards]]
- [[Project-Documentation-Guide|Multi-Module Projects]]
- [[../../99-META/Templates/README|All Templates]]

**Last Updated:** 2025-10-18
