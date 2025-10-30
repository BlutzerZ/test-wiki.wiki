# Django + HTMX Coding Standards

**Purpose:** Standardized component-based development for server-side rendered views with HTMX interactivity

**Stack:** Django 4.2+ | HTMX 1.9+ | Tailwind CSS 3.x | Alpine.js 3.x

---

## Quick Start: Component Pattern

Every feature follows this structure:

```
feature/
├── views.py         # Page views + HTMX endpoints
├── services.py      # Business logic (if needed)
├── urls.py          # URL routing
└── templates/
    ├── page.html                    # Full page view
    ├── components/
    │   ├── component_form.html      # Reusable form component
    │   ├── component_row.html       # Table row component
    │   └── component_card.html      # Card component
    └── partials/
        ├── list_results.html        # Search/filter results
        └── pagination.html          # Pagination controls
```

---

## View Patterns

### 1. Full Page View (Server-Rendered)

```python
# views.py
from django.contrib.auth.mixins import LoginRequiredMixin
from django.views.generic import ListView
from django.shortcuts import render

class HoldingsListView(LoginRequiredMixin, ListView):
    model = Holding
    template_name = 'portfolio/holdings_list.html'
    paginate_by = 30
    context_object_name = 'holdings'

    def get_queryset(self):
        # Always filter by user
        return Holding.objects.filter(
            portfolio__user=self.request.user
        ).select_related('portfolio').order_by('-created_at')

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['portfolio'] = self.kwargs.get('portfolio_id')
        return context
```

**Template:**
```html
<!-- portfolio/holdings_list.html -->
{% extends "base.html" %}

{% block content %}
<div class="container">
  <h1 class="text-2xl font-semibold mb-6">Holdings</h1>

  {% include 'portfolio/components/search_filter.html' %}

  {% if holdings %}
    {% include 'portfolio/partials/holdings_table.html' %}
  {% else %}
    {% include 'shared/empty_state.html' with message="No holdings yet" %}
  {% endif %}
</div>
{% endblock %}
```

---

### 2. HTMX Component Endpoint (Partial HTML)

**Pattern:** POST/GET returning HTML fragment

```python
# views.py
from django.http import HttpResponse
from django.views.decorators.http import require_http_methods
from django.contrib.auth.decorators import login_required

@login_required
@require_http_methods(["POST"])
def validate_ticker(request):
    """Validate ticker on form input"""
    ticker = request.POST.get('ticker', '').upper()

    # Validate
    exists = Holding.objects.filter(
        portfolio__user=request.user,
        ticker=ticker
    ).exists()

    if exists:
        return HttpResponse(
            '<span class="text-red-600 text-sm">❌ Already in portfolio</span>'
        )
    else:
        return HttpResponse(
            '<span class="text-green-600 text-sm">✓ Valid ticker</span>'
        )

@login_required
def search_holdings(request):
    """Search/filter holdings - returns table rows"""
    query = request.GET.get('q', '').strip()
    page = request.GET.get('page', 1)

    queryset = Holding.objects.filter(
        portfolio__user=request.user
    )

    if query:
        queryset = queryset.filter(
            Q(ticker__icontains=query) | Q(name__icontains=query)
        )

    paginator = Paginator(queryset, 30)
    page_obj = paginator.get_page(page)

    return render(
        request,
        'portfolio/partials/holdings_table.html',
        {'page_obj': page_obj, 'query': query}
    )
```

