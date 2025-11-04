# Technical Architecture & Database Schema
## Integrated Wealth Tracker (Django + HTMX + Tailwind)

**Version:** 1.0  
**Date:** October 19, 2025  
**Stack:** Django 4.2+ | HTMX | Tailwind CSS | PostgreSQL  
**Deployment:** Self-hosted  
**Multi-user:** Yes (with data isolation)

---

## 1. System Architecture Overview

### 1.1 Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                      Client Layer                           │
│  ┌───────────────┐  ┌──────────────┐  ┌─────────────────┐  │
│  │   HTML/HTMX   │  │ Tailwind CSS │  │  JavaScript     │  │
│  │   Templates   │  │   Styling    │  │  (Alpine.js)    │  │
│  └───────┬───────┘  └──────────────┘  └─────────────────┘  │
└──────────┼────────────────────────────────────────────────────┘
           │ HTTP Requests / HTMX Swaps
┌──────────▼────────────────────────────────────────────────────┐
│                    Django Application                        │
│  ┌──────────────────────────────────────────────────────┐   │
│  │           URL Router & View Layer                    │   │
│  │  ┌──────────┐  ┌──────────┐  ┌────────────────────┐ │   │
│  │  │  Page    │  │  API     │  │  HTMX Components   │ │   │
│  │  │  Views   │  │  Views   │  │  (Partial HTML)    │ │   │
│  │  └──────────┘  └──────────┘  └────────────────────┘ │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │        Business Logic & Service Layer               │   │
│  │  ┌────────────┐ ┌────────────┐ ┌──────────────────┐ │   │
│  │  │ Portfolio  │ │ Dividend   │ │ Analytics &      │ │   │
│  │  │ Service    │ │ Service    │ │ Reporting        │ │   │
│  │  └────────────┘ └────────────┘ └──────────────────┘ │   │
│  │  ┌────────────┐ ┌────────────┐ ┌──────────────────┐ │   │
│  │  │ Crypto     │ │ Health     │ │ Transaction      │ │   │
│  │  │ Service    │ │ Check      │ │ Service          │ │   │
│  │  └────────────┘ └────────────┘ └──────────────────┘ │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │           ORM Layer (Django Models)                 │   │
│  │     Manages all database interactions               │   │
│  └──────────────────────────────────────────────────────┘   │
└──────────┬───────────────────────────────────────────────────┘
           │ SQL Queries
┌──────────▼───────────────────────────────────────────────────┐
│              PostgreSQL Database                             │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  User Accounts & Auth                               │   │
│  │  Portfolio Data (with row-level security)           │   │
│  │  Transaction Logs                                   │   │
│  │  Health Check Records                               │   │
│  │  DCA Schedules & History                            │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 Key Architectural Principles

**1. Multi-Tenancy with Data Isolation**
- Per-user portfolio segregation
- User authentication via Django's built-in auth
- QuerySet filtering on every database query
- No cross-user data leakage possible

**2. Service-Oriented Layer**
- Business logic separated from views
- Reusable service functions
- Easier testing and maintenance
- Clear separation of concerns

**3. HTMX for Interactive UX**
- Server-side rendering with template fragments
- Partial page updates without full page reload
- Real-time form validation and feedback
- Reduced JavaScript complexity

**4. Database-First Approach**
- PostgreSQL for ACID compliance
- JSON fields for flexible data (sector indicators)
- Soft deletes for data retention
- Audit trails on critical tables

---

## 2. Technology Stack Details

### 2.1 Backend Stack

**Framework:** Django 4.2+
- Full-featured web framework
- Built-in ORM (Django Models)
- Authentication & authorization
- Admin panel for data management

**Database:** PostgreSQL 14+
- ACID transactions for financial data
- JSON/JSONB support for flexible schema
- Window functions for analytics
- Full-text search capability

**Additional Backend Libraries:**
```
django-environ          # Environment configuration
django-cors-headers    # CORS handling
django-celery-beat     # Async tasks (future: DCA reminders)
psycopg2-binary        # PostgreSQL adapter
python-dateutil        # Date/time utilities
```

### 2.2 Frontend Stack

**Templating:** Django Templates (Jinja-compatible)
- Server-side rendering
- Template inheritance
- Built-in filters and tags

