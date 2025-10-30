# UI/UX Standards & Component Library

**Document Version:** 1.0
**Last Updated:** 2025-10-20

---

## Design Philosophy

- **Clean & Minimalist** - No unnecessary decorations, focus on data
- **Intuitively Obvious** - Users understand action without tooltips
- **Mobile-First** - Responsive by default, enhanced on desktop
- **Consistent** - Unified look & feel across entire app
- **Fast** - No full page reload, partial updates with HTMX
- **Accessible** - Semantic HTML, keyboard navigation

---

## Technology Stack

**Frontend:**
- HTMX 1.9+ - Dynamic interactions without page reload
- Tailwind CSS 3.x - Utility-first styling
- Alpine.js 3.x - Lightweight component interactivity
- Web Components - Reusable, encapsulated UI elements

**Key Principles:**
- Server-side rendering (Django templates)
- Progressive enhancement (works without JS)
- Minimal JavaScript (Alpine.js only for necessary interactivity)

---

## Color Palette & Branding

```css
/* Primary Colors */
--primary: #3B82F6         /* Blue - Main actions, links */
--primary-dark: #1E40AF
--primary-light: #DBEAFE

/* Status Colors */
--success: #10B981        /* Green - Positive, on-target */
--warning: #F59E0B        /* Yellow - Caution, drift warning */
--danger: #EF4444         /* Red - Critical, needs action */

/* Neutral */
--gray-50: #F9FAFB
--gray-100: #F3F4F6
--gray-200: #E5E7EB
--gray-500: #6B7280
--gray-700: #374151
--gray-900: #111827

/* Financial Indicators */
--profit: #10B981         /* Green for positive P/L */
--loss: #EF4444           /* Red for negative P/L */
```

**Usage:**
- Primary blue untuk buttons, links, highlights
- Green/Yellow/Red untuk status indicators (tier allocation drift)
- Gray untuk neutral text, borders, backgrounds

---

## Typography

```css
/* Font Family */
font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "Helvetica Neue", sans-serif;

/* Size Scale */
--text-xs: 12px              /* Small labels, hints */
--text-sm: 14px              /* Regular small text */
--text-base: 16px            /* Default body text */
--text-lg: 18px              /* Section headers */
--text-xl: 20px              /* Page titles */
--text-2xl: 24px             /* Main headings */

/* Font Weights */
--font-normal: 400           /* Body text */
--font-medium: 500           /* Semi-bold labels */
--font-semibold: 600         /* Headers */
--font-bold: 700             /* Strong emphasis */
```

**Usage:**
- Headings: `text-2xl font-semibold`
- Body text: `text-base font-normal text-gray-700`
- Labels: `text-sm font-medium text-gray-600`
- Hints: `text-xs text-gray-500`

---

## Layout & Spacing

**Container Width:**
```css
/* Mobile (default) */
width: 100%;
padding: 0 1rem;

/* Tablet (768px+) */
max-width: 1024px;
margin: 0 auto;

/* Desktop (1280px+) */
max-width: 1280px;
margin: 0 auto;
```

**Spacing Scale (8px base unit):**
```
xs: 4px    (0.25rem)
sm: 8px    (0.5rem)
md: 16px   (1rem)
lg: 24px   (1.5rem)
xl: 32px   (2rem)
2xl: 48px  (3rem)
```

**Grid System:**
- Mobile: 1 column
- Tablet: 2 columns
- Desktop: 3-4 columns

---

## Components Library

### 1. Navigation Bar

