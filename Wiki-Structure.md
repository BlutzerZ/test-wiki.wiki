# 📚 Wiki Structure & Navigation Guide

**How the Wiki is Organized**

---

## Navigation Methods

### 1. **Sidebar Navigation** (_Sidebar.md)
- Custom-ordered page listing on the left panel
- Categories: Getting Started, Development Standards, Reference, Planning
- Click to navigate between pages
- **Auto-generated** from `_Sidebar.md`

### 2. **Breadcrumb Navigation** (auto)
- GitLab auto-shows breadcrumbs at top of pages
- Easy to go back to parent pages

### 3. **Internal Links** (in content)
- Links within pages use wiki format: `[Page Name](Page-Name)`
- No `.md` extension needed
- Automatically converted to wiki links

### 4. **Footer** (_Footer.md)
- Consistent footer on all pages
- Quick links to repos and main navigation

---

## File & Folder Structure

```
wiki/
├── _Sidebar.md              # Custom navigation (THIS FILE CONTROLS ORDER!)
├── _Footer.md               # Footer on every page
├── Home.md                  # Homepage
├── Software-Vision.md       # Product strategy
├── Technical-Architectures.md
├── Database-Schema.md
├── Requirement-Specification.md
├── User-Story-Map.md
│
├── standards/               # Development standards
│   ├── Django-HTMX-Coding-Standards.md
│   ├── UI-UX-Standards.md
│   └── User-Story-Mapping.md
│
├── sprints/                 # Sprint planning & backlog
│   ├── Sprint-1.md
│   └── Backlog.md
│
├── stories/                 # Individual user stories
│   ├── US-001.md
│   ├── US-002.md
│   ├── US-010.md
│   └── US-060.md
│
└── .gitlab/                 # GitLab configuration
    └── redirects.yml        # URL redirects (for moved pages)
```

---

## How Page Ordering Works

### ✅ PRIMARY: _Sidebar.md
The **_Sidebar.md file controls the order** of pages shown in the sidebar navigation!

**Current Order (from _Sidebar.md):**
1. Home
2. Software Vision
3. Technical Architecture
4. Django + HTMX Coding Standards
5. UI/UX Standards
6. User Story Mapping
7. Database Schema
8. Requirements Specification
9. User Story Map
10. Sprint 1
11. Product Backlog
12. User Stories (US-001, US-002, etc.)

### To Change Order:
1. Edit `_Sidebar.md`
2. Reorder the links
3. Save and push to remote
4. GitLab will auto-update the sidebar

**Example:**
```markdown
# 📚 Wiki Navigation

## 🏠 [Home](Home)

## 📊 Planning First    # Move this to top
- [Sprint 1](sprints/Sprint-1)
- [Backlog](sprints/Backlog)

## 🏗️ Development       # Moved to second
- [Coding Standards](standards/Django-HTMX-Coding-Standards)
```

---

## File Naming Conventions

- **PascalCase** for page titles: `User-Story-Map.md`, `Django-HTMX-Coding-Standards.md`
- **Underscores** for special files: `_Sidebar.md`, `_Footer.md`, `_Home.md` (optional)
- **Folders** use lowercase: `standards/`, `sprints/`, `stories/`

---

## Links Format

### ✅ Within Wiki (Recommended)
```markdown
# Link to Home page
[Go Home](Home)

# Link to subpage
[View Standards](standards/Django-HTMX-Coding-Standards)

# Link to story
[See US-001](stories/US-001)
```

### External Links
```markdown
# To external repos
[Main Repository](https://gitlab.com/kaqfa/jurnal-investasi)
[Wiki Repository](https://gitlab.com/kaqfa/jurnal-investasi.wiki)
```

---

## Special Files Explained

### `_Sidebar.md`
- **Purpose:** Define custom navigation structure
- **Auto-rendered** on left sidebar
- **Format:** Markdown with links to other pages
- **Edit to reorder pages**

### `_Footer.md`
- **Purpose:** Common footer on all pages
- **Auto-rendered** at bottom of every page
- **Use for:** Consistent footer, contact info, repo links

### `_Home.md` (Optional)
- **Alternative to Home.md**
- **GitLab shows this if both exist**
- **We use Home.md instead**

---

## How to Update Navigation

### Add New Page
1. Create markdown file in appropriate folder
2. Add link to `_Sidebar.md` in desired order
3. Commit and push:
```bash
git add _Sidebar.md YourPage.md
git commit -m "Add YourPage to wiki navigation"
git push origin main
```

### Remove Page
1. Delete from `_Sidebar.md`
2. Optionally delete the file (or archive it)
3. Commit and push:
```bash
git add _Sidebar.md
git commit -m "Remove YourPage from navigation"
git push origin main
```

### Reorganize Order
1. Edit `_Sidebar.md` - reorder links
2. Commit and push:
```bash
git add _Sidebar.md
git commit -m "Reorganize wiki navigation order"
git push origin main
```

---

## Best Practices

✅ **DO:**
- Keep _Sidebar.md organized and categorized
- Use consistent file naming
- Link pages together logically
- Update _Sidebar.md when adding new pages
- Group related pages in folders

❌ **DON'T:**
- Create pages without adding to _Sidebar.md (orphaned)
- Use inconsistent naming (SomePage vs Some-Page)
- Deep nesting (keep 2-3 levels max)
- Hardcode page numbers (use links instead)

---

## Quick Commands

```bash
# Go to wiki folder
cd wiki

# Pull latest changes
git pull origin main

# Create new page and add to sidebar
echo "# New Page" > NewPage.md
# Edit _Sidebar.md to add link
git add NewPage.md _Sidebar.md
git commit -m "Add NewPage with sidebar link"
git push origin main

# Update sidebar only (reorder)
# Edit _Sidebar.md
git add _Sidebar.md
git commit -m "Reorder navigation"
git push origin main
```

---

## Debugging Navigation

**Page doesn't show in sidebar?**
- Check it's listed in `_Sidebar.md`
- Check file exists with correct name
- Wait a moment for GitLab to refresh

**Link is broken?**
- Check file name spelling (case-sensitive on Linux)
- Ensure file exists in wiki
- Remove `.md` extension from links

**Sidebar not showing?**
- Ensure `_Sidebar.md` exists at root of wiki
- Check GitLab is rendering it (reload page)
- Try clearing browser cache

---

**Last Updated:** 2025-10-20

> 📖 This guide explains how the wiki is organized. For content about the project itself, see [Home](Home).