**HTMX:** HTMX 1.9+
- AJAX requests with HTML responses
- Form validation feedback
- Lazy loading components
- Event-driven updates

**Styling:** Tailwind CSS 3.x
- Utility-first CSS framework
- Pre-built component library
- JIT compilation for small bundle
- Dark mode support (future)

**Interactivity:** Alpine.js 3.x (minimal)
- Component state management
- Form interaction
- Dropdown toggles, modals
- No build step required

### 2.3 Development & Deployment

**Development:**
```
Django development server
SQLite for quick iteration (later PostgreSQL)
Django Debug Toolbar for optimization
```

**Production (Self-Hosted):**
```
Application: Gunicorn (WSGI server)
Reverse Proxy: Nginx
Process Manager: Supervisor or systemd
Database: PostgreSQL in container or bare metal
Static Files: Whitenoise or Nginx serving
```

---

## 3. Project Structure

```
wealth-tracker/
├── manage.py
├── requirements.txt
├── .env.example
├── docker-compose.yml              # Optional containerization
├── config/                         # Django settings
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── celery.py
├── apps/
│   ├── auth/                       # Custom auth if needed
│   │   ├── models.py
│   │   ├── views.py
│   │   └── urls.py
│   ├── portfolio/                  # Main app
│   │   ├── models.py              # Holdings, Dividends, etc
│   │   ├── views.py               # Page & partial views
│   │   ├── services.py            # Business logic
│   │   ├── forms.py               # Form validation
│   │   ├── urls.py
│   │   └── templates/
│   │       ├── portfolio/
│   │       │   ├── dashboard.html
│   │       │   ├── holdings_list.html
│   │       │   ├── health_check.html
│   │       │   └── components/    # HTMX partials
│   │       │       ├── net_worth_card.html
│   │       │       ├── tier_summary.html
│   │       │       └── transaction_form.html
│   ├── crypto/                    # Crypto portfolio
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── services.py
│   │   ├── urls.py
│   │   └── templates/crypto/
│   ├── cash/                      # Cash reserve
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── urls.py
│   ├── analytics/                 # Reporting
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── services.py
│   │   ├── urls.py
│   └── settings/                  # User settings
│       ├── models.py
│       ├── views.py
│       ├── urls.py
├── static/
│   ├── css/
│   │   └── styles.css            # Tailwind output
│   ├── js/
│   │   └── app.js                # Alpine.js setup
│   └── images/
├── templates/
│   ├── base.html                 # Base template
│   ├── login.html
│   ├── 404.html
│   └── 500.html
└── tests/
    ├── test_portfolio.py
    ├── test_crypto.py
    └── test_views.py
```

---

## 4. Data Security & Multi-Tenancy

### 4.1 User Isolation Strategy

**Row-Level Security:**
```python
# Every QuerySet must be filtered by user
class UserOwnedQuerySet(models.QuerySet):
    def for_user(self, user):
        return self.filter(user=user)

class Portfolio(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    objects = UserOwnedQuerySet.as_manager()
    
    # Usage:
    # portfolio = Portfolio.objects.for_user(request.user).get()
```

**View-Level Protection:**
```python
# Use LoginRequiredMixin and OwnershipCheckMixin
from django.contrib.auth.mixins import LoginRequiredMixin

class PortfolioView(LoginRequiredMixin, View):
    def get_object(self):
        return get_object_or_404(
            Portfolio,
            user=self.request.user  # Ensure ownership
        )
```

**Template-Level Safety:**
- No hardcoded IDs in URLs (always use current user context)
- CSRF protection enabled
- No sensitive data in JavaScript

### 4.2 Authentication & Authorization

**User Registration:**
- Email verification required
- Password strength validation
- Secure password hashing (PBKDF2/bcrypt)

**Session Management:**
- Django's built-in session framework
- CSRF token on all forms
- Secure cookies (HttpOnly, Secure flags)
- Session timeout on inactivity (30 min default)

**Permissions:**
- Basic: Authenticated users can access own data only
- No admin features exposed to regular users
- Superuser for backend management

---

## 5. Key Service Layer Functions

### 5.1 Portfolio Service