```html
<nav class="bg-white border-b border-gray-200 sticky top-0 z-40">
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="flex justify-between items-center h-16">

      <!-- Logo -->
      <div class="flex-shrink-0">
        <span class="text-xl font-semibold text-gray-900">💰 Jurnal Invest</span>
      </div>

      <!-- Desktop Nav -->
      <div class="hidden md:flex space-x-4">
        <a href="/portfolio/" class="px-3 py-2 text-sm font-medium text-gray-700 hover:text-blue-600">
          Portfolio
        </a>
        <a href="/analytics/" class="px-3 py-2 text-sm font-medium text-gray-700 hover:text-blue-600">
          Analytics
        </a>
      </div>

      <!-- User Menu -->
      <div class="flex items-center space-x-4">
        <span class="text-sm text-gray-600">Hello, Kaqfa</span>
        <button class="text-sm text-gray-600 hover:text-red-600">Logout</button>
      </div>

    </div>
  </div>
</nav>
```

### 2. Card Component

```html
<div class="bg-white rounded-lg border border-gray-200 shadow-sm p-6 hover:shadow-md transition-shadow">
  <!-- Card Content -->
  <div class="flex justify-between items-start">
    <div>
      <h3 class="text-lg font-semibold text-gray-900">Net Worth</h3>
      <p class="text-sm text-gray-600 mt-1">Total portfolio value</p>
    </div>
    <span class="text-2xl font-bold text-blue-600">Rp 500.000.000</span>
  </div>
</div>
```

**Variants:**
- Default: White background, gray border
- Highlight: Blue border (for important cards)
- Stat Card: Larger text for key metrics

### 3. Form Elements

#### Text Input
```html
<div class="mb-4">
  <label for="ticker" class="block text-sm font-medium text-gray-700 mb-2">
    Ticker *
  </label>
  <input
    type="text"
    id="ticker"
    name="ticker"
    placeholder="e.g., BBCA"
    hx-post="/portfolio/holdings/validate-ticker/"
    hx-trigger="change"
    hx-swap="afterend"
    class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent"
    required
  />
  <!-- Validation feedback via HTMX -->
</div>
```

**Styling:**
- Border: `border-gray-300`
- Focus: `focus:ring-2 focus:ring-blue-500`
- Error: `border-red-500 ring-red-500`
- Success: `border-green-500`

#### Dropdown/Select
```html
<div class="mb-4">
  <label for="tier" class="block text-sm font-medium text-gray-700 mb-2">
    Tier *
  </label>
  <select id="tier" name="tier" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500">
    <option value="">-- Select Tier --</option>
    <option value="core">🔵 Core (Blue Chip)</option>
    <option value="high_yield">🟡 High Yield (Rotation)</option>
    <option value="growth">🟢 Growth (Opportunity)</option>
  </select>
</div>
```

#### Checkbox & Radio
```html
<div class="flex items-center space-x-2">
  <input
    type="checkbox"
    id="remember"
    name="remember"
    class="w-4 h-4 text-blue-600 border-gray-300 rounded focus:ring-blue-500 cursor-pointer"
  />
  <label for="remember" class="text-sm text-gray-700 cursor-pointer">
    Remember me
  </label>
</div>
```

#### Textarea
```html
<div class="mb-4">
  <label for="notes" class="block text-sm font-medium text-gray-700 mb-2">
    Notes
  </label>
  <textarea
    id="notes"
    name="notes"
    rows="4"
    placeholder="Optional notes..."
    class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
  ></textarea>
</div>
```

### 4. Buttons

```html
<!-- Primary Button -->
<button class="px-4 py-2 bg-blue-600 text-white rounded-lg font-medium hover:bg-blue-700 transition-colors">
  Add Holding
</button>

<!-- Secondary Button -->
<button class="px-4 py-2 border border-blue-600 text-blue-600 rounded-lg font-medium hover:bg-blue-50 transition-colors">
  Cancel
</button>

<!-- Danger Button -->
<button class="px-4 py-2 bg-red-600 text-white rounded-lg font-medium hover:bg-red-700 transition-colors">
  Delete
</button>

<!-- Disabled State -->
<button disabled class="px-4 py-2 bg-gray-300 text-gray-500 rounded-lg font-medium cursor-not-allowed">
  Processing...
</button>
```

**Size Variants:**
- Small: `px-3 py-1 text-sm`
- Medium: `px-4 py-2 text-base` (default)
- Large: `px-6 py-3 text-lg`