**Template:**
```html
<!-- portfolio/components/search_filter.html -->
<div class="bg-white rounded-lg border border-gray-200 p-4 mb-6">
  <input
    type="text"
    name="search"
    placeholder="Search holdings..."
    hx-get="{% url 'portfolio:search_holdings' %}"
    hx-trigger="keyup changed delay:300ms"
    hx-target="#holdings-table"
    hx-swap="innerHTML"
    class="w-full px-3 py-2 border border-gray-300 rounded-lg text-sm"
  />
</div>

<!-- portfolio/partials/holdings_table.html -->
<div id="holdings-table" class="bg-white rounded-lg border border-gray-200">
  <table class="w-full text-sm">
    <thead class="bg-gray-50 border-b">
      <tr>
        <th class="px-6 py-3 text-left font-semibold">Ticker</th>
        <th class="px-6 py-3 text-right font-semibold">Qty</th>
        <th class="px-6 py-3 text-right font-semibold">Avg Price</th>
        <th class="px-6 py-3 text-right font-semibold">Current</th>
        <th class="px-6 py-3 text-right font-semibold">P/L</th>
        <th class="px-6 py-3 text-center font-semibold">Action</th>
      </tr>
    </thead>
    <tbody>
      {% for holding in page_obj %}
        {% include 'portfolio/components/holding_row.html' %}
      {% endfor %}
    </tbody>
  </table>

  <!-- Pagination -->
  {% if page_obj.has_other_pages %}
    <div class="p-4 border-t flex justify-between items-center">
      {% if page_obj.has_previous %}
        <button hx-get="?page={{ page_obj.previous_page_number }}"
                hx-target="#holdings-table"
                class="px-3 py-1 border rounded text-sm hover:bg-gray-50">
          ← Previous
        </button>
      {% endif %}

      {% if page_obj.has_next %}
        <button hx-get="?page={{ page_obj.next_page_number }}"
                hx-target="#holdings-table"
                class="px-3 py-1 border rounded text-sm hover:bg-gray-50">
          Next →
        </button>
      {% endif %}
    </div>
  {% endif %}
</div>
```

---

### 3. Form with Real-Time Validation

```python
# views.py
@login_required
def add_holding_view(request):
    """Show form"""
    if request.method == 'GET':
        form = HoldingForm()
        return render(request, 'portfolio/add_holding.html', {'form': form})

    # POST: Validate & save
    form = HoldingForm(request.POST)
    if form.is_valid():
        holding = form.save(commit=False)
        holding.portfolio = Portfolio.objects.get(
            user=request.user,
            id=request.POST.get('portfolio_id')
        )
        holding.save()

        return render(
            request,
            'shared/alert_success.html',
            {'message': f'✓ {holding.ticker} added successfully'}
        )

    return render(
        request,
        'portfolio/add_holding.html',
        {'form': form, 'errors': form.errors},
        status=422  # Unprocessable Entity
    )
```

**Template:**
```html
<!-- portfolio/add_holding.html -->
{% extends "base.html" %}

{% block content %}
<div class="max-w-2xl">
  <h1 class="text-2xl font-semibold mb-6">Add Stock Holding</h1>

  <form hx-post="{% url 'portfolio:add_holding' %}"
        hx-target="#form-result"
        class="bg-white rounded-lg border border-gray-200 p-6">
    {% csrf_token %}

    <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-6">

      <!-- Ticker Input with Validation -->
      <div>
        <label class="block text-sm font-medium text-gray-700 mb-2">
          Ticker *
        </label>
        <input
          type="text"
          name="ticker"
          placeholder="BBCA"
          hx-post="{% url 'portfolio:validate_ticker' %}"
          hx-trigger="change"
          hx-swap="afterend"
          class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
          required
        />
        {% if form.ticker.errors %}
          <span class="text-red-600 text-sm">{{ form.ticker.errors.0 }}</span>
        {% endif %}
      </div>

      <!-- Tier Dropdown -->
      <div>
        <label class="block text-sm font-medium text-gray-700 mb-2">
          Tier *
        </label>
        <select name="tier"
                class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
                required>
          <option value="">-- Select Tier --</option>
          <option value="core">🔵 Core (Blue Chip)</option>
          <option value="high_yield">🟡 High Yield (Rotation)</option>
          <option value="growth">🟢 Growth (Opportunity)</option>
        </select>
        {% if form.tier.errors %}
          <span class="text-red-600 text-sm">{{ form.tier.errors.0 }}</span>
        {% endif %}
      </div>

    </div>

    <!-- Info Box -->
    <div class="bg-blue-50 border border-blue-200 rounded-lg p-4 mb-6">
      <p class="text-sm text-blue-800">
        <strong>Tip:</strong> Double-check ticker before adding
      </p>
    </div>

    <!-- Form Actions -->
    <div class="flex gap-3">
      <button type="submit"
              class="px-4 py-2 bg-blue-600 text-white rounded-lg font-medium hover:bg-blue-700">
        Add Holding
      </button>
      <button type="reset"
              class="px-4 py-2 border border-gray-300 text-gray-700 rounded-lg hover:bg-gray-50">
        Cancel
      </button>
    </div>
  </form>

  <div id="form-result" class="mt-6"></div>
</div>
{% endblock %}
```