```python
class PortfolioService:
    """Core portfolio calculations and updates"""
    
    @staticmethod
    def calculate_net_worth(portfolio):
        """Returns total net worth: stocks + crypto + cash"""
        
    @staticmethod
    def calculate_tier_allocation(portfolio):
        """Returns dict: {core: %, high_yield: %, growth: %}"""
        
    @staticmethod
    def get_rebalancing_recommendation(portfolio):
        """Returns needed adjustments per tier"""
        
    @staticmethod
    def calculate_blended_yield(portfolio):
        """Returns weighted average dividend yield"""
```

### 5.2 Dividend Service

```python
class DividendService:
    """Dividend tracking and deployment"""
    
    @staticmethod
    def record_dividend(holding, ex_date, payment_date, amount):
        """Create dividend record"""
        
    @staticmethod
    def create_deployment_plan(dividend):
        """Auto-generate crypto/cash/reinvest split"""
        
    @staticmethod
    def execute_deployment(dividend_deployment):
        """Mark deployment as executed, update balances"""
```

### 5.3 Crypto Service

```python
class CryptoService:
    """Crypto holdings and DCA tracking"""
    
    @staticmethod
    def calculate_average_cost(crypto_holding):
        """Weighted average cost calculation"""
        
    @staticmethod
    def create_dca_schedule(portfolio, amount, batches, frequency):
        """Generate DCA schedule items"""
        
    @staticmethod
    def execute_dca_transaction(schedule_item, price, quantity):
        """Log DCA transaction, update average cost"""
```

### 5.4 Health Check Service

```python
class HealthCheckService:
    """Portfolio health monitoring"""
    
    @staticmethod
    def check_holding_health(holding):
        """Returns flags: {yield: red/yellow/green, ...}"""
        
    @staticmethod
    def get_tier_health_summary(portfolio, tier):
        """Summary health check for entire tier"""
        
    @staticmethod
    def generate_rotation_recommendations(portfolio):
        """List of suggested buy/sell actions"""
```

---

## 6. API Endpoints (HTMX + Regular Django Views)

### 6.1 Full-Page Views

```
GET  /                              # Dashboard
GET  /portfolio/                    # Portfolio overview
GET  /portfolio/holdings/           # Holdings list
GET  /portfolio/holdings/<id>/      # Holding detail
GET  /portfolio/dividends/          # Dividend list
GET  /portfolio/health-check/       # Health check wizard
GET  /crypto/                       # Crypto portfolio
GET  /crypto/dca/                   # DCA history
GET  /cash/                         # Cash reserve
GET  /analytics/                    # Analytics dashboard
```

### 6.2 HTMX Partial Endpoints

```
GET  /portfolio/net-worth-card/           # Refresh net worth summary
POST /portfolio/holdings/add/              # Add holding form + validation
PUT  /portfolio/holdings/<id>/update/     # Update holding
DELETE /portfolio/holdings/<id>/delete/   # Delete holding

GET  /portfolio/tier-summary/             # Tier allocation chart
GET  /portfolio/rebalance-preview/        # Show rebalancing simulation

POST /portfolio/dividends/add/            # Add dividend form
POST /portfolio/dividends/<id>/deploy/    # Execute deployment

GET  /crypto/dca-schedule/                # DCA schedule table
POST /crypto/dca/execute/                 # Execute DCA batch
GET  /crypto/holdings-update/             # Update crypto prices

POST /portfolio/health-check/<tier>/      # Tier health check form
GET  /portfolio/rotation-recommendation/  # Rotation suggestions

GET  /analytics/performance-chart/        # Net worth chart data
GET  /analytics/sector-heatmap/           # Sector indicators
```

### 6.3 API Response Format

**HTMX Partial:**
```
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8

<div class="card" hx-swap="outerHTML">
    <!-- Rendered component -->
</div>
```

**Form Validation Error:**
```
HTTP/1.1 422 Unprocessable Entity
Content-Type: text/html; charset=utf-8

<div class="form-error">
    <span class="error-message">Error message here</span>
</div>
```

---

## 7. Component Architecture (HTMX + Alpine)

### 7.1 Example: Dividend Deployment Component