### 5. Status Badges

```html
<!-- Green Badge (On Target) -->
<span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-green-100 text-green-800">
  ✓ On Target
</span>

<!-- Yellow Badge (Warning) -->
<span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-yellow-100 text-yellow-800">
  ⚠️ 5% Overweight
</span>

<!-- Red Badge (Critical) -->
<span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-red-100 text-red-800">
  ❌ 20% Drift
</span>
```

### 6. Progress Bar (Tier Allocation)

```html
<div class="mb-4">
  <div class="flex justify-between items-center mb-2">
    <span class="text-sm font-medium text-gray-700">Core Tier</span>
    <span class="text-sm font-semibold text-gray-900">45% / 45%</span>
  </div>
  <div class="w-full bg-gray-200 rounded-full h-2">
    <div class="bg-green-500 h-2 rounded-full" style="width: 45%"></div>
  </div>
  <p class="text-xs text-gray-500 mt-1">✓ On Target</p>
</div>
```

---

## Table Component (Paginated & Searchable)

```html
<div class="bg-white rounded-lg border border-gray-200">

  <!-- Search & Filter -->
  <div class="p-4 border-b border-gray-200">
    <div class="flex flex-col md:flex-row gap-4">
      <input
        type="text"
        placeholder="Search holdings..."
        hx-post="/portfolio/holdings/search/"
        hx-trigger="keyup changed delay:300ms"
        hx-target="#holdings-table"
        hx-swap="innerHTML"
        class="flex-1 px-3 py-2 border border-gray-300 rounded-lg text-sm"
      />
      <select class="px-3 py-2 border border-gray-300 rounded-lg text-sm">
        <option>All Tiers</option>
        <option>Core</option>
        <option>High Yield</option>
        <option>Growth</option>
      </select>
    </div>
  </div>

  <!-- Table -->
  <div class="overflow-x-auto">
    <table class="w-full text-sm">
      <thead class="bg-gray-50 border-b border-gray-200">
        <tr>
          <th class="px-6 py-3 text-left font-semibold text-gray-700">Ticker</th>
          <th class="px-6 py-3 text-left font-semibold text-gray-700">Qty</th>
          <th class="px-6 py-3 text-right font-semibold text-gray-700">Avg Price</th>
          <th class="px-6 py-3 text-right font-semibold text-gray-700">Current</th>
          <th class="px-6 py-3 text-right font-semibold text-gray-700">Position</th>
          <th class="px-6 py-3 text-right font-semibold text-gray-700">P/L</th>
          <th class="px-6 py-3 text-center font-semibold text-gray-700">Action</th>
        </tr>
      </thead>
      <tbody id="holdings-table">
        <tr class="border-b border-gray-200 hover:bg-gray-50">
          <td class="px-6 py-4 font-medium text-gray-900">BBCA</td>
          <td class="px-6 py-4 text-gray-600">100</td>
          <td class="px-6 py-4 text-right text-gray-600">9.000.000</td>
          <td class="px-6 py-4 text-right text-gray-600">9.500.000</td>
          <td class="px-6 py-4 text-right font-semibold text-gray-900">950.000.000</td>
          <td class="px-6 py-4 text-right">
            <span class="font-semibold text-green-600">+50.000.000 (+5.6%)</span>
          </td>
          <td class="px-6 py-4 text-center">
            <button hx-get="/portfolio/holdings/1/edit/" hx-target="body" class="text-blue-600 hover:text-blue-800 text-sm">
              Edit
            </button>
          </td>
        </tr>
        <!-- More rows... -->
      </tbody>
    </table>
  </div>

  <!-- Pagination -->
  <div class="p-4 border-t border-gray-200 flex justify-between items-center">
    <p class="text-sm text-gray-600">
      Showing <span class="font-semibold">1-30</span> of <span class="font-semibold">42</span> results
    </p>
    <div class="flex gap-2">
      <button hx-get="/portfolio/holdings/?page=1" hx-target="#holdings-table" class="px-3 py-1 border border-gray-300 rounded text-sm hover:bg-gray-50 disabled:opacity-50" disabled>
        ← Previous
      </button>
      <button hx-get="/portfolio/holdings/?page=2" hx-target="#holdings-table" class="px-3 py-1 border border-gray-300 rounded text-sm hover:bg-gray-50">
        Next →
      </button>
    </div>
  </div>

</div>
```