---

### 4. Inline Edit Pattern

```python
# views.py
@login_required
def edit_holding_inline(request, holding_id):
    """Inline edit for quantity - shows edit form or saves"""
    holding = Holding.objects.get(id=holding_id, portfolio__user=request.user)

    if request.method == 'GET':
        # Show edit input
        return render(
            request,
            'portfolio/components/holding_qty_edit.html',
            {'holding': holding}
        )

    # POST: Save new quantity
    new_qty = request.POST.get('quantity', 0)
    holding.quantity = int(new_qty)
    holding.save()

    # Return updated cell
    return render(
        request,
        'portfolio/components/holding_qty_display.html',
        {'holding': holding}
    )
```

**Template:**
```html
<!-- Edit mode -->
<td id="qty-{{ holding.id }}"
    class="px-6 py-4"
    hx-get="{% url 'portfolio:edit_holding_inline' holding.id %}"
    hx-trigger="click"
    hx-swap="outerHTML">
  {{ holding.quantity }} units
</td>

<!-- portfolio/components/holding_qty_edit.html -->
<td id="qty-{{ holding.id }}" class="px-6 py-4">
  <form hx-post="{% url 'portfolio:edit_holding_inline' holding.id %}"
        hx-target="this"
        hx-swap="outerHTML">
    {% csrf_token %}
    <input type="number"
           name="quantity"
           value="{{ holding.quantity }}"
           class="w-16 px-2 py-1 border border-gray-300 rounded"
           autofocus />
    <button type="submit" class="ml-2 text-green-600 hover:text-green-800">✓</button>
    <button type="reset" class="ml-1 text-red-600 hover:text-red-800">✕</button>
  </form>
</td>
```

---

## URL Routing Pattern

```python
# portfolio/urls.py
from django.urls import path
from . import views

app_name = 'portfolio'

urlpatterns = [
    # Full page views
    path('holdings/', views.HoldingsListView.as_view(), name='holdings_list'),
    path('add/', views.add_holding_view, name='add_holding'),

    # HTMX endpoints (return HTML fragments)
    path('api/validate-ticker/', views.validate_ticker, name='validate_ticker'),
    path('api/search/', views.search_holdings, name='search_holdings'),
    path('api/edit-inline/<int:holding_id>/', views.edit_holding_inline, name='edit_holding_inline'),
]
```

**Naming Convention:**
- Page views: `view_name_view` or `ViewNameView`
- HTMX endpoints: prefix with `api/` or `_` underscore
- Always use `app_name` to prevent collisions

---

## Component Architecture

### Shared Components (Reusable)

```html
<!-- shared/alert_success.html -->
<div class="bg-green-50 border border-green-200 rounded-lg p-4 flex gap-3">
  <span class="text-green-600 text-xl">✓</span>
  <div>
    <h3 class="font-semibold text-green-800">Success</h3>
    <p class="text-sm text-green-700">{{ message }}</p>
  </div>
</div>

<!-- shared/alert_error.html -->
<div class="bg-red-50 border border-red-200 rounded-lg p-4 flex gap-3">
  <span class="text-red-600 text-xl">✕</span>
  <div>
    <h3 class="font-semibold text-red-800">Error</h3>
    <p class="text-sm text-red-700">{{ message }}</p>
  </div>
</div>

<!-- shared/empty_state.html -->
<div class="text-center py-12">
  <p class="text-4xl mb-2">📭</p>
  <h3 class="text-lg font-semibold text-gray-900">{{ title|default:'No data' }}</h3>
  <p class="text-gray-600 mb-6">{{ message }}</p>
  {% if cta_url %}
    <a href="{{ cta_url }}" class="px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700">
      {{ cta_text|default:'Get Started' }}
    </a>
  {% endif %}
</div>

<!-- shared/loading_skeleton.html -->
<div class="animate-pulse">
  <div class="h-4 bg-gray-200 rounded mb-2"></div>
  <div class="h-4 bg-gray-200 rounded w-5/6"></div>
</div>
```