**Template Structure:**
```html
<!-- components/dividend_deployment_form.html -->
<div class="card" x-data="{ deploymentPlan: {} }" 
     hx-trigger="load"
     hx-get="/portfolio/dividends/{{ dividend.id }}/plan/">
    
    <form hx-post="/portfolio/dividends/{{ dividend.id }}/execute/"
          hx-target="closest form"
          hx-swap="innerHTML">
        
        <!-- Loading state -->
        <div hx-indicator="true" class="loading">Loading...</div>
        
        <!-- Form fields with inline validation -->
        <div class="form-group">
            <label>Crypto DCA %</label>
            <input type="number" name="crypto_pct" 
                   x-model="deploymentPlan.crypto_pct"
                   hx-post="/portfolio/dividends/validate/"
                   hx-trigger="change"
                   hx-swap="afterend">
        </div>
        
        <!-- Dynamic calculation -->
        <p x-text="`Crypto: Rp ${deploymentPlan.crypto_amount}`"></p>
        
        <!-- Submit button -->
        <button type="submit" class="btn-primary">Execute</button>
    </form>
</div>
```

### 7.2 Example: Real-Time Validation

```html
<!-- Using HTMX for server-side validation -->
<input type="text" name="ticker"
       hx-post="/portfolio/holdings/validate-ticker/"
       hx-trigger="change"
       hx-swap="afterend"
       placeholder="BBCA">

<!-- Server responds with validation message -->
<span class="text-green-500 htmx-added">✓ Valid ticker</span>
```

---

## 8. Database Performance Considerations

### 8.1 Indexing Strategy

```python
class Holding(models.Model):
    user = models.ForeignKey(User, ...)
    ticker = models.CharField(...)
    
    class Meta:
        indexes = [
            models.Index(fields=['user', 'status']),
            models.Index(fields=['user', 'tier', 'sector']),
        ]
        unique_together = [['user', 'ticker']]
```

### 8.2 Query Optimization

**N+1 Query Prevention:**
```python
# BAD:
for holding in holdings:
    print(holding.sector.name)  # N+1 queries

# GOOD:
holdings = Holdings.objects.select_related('sector').filter(user=user)
for holding in holdings:
    print(holding.sector.name)  # 1 query
```

**Aggregation on Database:**
```python
from django.db.models import Sum, F, ExpressionWrapper, DecimalField

total_value = Holdings.objects.filter(user=user).aggregate(
    total=Sum(ExpressionWrapper(F('quantity') * F('current_price'), 
    output_field=DecimalField()))
)
```

### 8.3 Caching Strategy

```python
from django.core.cache import cache

# Cache net worth (invalidate on portfolio change)
def get_net_worth(user):
    key = f'net_worth_{user.id}'
    value = cache.get(key)
    if value is None:
        value = PortfolioService.calculate_net_worth(user.portfolio)
        cache.set(key, value, 3600)  # 1 hour TTL
    return value

# Invalidate on holding update
@receiver(post_save, sender=Holding)
def invalidate_net_worth(sender, instance, **kwargs):
    cache.delete(f'net_worth_{instance.portfolio.user.id}')
```

---

## 9. Error Handling & Logging

### 9.1 Global Exception Handling

```python
# settings.py
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'handlers': {
        'file': {
            'level': 'ERROR',
            'class': 'logging.FileHandler',
            'filename': 'logs/wealth_tracker.log',
        },
    },
    'root': {
        'handlers': ['file'],
        'level': 'INFO',
    },
}

# Custom middleware for unhandled exceptions
class ErrorHandlingMiddleware:
    def __call__(self, request):
        try:
            response = self.get_response(request)
        except Exception as e:
            logger.exception(f"Unhandled exception for user {request.user}")
            return render(request, '500.html', status=500)
        return response
```

### 9.2 View Error Handling

```python
from django.http import JsonResponse

def handle_validation_error(form):
    """Return HTMX-compatible error response"""
    errors = form.errors.as_json()
    return JsonResponse(errors, status=422)

# In view:
if not form.is_valid():
    return handle_validation_error(form)
```

---

## 10. Testing Strategy

### 10.1 Test Structure

```
tests/
├── test_models.py           # Model business logic
├── test_services.py         # Service layer
├── test_views.py            # View and HTMX responses
├── test_integration.py      # End-to-end workflows
└── factories.py             # Test data factories
```

### 10.2 Example Unit Test