**Key Features:**
- 30 items per page (configurable)
- Search with 300ms delay (HTMX)
- Filter dropdown
- Hover effect on rows
- Responsive table scroll on mobile
- Previous/Next pagination buttons

---

## Forms Layout

### Full Form Example

```html
<form hx-post="/portfolio/holdings/add/" hx-target="#form-result" class="bg-white rounded-lg border border-gray-200 p-6 max-w-2xl">

  <h2 class="text-2xl font-semibold text-gray-900 mb-6">Add Stock Holding</h2>

  <!-- Two-column layout on desktop -->
  <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-6">

    <!-- Column 1 -->
    <div>
      <label for="ticker" class="block text-sm font-medium text-gray-700 mb-2">
        Ticker *
      </label>
      <input
        type="text"
        id="ticker"
        name="ticker"
        placeholder="BBCA"
        hx-post="/portfolio/holdings/validate-ticker/"
        hx-trigger="change"
        hx-swap="afterend"
        class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
        required
      />
    </div>

    <!-- Column 2 -->
    <div>
      <label for="tier" class="block text-sm font-medium text-gray-700 mb-2">
        Tier *
      </label>
      <select id="tier" name="tier" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500" required>
        <option value="">-- Select --</option>
        <option value="core">Core</option>
        <option value="high_yield">High Yield</option>
        <option value="growth">Growth</option>
      </select>
    </div>

  </div>

  <!-- Info Box -->
  <div class="bg-blue-50 border border-blue-200 rounded-lg p-4 mb-6">
    <p class="text-sm text-blue-800">
      <strong>Position Value:</strong> Rp 950.000.000 |
      <strong>Unrealized P/L:</strong> +Rp 50.000.000 (+5.6%)
    </p>
  </div>

  <!-- Form Actions -->
  <div class="flex gap-3">
    <button type="submit" class="px-4 py-2 bg-blue-600 text-white rounded-lg font-medium hover:bg-blue-700">
      Add Holding
    </button>
    <button type="reset" class="px-4 py-2 border border-gray-300 text-gray-700 rounded-lg font-medium hover:bg-gray-50">
      Cancel
    </button>
  </div>

</form>
```

---

## Responsive Behavior

### Breakpoints

```css
mobile:   < 640px   (default)
sm:       640px+
md:       768px+
lg:       1024px+
xl:       1280px+
```

### Mobile Patterns

```html
<!-- Hidden on mobile, visible on tablet+ -->
<div class="hidden md:block">Desktop content</div>

<!-- Stack vertically on mobile -->
<div class="grid grid-cols-1 md:grid-cols-2 gap-4">
  <div>Column 1</div>
  <div>Column 2</div>
</div>

<!-- Full width input on mobile -->
<input class="w-full md:w-1/2 px-3 py-2" />

<!-- Horizontal scroll for tables on mobile -->
<div class="overflow-x-auto md:overflow-visible">
  <table class="w-full">...</table>
</div>
```

---

## Alerts & Notifications