**Usage:**
```html
{% include 'shared/alert_success.html' with message='Holding added!' %}
{% include 'shared/empty_state.html' with title='No holdings' message='Add your first stock' %}
```

---

## HTMX Patterns & Best Practices

### 1. Form Submission with Feedback

```html
<!-- Form with automatic indicator -->
<form hx-post="/portfolio/add/"
      hx-target="#result"
      hx-swap="innerHTML swap:1s">
  {% csrf_token %}

  <!-- Fields -->

  <button type="submit"
          hx-indicator="#loading"
          class="px-4 py-2 bg-blue-600 text-white rounded-lg">
    Add Holding
  </button>
</form>

<!-- Loading indicator (hidden by default) -->
<div id="loading" class="htmx-indicator hidden flex items-center gap-2">
  <div class="w-4 h-4 border-2 border-blue-600 border-t-transparent rounded-full animate-spin"></div>
  <span>Saving...</span>
</div>

<div id="result"></div>
```

### 2. Real-Time Search with Debounce

```html
<input
  type="text"
  name="search"
  placeholder="Search..."
  hx-get="/api/search/"
  hx-trigger="keyup changed delay:300ms"
  hx-target="#results"
  hx-swap="innerHTML"
  class="w-full px-3 py-2 border border-gray-300 rounded-lg"
/>

<div id="results" class="mt-4">
  <!-- Results appear here -->
</div>
```

### 3. Refresh on Page Event

```html
<!-- Auto-refresh tier allocation card when holding is added -->
<div hx-get="/portfolio/tier-card/"
     hx-trigger="portfolio:holding-added from:body"
     hx-swap="outerHTML"
     class="bg-white rounded-lg p-6">
  <!-- Card content -->
</div>

<!-- In form submission view, send custom event -->
<script>
  document.body.dispatchEvent(new CustomEvent('portfolio:holding-added'));
</script>
```

### 4. Validation with Server Feedback

```html
<!-- Field with validation on blur -->
<input
  type="email"
  name="email"
  hx-post="/validate/email/"
  hx-trigger="blur"
  hx-swap="afterend"
  class="w-full px-3 py-2 border border-gray-300 rounded-lg"
/>
<!-- Server returns: <span class="text-green-600">✓ Available</span> -->
```

---

## Service Layer Pattern

Keep business logic out of views:

```python
# portfolio/services.py
from decimal import Decimal
from django.db.models import Q, Sum

class PortfolioService:
    @staticmethod
    def calculate_net_worth(portfolio):
        """Calculate total portfolio value"""
        stock_value = Sum('quantity * current_price')
        crypto_value = Sum('amount_invested')
        cash_value = portfolio.cash_reserve.balance

        return (
            Holding.objects.filter(portfolio=portfolio).aggregate(
                total=stock_value
            )['total'] or Decimal('0')
        ) + cash_value

    @staticmethod
    def calculate_tier_allocation(portfolio):
        """Get tier breakdown"""
        holdings = Holding.objects.filter(portfolio=portfolio)
        total = sum(h.position_value for h in holdings)

        if total == 0:
            return {}

        return {
            'core': sum(h.position_value for h in holdings if h.tier == 'core') / total,
            'high_yield': sum(h.position_value for h in holdings if h.tier == 'high_yield') / total,
            'growth': sum(h.position_value for h in holdings if h.tier == 'growth') / total,
        }

# In views.py
def portfolio_dashboard(request):
    portfolio = Portfolio.objects.get(user=request.user)

    context = {
        'net_worth': PortfolioService.calculate_net_worth(portfolio),
        'tier_allocation': PortfolioService.calculate_tier_allocation(portfolio),
    }
    return render(request, 'portfolio/dashboard.html', context)
```

---

## Data Isolation (Security Critical)

**Rule:** Always filter by `request.user`

```python
# ✅ CORRECT
holding = Holding.objects.get(
    id=holding_id,
    portfolio__user=request.user  # Required!
)

# ❌ WRONG - User can access other users' data!
holding = Holding.objects.get(id=holding_id)
```