```python
from django.test import TestCase
from apps.portfolio.models import Holding
from apps.portfolio.services import PortfolioService

class PortfolioServiceTest(TestCase):
    def setUp(self):
        self.user = User.objects.create_user('test@test.com', 'password')
        self.portfolio = Portfolio.objects.create(user=self.user)
        
    def test_calculate_net_worth(self):
        holding = Holding.objects.create(
            portfolio=self.portfolio,
            ticker='BBCA',
            quantity=10,
            current_price=9000000
        )
        
        net_worth = PortfolioService.calculate_net_worth(self.portfolio)
        self.assertEqual(net_worth, 90000000)
```

### 10.3 HTMX View Test

```python
from django.test import Client

class HtmxViewTest(TestCase):
    def test_holdings_add_form(self):
        client = Client()
        client.login(username='test@test.com', password='password')
        
        response = client.post('/portfolio/holdings/add/', {
            'ticker': 'BBCA',
            'quantity': 10,
            'avg_price': 9000000,
        }, HTTP_HX_REQUEST='true')
        
        self.assertEqual(response.status_code, 200)
        self.assertIn('BBCA', response.content.decode())
```

---

## 11. Deployment Checklist

### 11.1 Pre-Deployment

- [ ] Environment variables configured (.env file)
- [ ] Database migrations applied
- [ ] Static files collected
- [ ] Security settings enabled (ALLOWED_HOSTS, SECURE_SSL_REDIRECT)
- [ ] DEBUG = False in production
- [ ] SECRET_KEY rotated
- [ ] CSRF and CORS properly configured

### 11.2 Post-Deployment

- [ ] Monitor error logs
- [ ] Database backup strategy in place
- [ ] SSL certificate installed
- [ ] Rate limiting configured (if needed)
- [ ] Regular security updates schedule

### 11.3 Production Docker Setup (Optional)

```yaml
# docker-compose.yml
version: '3.8'

services:
  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: wealth_tracker
      POSTGRES_USER: wt_user
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data

  web:
    build: .
    command: gunicorn config.wsgi:application --bind 0.0.0.0:8000
    depends_on:
      - db
    environment:
      - DEBUG=False
      - ALLOWED_HOSTS=yourdomain.com
      - DATABASE_URL=postgresql://...
    ports:
      - "8000:8000"

volumes:
  postgres_data:
```

---

## 12. Future Extensions

### 12.1 Background Tasks (Celery)
- DCA reminders via email/Telegram
- Daily price updates
- Monthly report generation
- Health check notifications

### 12.2 API for Mobile
- RESTful API layer (Django REST Framework)
- React Native mobile app
- Token-based authentication (JWT)

### 12.3 Analytics Enhancement
- Real-time charts using Chart.js
- Export to CSV/PDF
- Goal tracking visualization
- Performance comparison

---

## 13. Development Workflow

### 13.1 Local Development Setup

```bash
# Clone repository
git clone <repo_url>
cd wealth-tracker

# Create virtual environment
python -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Setup environment
cp .env.example .env
# Edit .env with local settings

# Run migrations
python manage.py migrate

# Create superuser
python manage.py createsuperuser

# Load initial data (sectors, etc)
python manage.py loaddata fixtures/initial_data.json

# Start development server
python manage.py runserver

# In another terminal, compile Tailwind
npm run watch
```

### 13.2 Git Workflow

```
main (stable)
├── develop (integration)
│   ├── feature/portfolio-dashboard
│   ├── feature/crypto-dca
│   ├── fix/health-check-logic
│   └── ...
```

**Commit message format:**
```
[FEATURE] Add dividend deployment workflow
[FIX] Correct tier allocation calculation
[REFACTOR] Simplify portfolio service
[DOCS] Update health check documentation
```

---

## 14. Monitoring & Observability

### 14.1 Logging

```python
import logging

logger = logging.getLogger(__name__)

# Usage:
logger.info(f"User {user.id} added holding {ticker}")
logger.error(f"Failed to calculate net worth: {e}")
```

### 14.2 Performance Monitoring (Optional)

- Add Django Debug Toolbar in development
- Monitor slow queries using pg_stat_statements
- Set up alerts for high error rates

---

**Next Steps:**
1. Review this architecture with team
2. Finalize Django settings (SECRET_KEY, ALLOWED_HOSTS, etc)
3. Begin database schema implementation
4. Setup local development environment
5. Create initial app structure and models

---

_Architecture focused on simplicity, scalability, and data security for multi-user self-hosted deployment._