```html
<!-- Success Alert -->
<div class="bg-green-50 border border-green-200 rounded-lg p-4 mb-4 flex items-start gap-3">
  <span class="text-green-600 text-xl">✓</span>
  <div>
    <h3 class="font-semibold text-green-800">Success</h3>
    <p class="text-sm text-green-700">Holding added successfully</p>
  </div>
</div>

<!-- Warning Alert -->
<div class="bg-yellow-50 border border-yellow-200 rounded-lg p-4 mb-4 flex items-start gap-3">
  <span class="text-yellow-600 text-xl">⚠️</span>
  <div>
    <h3 class="font-semibold text-yellow-800">Warning</h3>
    <p class="text-sm text-yellow-700">Tier allocation drift detected (15% overweight)</p>
  </div>
</div>

<!-- Error Alert -->
<div class="bg-red-50 border border-red-200 rounded-lg p-4 mb-4 flex items-start gap-3">
  <span class="text-red-600 text-xl">✕</span>
  <div>
    <h3 class="font-semibold text-red-800">Error</h3>
    <p class="text-sm text-red-700">Failed to add holding. Please try again.</p>
  </div>
</div>
```

---

## Loading & Empty States

### Loading State

```html
<div class="flex justify-center items-center py-8">
  <div class="animate-spin">
    <div class="w-8 h-8 border-4 border-gray-300 border-t-blue-600 rounded-full"></div>
  </div>
  <span class="ml-2 text-gray-600">Loading...</span>
</div>
```

### Empty State

```html
<div class="text-center py-12">
  <p class="text-4xl mb-2">📭</p>
  <h3 class="text-lg font-semibold text-gray-900">No holdings yet</h3>
  <p class="text-gray-600 mb-6">Add your first stock holding to get started</p>
  <button hx-get="/portfolio/holdings/add/" class="px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700">
    Add Holding
  </button>
</div>
```

---

## HTMX Integration Patterns

### Real-Time Validation

```html
<input
  type="text"
  name="ticker"
  hx-post="/portfolio/holdings/validate-ticker/"
  hx-trigger="change"
  hx-swap="afterend"
  class="w-full px-3 py-2 border border-gray-300 rounded-lg"
/>
<!-- Server returns: <span class="text-green-600">✓ Valid</span> -->
```

### Lazy Load Component

```html
<div hx-get="/portfolio/performance-chart/" hx-trigger="load" hx-swap="innerHTML">
  <div class="h-64 bg-gray-100 rounded-lg animate-pulse"></div>
</div>
```

### Inline Editing

```html
<tr>
  <td>BBCA</td>
  <td>
    <span hx-get="/portfolio/holdings/1/edit-qty/" hx-trigger="click" hx-target="this" hx-swap="outerHTML">
      100 units
    </span>
  </td>
</tr>
```

### Form Submission with Feedback

```html
<form
  hx-post="/portfolio/holdings/add/"
  hx-target="#form-result"
  hx-swap="innerHTML swap:1s"
>
  <!-- Form fields -->
  <button type="submit" hx-indicator="#loading" class="px-4 py-2 bg-blue-600 text-white rounded-lg">
    Add Holding
  </button>
</form>

<div id="form-result"></div>
<div id="loading" class="htmx-indicator hidden">Saving...</div>
```

---

## Accessibility

**Semantic HTML:**
```html
<!-- Good -->
<button>Add Holding</button>
<label for="ticker">Ticker</label>
<input id="ticker" />

<!-- Avoid -->
<div onclick="...">Add Holding</div>
```

**ARIA Labels:**
```html
<button aria-label="Close menu">×</button>
<div aria-live="polite" aria-atomic="true">
  Success message
</div>
```

**Keyboard Navigation:**
- Tab through form fields
- Enter to submit
- Escape to close modals
- Arrow keys in dropdowns

---

## Implementation Checklist

Before starting each page/component:

- [ ] Responsive design (mobile first)
- [ ] HTMX for interactions (no page reload)
- [ ] Tailwind CSS styling (no custom CSS)
- [ ] Proper spacing (use spacing scale)
- [ ] Status badges & color indicators
- [ ] Empty state design
- [ ] Loading state (HTMX indicator)
- [ ] Error handling & messages
- [ ] Table pagination (30 items/page)
- [ ] Search functionality (HTMX)
- [ ] Keyboard accessibility
- [ ] Tested on mobile & tablet

---

**This is a living document. Update as patterns emerge or change needs to be made.**