**QuerySet filtering helper:**
```python
# models.py
class UserOwnedQuerySet(models.QuerySet):
    def for_user(self, user):
        return self.filter(user=user)

class Holding(models.Model):
    # ...
    objects = UserOwnedQuerySet.as_manager()

# Usage
holdings = Holding.objects.for_user(request.user)
```

---

## Testing Pattern

```python
# tests.py
from django.test import TestCase, Client
from django.contrib.auth.models import User

class HoldingViewTests(TestCase):
    def setUp(self):
        self.user = User.objects.create_user('test', 'test@test.com', 'pass')
        self.portfolio = Portfolio.objects.create(user=self.user, name='Test')
        self.client = Client()
        self.client.login(username='test', password='pass')

    def test_holdings_list_view(self):
        """User can view their holdings"""
        response = self.client.get('/portfolio/holdings/')
        self.assertEqual(response.status_code, 200)

    def test_validate_ticker_htmx(self):
        """HTMX ticker validation endpoint"""
        response = self.client.post('/portfolio/api/validate-ticker/',
                                   {'ticker': 'BBCA'})
        self.assertIn('Valid', response.content.decode())

    def test_data_isolation(self):
        """User cannot see other users' holdings"""
        other_user = User.objects.create_user('other', 'other@test.com', 'pass')
        other_portfolio = Portfolio.objects.create(user=other_user, name='Other')
        Holding.objects.create(portfolio=other_portfolio, ticker='UNTR', quantity=10)

        holdings = Holding.objects.filter(portfolio__user=self.user)
        self.assertEqual(holdings.count(), 0)
```

---

## Development Checklist

Before pushing code:

- [ ] All views filter by `request.user`
- [ ] HTMX endpoints return HTML fragments (not full pages)
- [ ] Forms use `{% csrf_token %}`
- [ ] Components are reusable and DRY
- [ ] Error states handled (422 for validation)
- [ ] Loading states with HTMX indicator
- [ ] Mobile responsive (Tailwind breakpoints)
- [ ] Empty states designed
- [ ] Table pagination at 30 items/page
- [ ] Search/filter debounced (300ms delay)
- [ ] Tests cover data isolation
- [ ] Keyboard accessible (semantic HTML)

---

## File Structure Example

```
portfolio/
├── migrations/
│   └── 0001_initial.py
├── templates/
│   └── portfolio/
│       ├── holdings_list.html            # Full page
│       ├── add_holding.html              # Full page
│       ├── components/
│       │   ├── holding_row.html          # Table row
│       │   ├── holding_qty_edit.html     # Inline edit
│       │   └── search_filter.html        # Filter bar
│       └── partials/
│           ├── holdings_table.html       # HTMX response
│           └── pagination.html           # Pagination
├── __init__.py
├── admin.py
├── apps.py
├── forms.py                               # Django Forms
├── models.py                              # Models + querysets
├── services.py                            # Business logic
├── tests.py                               # Tests
├── urls.py                                # URL routing
└── views.py                               # Views (page + HTMX)
```

---

## Common Gotchas

1. **Forgetting `{% csrf_token %}`** - HTMX POST will fail silently
   ```html
   <form hx-post="...">
     {% csrf_token %}  <!-- Required! -->
   </form>
   ```

2. **Not returning partial templates** - Return full page instead of fragment
   ```python
   # ✅ Correct - returns just the table
   return render(request, 'portfolio/partials/holdings_table.html', context)

   # ❌ Wrong - returns full page
   return render(request, 'portfolio/holdings_list.html', context)
   ```

3. **Missing user filter** - Security breach
   ```python
   # ✅ Always filter
   queryset = Holding.objects.filter(portfolio__user=request.user)
   ```

4. **HTMX swap not matching target** - Content doesn't update
   ```html
   <!-- Mismatch: targeting #table but swapping innerHTML -->
   <div id="table" hx-get="/api/data/" hx-target="#wrong" hx-swap="innerHTML"></div>
   ```

---

## Resources

- **Django Docs:** https://docs.djangoproject.com/
- **HTMX Docs:** https://htmx.org/
- **UI/UX Standards:** See [UI-UX-Standards.md](./UI-UX-Standards.md)
- **Architecture:** See [Technical Architecture](../technical-architectures.md)

---

**Version:** 1.0
**Last Updated:** 2025-10-20
**Maintained By:** Development Team
