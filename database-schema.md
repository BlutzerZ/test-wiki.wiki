# Database Schema & Django Models
## Integrated Wealth Tracker

**Version:** 1.0  
**Database:** PostgreSQL 14+  
**ORM:** Django 4.2+ Models

---

## 1. Entity Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ PORTFOLIO : owns
    USER ||--|| USER_PROFILE : has
    USER ||--o{ SECTOR_INDICATOR : records
    
    PORTFOLIO ||--|| PORTFOLIO_SETTINGS : configured_by
    PORTFOLIO ||--|| CASH_RESERVE : maintains
    PORTFOLIO ||--o{ HOLDING : contains
    PORTFOLIO ||--o{ CRYPTO_HOLDING : holds
    PORTFOLIO ||--o{ DCA_SCHEDULE : schedules
    PORTFOLIO ||--o{ UNIFIED_TRANSACTION : logs
    PORTFOLIO ||--o{ WATCHLIST : watches
    
    HOLDING ||--o{ DIVIDEND : receives
    HOLDING ||--o{ HEALTH_CHECK : undergoes
    DIVIDEND ||--|| DIVIDEND_DEPLOYMENT : deploys
    
    SECTOR ||--o{ HOLDING : categorizes
    SECTOR ||--o{ SECTOR_INDICATOR : tracks
    SECTOR ||--o{ HEALTH_CHECK : influences
    
    DCA_SCHEDULE ||--o{ DCA_SCHEDULE_ITEM : contains
    DCA_SCHEDULE ||--o| DIVIDEND_DEPLOYMENT : sources_from
    DCA_SCHEDULE_ITEM ||--o| CRYPTO_TRANSACTION : executes
    
    CRYPTO_HOLDING ||--o{ CRYPTO_TRANSACTION : records
    CASH_RESERVE ||--o{ CASH_TRANSACTION : logs
    DIVIDEND_DEPLOYMENT ||--o{ CRYPTO_TRANSACTION : allocates_to
```

**Key Change from v1:** `User ||--o{ Portfolio` (M:1) instead of 1:1
- User dapat punya multiple portfolios (one per broker/sekuritas)
- Stockbit portfolio, Indodax portfolio, Mirae portfolio, dll
- Each portfolio punya separate holdings, cash reserve, settings

### 1.1 Relationship Constraints & Business Rules

```mermaid
graph TD
    A["User Constraints"] -->|"- No duplicate users"| A1["UNIQUE email<br/>UNIQUE username"]
    A -->|"- Auth required"| A2["FK to Django Auth.User"]
    
    B["Portfolio Constraints"] -->|"- 1:1 per user"| B1["UNIQUE user_id<br/>portfolio_settings (1:1)<br/>cash_reserve (1:1)"]
    B -->|"- OnDelete CASCADE"| B2["Deletes all holdings,<br/>transactions, etc"]
    
    C["Holding Constraints"] -->|"- Active ticker unique"| C1["UNIQUE (portfolio, ticker, status)<br/>Only 1 active per ticker"]
    C -->|"- Tier required"| C2["tier IN (core, high_yield, growth)"]
    C -->|"- Status control"| C3["status: active/sold/suspended<br/>Soft delete via status"]
    
    D["Dividend Constraints"] -->|"- Auto-generate deployment"| D1["post_save signal creates<br/>DividendDeployment"]
    D -->|"- Amount validation"| D2["crypto + cash + reinvest<br/>= total_amount"]
    
    E["CryptoHolding Constraints"] -->|"- Max 2 per portfolio"| E1["UNIQUE (portfolio, asset)<br/>asset IN (BTC, ETH)"]
    E -->|"- Auto-update on transaction"| E2["quantity & avg_cost<br/>updated via signal"]
    
    F["DCA Schedule Constraints"] -->|"- Percentage validation"| F1["BTC_pct + ETH_pct = 100%"]
    F -->|"- Auto-generate items"| F2["N items = N batches<br/>scheduled_date auto-calculated"]
    
    G["CashReserve Constraints"] -->|"- 1:1 per portfolio"| G1["UNIQUE portfolio_id<br/>current_balance >= 0"]
    G -->|"- Status calculation"| G2["sufficient/moderate/low<br/>based on target"]
    
    H["HealthCheck Constraints"] -->|"- Flags validation"| H1["dividend_flag, earnings_flag,<br/>overall_flag: green/yellow/red"]
    H -->|"- Tier context"| H2["tier must match holding tier"]
```

### 1.2 Database-Level Constraints

```sql
-- User Isolation (CRITICAL)
-- Each user can have multiple portfolios (one per broker)
ALTER TABLE portfolio ADD CONSTRAINT fk_portfolio_user 
  FOREIGN KEY (user_id) REFERENCES auth_user(id) ON DELETE CASCADE;

-- One portfolio per user per broker
ALTER TABLE portfolio ADD CONSTRAINT unique_user_broker 
  UNIQUE (user_id, broker);

-- Holding constraints
ALTER TABLE holding ADD CONSTRAINT unique_active_ticker_per_portfolio 
  UNIQUE (portfolio_id, ticker, status) WHERE status = 'active';

ALTER TABLE holding ADD CONSTRAINT fk_holding_sector 
  FOREIGN KEY (sector_id) REFERENCES sector(id) ON DELETE SET NULL;

-- Crypto constraints
ALTER TABLE crypto_holding ADD CONSTRAINT unique_asset_per_portfolio 
  UNIQUE (portfolio_id, asset);

ALTER TABLE crypto_transaction ADD CONSTRAINT fk_crypto_dca_schedule 
  FOREIGN KEY (dca_schedule_item_id) REFERENCES dca_schedule_item(id) ON DELETE SET NULL;

-- Dividend constraints
ALTER TABLE dividend_deployment ADD CONSTRAINT allocation_equals_total 
  CHECK (crypto_allocation + cash_allocation + reinvest_allocation = dividend.total_amount);

-- DCA Schedule constraints
ALTER TABLE dca_schedule ADD CONSTRAINT allocation_pct_equals_100 
  CHECK (btc_percentage + eth_percentage = 100);

-- Portfolio Settings constraints
ALTER TABLE portfolio_settings ADD CONSTRAINT tier_allocation_equals_100 
  CHECK (core_target_pct + high_yield_target_pct + growth_target_pct = 100);

ALTER TABLE portfolio_settings ADD CONSTRAINT dividend_allocation_equals_100 
  CHECK (dividend_crypto_pct + dividend_cash_pct + dividend_reinvest_pct = 100);

-- Indexes for performance
CREATE INDEX idx_holding_portfolio_status ON holding(portfolio_id, status);
CREATE INDEX idx_holding_portfolio_tier ON holding(portfolio_id, tier);
CREATE INDEX idx_crypto_transaction_date ON crypto_transaction(crypto_holding_id, transaction_date);
CREATE INDEX idx_dividend_payment_date ON dividend(holding_id, payment_date);
CREATE INDEX idx_dca_schedule_item_date ON dca_schedule_item(dca_schedule_id, scheduled_date);
CREATE INDEX idx_cash_transaction_date ON cash_transaction(portfolio_id, transaction_date);
```

---

## 2. Core Models

### 2.1 User & Portfolio Models

```python
from django.db import models
from django.contrib.auth.models import User
from django.core.validators import MinValueValidator, MaxValueValidator
from decimal import Decimal

# ============================================================================
# Extended User Profile
# ============================================================================

class UserProfile(models.Model):
    """Extended user information
    
    Note: This is user-level settings, not portfolio-level.
    For portfolio-specific settings, see PortfolioSettings.
    """
    user = models.OneToOneField(User, on_delete=models.CASCADE, related_name='profile')
    
    # Risk profile
    RISK_CHOICES = [
        ('conservative', 'Conservative'),
        ('moderate', 'Moderate'),
        ('aggressive', 'Aggressive'),
    ]
    risk_profile = models.CharField(max_length=20, choices=RISK_CHOICES, default='moderate')
    
    # Portfolio info
    investment_horizon_years = models.IntegerField(default=5, validators=[MinValueValidator(1)])
    monthly_contribution = models.DecimalField(max_digits=15, decimal_places=0, default=500000)
    
    # Preferences
    preferred_currency = models.CharField(max_length=3, default='IDR')
    timezone = models.CharField(max_length=50, default='Asia/Jakarta')
    
    # Metadata
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        db_table = 'user_profile'
        indexes = [
            models.Index(fields=['user']),
        ]
    
    def __str__(self):
        return f"{self.user.email} Profile"


# ============================================================================
# Portfolio Container (M:1 with User - Multiple portfolios per user)
# ============================================================================

class Portfolio(models.Model):
    """Portfolio container - one per broker/sekuritas per user (M:1 relationship)"""
    user = models.ForeignKey(User, on_delete=models.CASCADE, related_name='portfolios')
    
    # Portfolio metadata
    name = models.CharField(max_length=100, default="My Portfolio")
    description = models.TextField(blank=True, null=True)
    
    # Broker identification (for clear context)
    BROKER_CHOICES = [
        ('stockbit', 'Stockbit'),
        ('indodax', 'Indodax'),
        ('mirae', 'Mirae Securities'),
        ('other', 'Other'),
    ]
    broker = models.CharField(max_length=50, choices=BROKER_CHOICES, blank=True, null=True)
    broker_account_id = models.CharField(
        max_length=100, blank=True, null=True,
        help_text="For reconciliation with actual broker account"
    )
    
    # Currency (can differ per broker)
    CURRENCY_CHOICES = [
        ('IDR', 'Indonesian Rupiah'),
        ('USD', 'US Dollar'),
    ]
    primary_currency = models.CharField(max_length=3, choices=CURRENCY_CHOICES, default='IDR')
    
    # Timestamps
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    last_health_check = models.DateTimeField(null=True, blank=True)
    
    class Meta:
        db_table = 'portfolio'
        indexes = [
            models.Index(fields=['user']),
            models.Index(fields=['user', 'broker']),
        ]
        unique_together = [['user', 'broker']]  # One portfolio per broker per user
    
    def __str__(self):
        broker_name = self.get_broker_display() if self.broker else "Personal"
        return f"{self.user.email}'s {broker_name} Portfolio"
    
    @classmethod
    def get_or_create_broker_portfolio(cls, user, broker):
        """Helper: Get or create portfolio for specific broker"""
        portfolio, created = cls.objects.get_or_create(
            user=user,
            broker=broker,
            defaults={'name': f"{dict(cls.BROKER_CHOICES).get(broker, broker)} Portfolio"}
        )
        return portfolio
    
    @property
    def total_stock_value(self):
        """Sum of all stock holdings"""
        from django.db.models import Sum, F, DecimalField, ExpressionWrapper
        result = self.holdings.filter(
            status='active'
        ).aggregate(
            total=Sum(ExpressionWrapper(
                F('quantity') * F('current_price'),
                output_field=DecimalField()
            ))
        )
        return result['total'] or Decimal('0')
    
    @property
    def total_crypto_value(self):
        """Sum of all crypto holdings"""
        from django.db.models import Sum
        result = self.crypto_holdings.aggregate(
            total=Sum('current_value')
        )
        return result['total'] or Decimal('0')
    
    @property
    def total_cash(self):
        """Current cash balance"""
        cash = self.cash_reserve
        return cash.current_balance if cash else Decimal('0')
    
    @property
    def net_worth(self):
        """Total net worth: stocks + crypto + cash"""
        return self.total_stock_value + self.total_crypto_value + self.total_cash


# ============================================================================
# Portfolio Settings
# ============================================================================

class PortfolioSettings(models.Model):
    """User-configurable portfolio settings (per broker/portfolio)
    
    Each portfolio can have different settings:
    - Stockbit portfolio: Conservative (75% crypto, 25% cash)
    - Indodax portfolio: Aggressive (90% crypto, 10% cash)
    - Mirae portfolio: Balanced (60% crypto, 40% cash)
    """
    portfolio = models.OneToOneField(Portfolio, on_delete=models.CASCADE, related_name='settings')
    
    # Tier allocation targets
    core_target_pct = models.DecimalField(
        max_digits=5, decimal_places=2, default=Decimal('45.00'),
        validators=[MinValueValidator(0), MaxValueValidator(100)]
    )
    high_yield_target_pct = models.DecimalField(
        max_digits=5, decimal_places=2, default=Decimal('45.00'),
        validators=[MinValueValidator(0), MaxValueValidator(100)]
    )
    growth_target_pct = models.DecimalField(
        max_digits=5, decimal_places=2, default=Decimal('10.00'),
        validators=[MinValueValidator(0), MaxValueValidator(100)]
    )
    
    # Dividend deployment rules
    dividend_crypto_pct = models.DecimalField(
        max_digits=5, decimal_places=2, default=Decimal('75.00')
    )
    dividend_cash_pct = models.DecimalField(
        max_digits=5, decimal_places=2, default=Decimal('15.00')
    )
    dividend_reinvest_pct = models.DecimalField(
        max_digits=5, decimal_places=2, default=Decimal('10.00')
    )
    
    # Crypto allocation
    btc_allocation_pct = models.DecimalField(
        max_digits=5, decimal_places=2, default=Decimal('80.00')
    )
    eth_allocation_pct = models.DecimalField(
        max_digits=5, decimal_places=2, default=Decimal('20.00')
    )
    
    # Cash management
    cash_reserve_target_months = models.IntegerField(default=3, validators=[MinValueValidator(1)])
    
    # Rebalancing thresholds
    tier_drift_alert_threshold = models.DecimalField(
        max_digits=5, decimal_places=2, default=Decimal('10.00'),
        help_text="Alert when tier drift exceeds this % from target"
    )
    
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        db_table = 'portfolio_settings'
    
    def __str__(self):
        return f"Settings for {self.portfolio}"
    
    def clean(self):
        """Validate that allocations sum to 100%"""
        from django.core.exceptions import ValidationError
        
        tier_total = self.core_target_pct + self.high_yield_target_pct + self.growth_target_pct
        if tier_total != Decimal('100.00'):
            raise ValidationError("Tier allocations must sum to 100%")
        
        dividend_total = self.dividend_crypto_pct + self.dividend_cash_pct + self.dividend_reinvest_pct
        if dividend_total != Decimal('100.00'):
            raise ValidationError("Dividend allocations must sum to 100%")
        
        crypto_total = self.btc_allocation_pct + self.eth_allocation_pct
        if crypto_total != Decimal('100.00'):
            raise ValidationError("Crypto allocations must sum to 100%")


# ============================================================================
# Reference Data: Sectors
# ============================================================================

class Sector(models.Model):
    """Reference data for stock sectors"""
    name = models.CharField(max_length=100, unique=True)
    code = models.CharField(max_length=10, unique=True)
    description = models.TextField(blank=True)
    
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        db_table = 'sector'
        ordering = ['name']
    
    def __str__(self):
        return self.name


class SectorIndicator(models.Model):
    """Track sector-level indicators for rotation signals"""
    sector = models.ForeignKey(Sector, on_delete=models.CASCADE, related_name='indicators')
    
    OUTLOOK_CHOICES = [
        ('bullish', 'Bullish 📈'),
        ('neutral', 'Neutral ➡️'),
        ('bearish', 'Bearish 📉'),
    ]
    outlook = models.CharField(max_length=20, choices=OUTLOOK_CHOICES, default='neutral')
    
    # Key indicators (stored as JSON for flexibility)
    indicators_data = models.JSONField(default=dict, blank=True)
    # Example: {
    #   "mining": {"coal_price": 75, "unit": "USD/ton"},
    #   "plantation": {"cpo_price": 950, "unit": "USD/ton"},
    # }
    
    rationale = models.TextField(blank=True)
    
    recorded_by = models.ForeignKey(User, on_delete=models.SET_NULL, null=True)
    recorded_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        db_table = 'sector_indicator'
        indexes = [
            models.Index(fields=['sector', 'recorded_at']),
        ]
    
    def __str__(self):
        return f"{self.sector.name} - {self.outlook}"
```

---

## 3. Stock Portfolio Models

```python
# ============================================================================
# Holding (Stock)
# ============================================================================

class Holding(models.Model):
    """Individual stock holding"""
    portfolio = models.ForeignKey(Portfolio, on_delete=models.CASCADE, related_name='holdings')
    
    # Stock info
    ticker = models.CharField(max_length=10, db_index=True)
    quantity = models.DecimalField(max_digits=18, decimal_places=0, validators=[MinValueValidator(0)])
    avg_price = models.DecimalField(max_digits=15, decimal_places=0, validators=[MinValueValidator(0)])
    current_price = models.DecimalField(max_digits=15, decimal_places=0, validators=[MinValueValidator(0)])
    
    # Tier classification
    TIER_CHOICES = [
        ('core', 'Core (Blue Chip)'),
        ('high_yield', 'High Yield (Rotation)'),
        ('growth', 'Growth (Opportunistic)'),
    ]
    tier = models.CharField(max_length=20, choices=TIER_CHOICES)
    
    # Categorization
    sector = models.ForeignKey(Sector, on_delete=models.SET_NULL, null=True)
    strategy_tag = models.CharField(
        max_length=50, blank=True,
        help_text="e.g., 'Buy & Hold', 'Quarterly Review', 'Aggressive'"
    )
    
    # Status
    STATUS_CHOICES = [
        ('active', 'Active'),
        ('sold', 'Sold'),
        ('suspended', 'Suspended'),
    ]
    status = models.CharField(max_length=20, choices=STATUS_CHOICES, default='active')
    
    # Purchase info
    purchase_date = models.DateField()
    sell_date = models.DateField(null=True, blank=True)
    
    # Notes
    notes = models.TextField(blank=True)
    
    # Metadata
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        db_table = 'holding'
        unique_together = [['portfolio', 'ticker', 'status']]  # Only 1 active holding per ticker
        indexes = [
            models.Index(fields=['portfolio', 'status']),
            models.Index(fields=['portfolio', 'tier']),
            models.Index(fields=['portfolio', 'sector']),
        ]
    
    def __str__(self):
        return f"{self.ticker} ({self.quantity} @ Rp{self.avg_price:,})"
    
    @property
    def position_value(self):
        """Current position value"""
        return self.quantity * self.current_price
    
    @property
    def invested_amount(self):
        """Total amount invested"""
        return self.quantity * self.avg_price
    
    @property
    def unrealized_pl(self):
        """Unrealized profit/loss"""
        return self.position_value - self.invested_amount
    
    @property
    def unrealized_pl_pct(self):
        """Unrealized P/L percentage"""
        if self.invested_amount == 0:
            return Decimal('0')
        return (self.unrealized_pl / self.invested_amount) * Decimal('100')
    
    @property
    def hold_duration_days(self):
        """Days held"""
        from datetime import datetime, date
        if isinstance(self.purchase_date, str):
            purchase_date = datetime.fromisoformat(self.purchase_date).date()
        else:
            purchase_date = self.purchase_date
        
        end_date = self.sell_date if self.sell_date else date.today()
        return (end_date - purchase_date).days
    
    @property
    def dividend_yield(self):
        """Current dividend yield (to be populated from health check)"""
        latest_check = self.health_checks.filter(status='completed').latest('created_at')
        return latest_check.dividend_yield if latest_check else None


# ============================================================================
# Dividend
# ============================================================================

class Dividend(models.Model):
    """Dividend received from holding"""
    holding = models.ForeignKey(Holding, on_delete=models.CASCADE, related_name='dividends')
    
    # Dividend info
    ex_dividend_date = models.DateField()
    payment_date = models.DateField()
    dividend_per_share = models.DecimalField(max_digits=15, decimal_places=0)
    
    # Calculated
    total_amount = models.DecimalField(max_digits=18, decimal_places=0)
    
    # Status
    STATUS_CHOICES = [
        ('received', 'Received'),
        ('pending', 'Pending'),
        ('cancelled', 'Cancelled'),
    ]
    status = models.CharField(max_length=20, choices=STATUS_CHOICES, default='received')
    
    # Notes
    notes = models.TextField(blank=True)
    
    # Metadata
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        db_table = 'dividend'
        indexes = [
            models.Index(fields=['holding', 'payment_date']),
            models.Index(fields=['holding', 'status']),
        ]
        ordering = ['-payment_date']
    
    def __str__(self):
        return f"{self.holding.ticker} Dividend Rp{self.total_amount:,} ({self.payment_date})"
    
    def save(self, *args, **kwargs):
        """Auto-calculate total amount"""
        if not self.total_amount:
            self.total_amount = self.dividend_per_share * self.holding.quantity
        super().save(*args, **kwargs)


# ============================================================================
# Dividend Deployment Plan
# ============================================================================

class DividendDeployment(models.Model):
    """Track dividend deployment into crypto/cash/reinvest
    
    Note: Cryptocurrency dapat di-allocate ke portfolio berbeda!
    Contoh:
    - Dividend dari Stockbit portfolio
    - Crypto allocation deploy ke Indodax portfolio
    - Ditrack via source_dividend reference
    """
    dividend = models.OneToOneField(Dividend, on_delete=models.CASCADE, related_name='deployment')
    
    # Deployment allocation (Rp)
    crypto_allocation = models.DecimalField(max_digits=18, decimal_places=0)
    cash_allocation = models.DecimalField(max_digits=18, decimal_places=0)
    reinvest_allocation = models.DecimalField(max_digits=18, decimal_places=0)
    
    # Status
    STATUS_CHOICES = [
        ('pending', 'Pending'),
        ('partially_executed', 'Partially Executed'),
        ('executed', 'Executed'),
    ]
    status = models.CharField(max_length=20, choices=STATUS_CHOICES, default='pending')
    executed_date = models.DateTimeField(null=True, blank=True)
    
    # Notes
    notes = models.TextField(blank=True)
    
    class Meta:
        db_table = 'dividend_deployment'
        indexes = [
            models.Index(fields=['dividend']),
            models.Index(fields=['status']),
        ]
    
    def __str__(self):
        return f"Deployment for {self.dividend} ({self.status})"
    
    def save(self, *args, **kwargs):
        """Validate total equals dividend amount"""
        total = self.crypto_allocation + self.cash_allocation + self.reinvest_allocation
        if total != self.dividend.total_amount:
            raise ValueError(f"Allocations (Rp{total}) don't equal dividend (Rp{self.dividend.total_amount})")
        super().save(*args, **kwargs)
```

---

## 4. Health Check Models

```python
# ============================================================================
# Health Check
# ============================================================================

class HealthCheck(models.Model):
    """Quarterly health check results for holdings"""
    holding = models.ForeignKey(Holding, on_delete=models.CASCADE, related_name='health_checks')
    
    # Tier (denormalized for easy filtering)
    tier = models.CharField(max_length=20, choices=Holding.TIER_CHOICES)
    
    # Dividend metrics
    dividend_yield = models.DecimalField(max_digits=5, decimal_places=2, null=True, blank=True)
    payout_ratio = models.DecimalField(max_digits=5, decimal_places=2, null=True, blank=True)
    
    # Earnings trend
    EARNINGS_TREND_CHOICES = [
        ('growing', 'Growing'),
        ('flat', 'Flat'),
        ('declining', 'Declining'),
    ]
    earnings_trend = models.CharField(max_length=20, choices=EARNINGS_TREND_CHOICES, null=True, blank=True)
    
    # Earnings data (last 4 quarters)
    earnings_q1 = models.DecimalField(max_digits=15, decimal_places=0, null=True, blank=True)
    earnings_q2 = models.DecimalField(max_digits=15, decimal_places=0, null=True, blank=True)
    earnings_q3 = models.DecimalField(max_digits=15, decimal_places=0, null=True, blank=True)
    earnings_q4 = models.DecimalField(max_digits=15, decimal_places=0, null=True, blank=True)
    
    # Flags
    FLAG_CHOICES = [
        ('green', 'Green ✓'),
        ('yellow', 'Yellow ⚠️'),
        ('red', 'Red ❌'),
    ]
    
    dividend_flag = models.CharField(max_length=20, choices=FLAG_CHOICES, default='green')
    earnings_flag = models.CharField(max_length=20, choices=FLAG_CHOICES, default='green')
    overall_flag = models.CharField(max_length=20, choices=FLAG_CHOICES, default='green')
    
    # Sector context
    sector_outlook = models.CharField(
        max_length=20,
        choices=SectorIndicator.OUTLOOK_CHOICES,
        null=True, blank=True
    )
    
    # Recommendation
    RECOMMENDATION_CHOICES = [
        ('sell', 'SELL - Strong signals to exit'),
        ('watch', 'WATCH - Monitor next quarter'),
        ('hold', 'HOLD - Continue holding'),
        ('buy', 'BUY - Good entry point'),
    ]
    recommendation = models.CharField(max_length=20, choices=RECOMMENDATION_CHOICES, default='hold')
    
    # Justification
    rationale = models.TextField(blank=True, help_text="Why this recommendation")
    
    # Status
    STATUS_CHOICES = [
        ('draft', 'Draft'),
        ('completed', 'Completed'),
    ]
    status = models.CharField(max_length=20, choices=STATUS_CHOICES, default='draft')
    
    # Metadata
    reviewed_by = models.ForeignKey(User, on_delete=models.SET_NULL, null=True)
    review_period = models.CharField(max_length=10)  # e.g., "Q1 2025"
    created_at = models.DateTimeField(auto_now_add=True)
    completed_at = models.DateTimeField(null=True, blank=True)
    
    class Meta:
        db_table = 'health_check'
        indexes = [
            models.Index(fields=['holding', 'created_at']),
            models.Index(fields=['holding', 'status']),
            models.Index(fields=['overall_flag']),
        ]
        ordering = ['-created_at']
    
    def __str__(self):
        return f"HC: {self.holding.ticker} - {self.review_period} ({self.overall_flag})"
```

---

## 5. Crypto Models

```python
# ============================================================================
# Crypto Holding
# ============================================================================

class CryptoHolding(models.Model):
    """Individual crypto holdings (BTC/ETH)"""
    portfolio = models.ForeignKey(Portfolio, on_delete=models.CASCADE, related_name='crypto_holdings')
    
    ASSET_CHOICES = [
        ('BTC', 'Bitcoin'),
        ('ETH', 'Ethereum'),
    ]
    asset = models.CharField(max_length=10, choices=ASSET_CHOICES)
    
    # Holdings
    quantity = models.DecimalField(max_digits=18, decimal_places=8, validators=[MinValueValidator(0)])
    total_invested = models.DecimalField(max_digits=18, decimal_places=0, default=0)
    current_value = models.DecimalField(max_digits=18, decimal_places=0, default=0)
    current_price = models.DecimalField(max_digits=18, decimal_places=0, default=0)
    
    # Calculated fields
    @property
    def avg_cost(self):
        """Weighted average cost per unit"""
        if self.quantity == 0:
            return Decimal('0')
        return self.total_invested / self.quantity
    
    @property
    def unrealized_pl(self):
        """Unrealized profit/loss"""
        return self.current_value - self.total_invested
    
    @property
    def unrealized_pl_pct(self):
        """Unrealized P/L percentage"""
        if self.total_invested == 0:
            return Decimal('0')
        return (self.unrealized_pl / self.total_invested) * Decimal('100')
    
    # Metadata
    notes = models.TextField(blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        db_table = 'crypto_holding'
        unique_together = [['portfolio', 'asset']]
        indexes = [
            models.Index(fields=['portfolio', 'asset']),
        ]
    
    def __str__(self):
        return f"{self.asset}: {self.quantity} ({self.current_value})"


# ============================================================================
# Crypto Transaction (Generic DCA or manual buy)
# ============================================================================

class CryptoTransaction(models.Model):
    """Individual crypto buy transactions"""
    crypto_holding = models.ForeignKey(CryptoHolding, on_delete=models.CASCADE, related_name='transactions')
    
    # Transaction details
    transaction_date = models.DateField()
    asset = models.CharField(max_length=10, choices=CryptoHolding.ASSET_CHOICES)
    
    # Amount (IDR)
    amount_idr = models.DecimalField(max_digits=18, decimal_places=0, validators=[MinValueValidator(0)])
    
    # Price per unit (IDR)
    price_per_unit = models.DecimalField(max_digits=18, decimal_places=0, validators=[MinValueValidator(0)])
    
    # Quantity bought (crypto unit)
    quantity = models.DecimalField(max_digits=18, decimal_places=8, validators=[MinValueValidator(0)])
    
    # Fees
    fee = models.DecimalField(max_digits=18, decimal_places=0, default=0)
    
    # Source
    SOURCE_CHOICES = [
        ('dividend_deployment', 'From Dividend Deployment'),
        ('manual', 'Manual Purchase'),
        ('dca_schedule', 'From DCA Schedule'),
        ('opportunity', 'Opportunity Deployment'),
    ]
    source = models.CharField(max_length=30, choices=SOURCE_CHOICES, default='manual')
    
    # References
    dca_schedule_item = models.ForeignKey(
        'DCAScheduleItem', on_delete=models.SET_NULL, null=True, blank=True,
        related_name='crypto_transactions'
    )
    dividend_deployment = models.ForeignKey(
        'DividendDeployment', on_delete=models.SET_NULL, null=True, blank=True
    )
    
    # Notes
    notes = models.TextField(blank=True)
    
    # Metadata
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        db_table = 'crypto_transaction'
        indexes = [
            models.Index(fields=['crypto_holding', 'transaction_date']),
            models.Index(fields=['source']),
        ]
        ordering = ['transaction_date']
    
    def __str__(self):
        return f"{self.asset} {self.quantity} @ Rp{self.price_per_unit:,} ({self.transaction_date})"
    
    def save(self, *args, **kwargs):
        """Update parent holding on save"""
        if not self.asset:
            self.asset = self.crypto_holding.asset
        super().save(*args, **kwargs)
        self._update_holding()
    
    def _update_holding(self):
        """Recalculate holding's average cost and total invested"""
        holding = self.crypto_holding
        transactions = holding.transactions.all()
        
        total_amount = sum(t.amount_idr for t in transactions)
        total_quantity = sum(t.quantity for t in transactions)
        
        holding.total_invested = total_amount
        holding.quantity = total_quantity
        holding.save(update_fields=['total_invested', 'quantity', 'updated_at'])


# ============================================================================
# DCA Schedule
# ============================================================================

class DCASchedule(models.Model):
    """DCA plan for crypto accumulation"""
    portfolio = models.ForeignKey(Portfolio, on_delete=models.CASCADE, related_name='dca_schedules')
    
    # Schedule parameters
    total_amount = models.DecimalField(max_digits=18, decimal_places=0)
    batches = models.IntegerField(validators=[MinValueValidator(1)])
    
    FREQUENCY_CHOICES = [
        ('weekly', 'Weekly'),
        ('biweekly', 'Bi-weekly'),
        ('monthly', 'Monthly'),
    ]
    frequency = models.CharField(max_length=20, choices=FREQUENCY_CHOICES)
    
    start_date = models.DateField()
    
    # Asset allocation
    btc_percentage = models.DecimalField(max_digits=5, decimal_places=2, default=Decimal('80.00'))
    eth_percentage = models.DecimalField(max_digits=5, decimal_places=2, default=Decimal('20.00'))
    
    # Source
    SOURCE_CHOICES = [
        ('dividend', 'From Dividend'),
        ('manual', 'Manual Creation'),
    ]
    source = models.CharField(max_length=20, choices=SOURCE_CHOICES, default='manual')
    dividend_deployment = models.ForeignKey(
        'DividendDeployment', on_delete=models.SET_NULL, null=True, blank=True
    )
    
    # Status
    STATUS_CHOICES = [
        ('active', 'Active'),
        ('completed', 'Completed'),
        ('paused', 'Paused'),
        ('cancelled', 'Cancelled'),
    ]
    status = models.CharField(max_length=20, choices=STATUS_CHOICES, default='active')
    
    # Metadata
    created_at = models.DateTimeField(auto_now_add=True)
    completed_at = models.DateTimeField(null=True, blank=True)
    
    class Meta:
        db_table = 'dca_schedule'
        indexes = [
            models.Index(fields=['portfolio', 'status']),
            models.Index(fields=['status', 'start_date']),
        ]
    
    def __str__(self):
        return f"DCA: {self.batches} batches of Rp{self.total_amount // self.batches:,}"
    
    def get_batch_amount(self):
        """Amount per batch"""
        return self.total_amount // self.batches
    
    def get_completion_rate(self):
        """Percentage completed"""
        items = self.items.all()
        executed = items.filter(status='executed').count()
        return (executed / items.count() * 100) if items.count() > 0 else 0


# ============================================================================
# DCA Schedule Item
# ============================================================================

class DCAScheduleItem(models.Model):
    """Individual batch in a DCA schedule"""
    dca_schedule = models.ForeignKey(DCASchedule, on_delete=models.CASCADE, related_name='items')
    
    # Scheduled execution
    scheduled_date = models.DateField()
    amount = models.DecimalField(max_digits=18, decimal_places=0)
    
    # Status
    STATUS_CHOICES = [
        ('pending', 'Pending'),
        ('executed', 'Executed'),
        ('skipped', 'Skipped'),
    ]
    status = models.CharField(max_length=20, choices=STATUS_CHOICES, default='pending')
    
    # Actual execution
    executed_date = models.DateTimeField(null=True, blank=True)
    
    # Notes
    skip_reason = models.CharField(max_length=200, blank=True)
    notes = models.TextField(blank=True)
    
    class Meta:
        db_table = 'dca_schedule_item'
        indexes = [
            models.Index(fields=['dca_schedule', 'scheduled_date']),
            models.Index(fields=['status']),
        ]
        ordering = ['scheduled_date']
    
    def __str__(self):
        return f"DCA Batch #{self.pk}: Rp{self.amount:,} ({self.scheduled_date})"
```

---

## 6. Cash Reserve Models

```python
# ============================================================================
# Cash Reserve
# ============================================================================

class CashReserve(models.Model):
    """Cash reserve tracking"""
    portfolio = models.OneToOneField(Portfolio, on_delete=models.CASCADE, related_name='cash_reserve')
    
    # Balance
    current_balance = models.DecimalField(max_digits=18, decimal_places=0, default=0)
    target_reserve = models.DecimalField(max_digits=18, decimal_places=0, default=0)
    
    # Status
    STATUS_CHOICES = [
        ('sufficient', 'Sufficient (✓)'),
        ('moderate', 'Moderate (⚠️)'),
        ('low', 'Low (❌)'),
    ]
    @property
    def status(self):
        """Determine status based on target"""
        if self.current_balance > self.target_reserve:
            return 'sufficient'
        elif self.current_balance > self.target_reserve * Decimal('0.5'):
            return 'moderate'
        else:
            return 'low'
    
    # Metadata
    last_updated = models.DateTimeField(auto_now=True)
    
    class Meta:
        db_table = 'cash_reserve'
    
    def __str__(self):
        return f"Cash: Rp{self.current_balance:,} (Target: Rp{self.target_reserve:,})"


# ============================================================================
# Cash Transaction
# ============================================================================

class CashTransaction(models.Model):
    """Cash flow tracking"""
    portfolio = models.ForeignKey(Portfolio, on_delete=models.CASCADE, related_name='cash_transactions')
    
    # Transaction type
    TRANSACTION_TYPE_CHOICES = [
        ('deposit', 'Deposit'),
        ('withdrawal', 'Withdrawal'),
        ('allocation', 'Dividend Allocation'),
        ('deployment', 'Opportunity Deployment'),
    ]
    transaction_type = models.CharField(max_length=30, choices=TRANSACTION_TYPE_CHOICES)
    
    # Amount
    amount = models.DecimalField(max_digits=18, decimal_places=0)
    
    # Purpose
    PURPOSE_CHOICES = [
        ('initial', 'Initial'),
        ('dividend', 'From Dividend'),
        ('opportunity', 'Market Opportunity'),
        ('emergency', 'Emergency'),
        ('dca_reserve', 'DCA Reserve'),
        ('other', 'Other'),
    ]
    purpose = models.CharField(max_length=30, choices=PURPOSE_CHOICES, default='other')
    
    # Transaction date
    transaction_date = models.DateField()
    
    # Notes
    notes = models.TextField(blank=True)
    
    # Metadata
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        db_table = 'cash_transaction'
        indexes = [
            models.Index(fields=['portfolio', 'transaction_date']),
            models.Index(fields=['transaction_type']),
        ]
        ordering = ['-transaction_date']
    
    def __str__(self):
        return f"{self.transaction_type}: Rp{self.amount:,} ({self.transaction_date})"
```

---

## 7. Unified Transaction Log

```python
# ============================================================================
# Unified Transaction Log (Audit Trail)
# ============================================================================

class UnifiedTransaction(models.Model):
    """Centralized audit log for all transactions"""
    portfolio = models.ForeignKey(Portfolio, on_delete=models.CASCADE, related_name='all_transactions')
    
    # Transaction type
    TRANSACTION_TYPE_CHOICES = [
        ('stock_buy', 'Stock Buy'),
        ('stock_sell', 'Stock Sell'),
        ('dividend_received', 'Dividend Received'),
        ('dividend_deployed', 'Dividend Deployed'),
        ('crypto_buy', 'Crypto Buy'),
        ('dca_executed', 'DCA Executed'),
        ('cash_deposit', 'Cash Deposit'),
        ('cash_withdrawal', 'Cash Withdrawal'),
        ('rebalance', 'Rebalancing'),
    ]
    transaction_type = models.CharField(max_length=30, choices=TRANSACTION_TYPE_CHOICES)
    
    # Asset info
    asset_symbol = models.CharField(max_length=20)  # BBCA, BTC, etc
    quantity = models.DecimalField(max_digits=18, decimal_places=8, null=True, blank=True)
    price_per_unit = models.DecimalField(max_digits=18, decimal_places=0, null=True, blank=True)
    total_amount = models.DecimalField(max_digits=18, decimal_places=0)
    
    # Related entities (can reference different models)
    content_type = models.CharField(max_length=50)  # 'holding', 'crypto_holding', 'dividend'
    object_id = models.CharField(max_length=20)
    
    # Transaction date
    transaction_date = models.DateField()
    
    # Notes
    notes = models.TextField(blank=True)
    
    # Metadata
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        db_table = 'unified_transaction'
        indexes = [
            models.Index(fields=['portfolio', 'transaction_date']),
            models.Index(fields=['transaction_type']),
            models.Index(fields=['asset_symbol']),
        ]
        ordering = ['-transaction_date']
    
    def __str__(self):
        return f"{self.transaction_type}: {self.asset_symbol} ({self.transaction_date})"
```

---

## 8. Watchlist Model

```python
# ============================================================================
# Watchlist
# ============================================================================

class Watchlist(models.Model):
    """Candidates for future rotation (per portfolio/broker)
    
    Each portfolio maintains separate watchlist:
    - Stockbit watchlist: BBCA, BBRI candidates
    - Mirae watchlist: BBCA, BBRI (same ticker, different broker context)
    """
    portfolio = models.ForeignKey(Portfolio, on_delete=models.CASCADE, related_name='watchlist')
    
    # Ticker info
    ticker = models.CharField(max_length=10)
    company_name = models.CharField(max_length=200, blank=True)
    
    # Target tier for this candidate
    tier = models.CharField(max_length=20, choices=Holding.TIER_CHOICES)
    
    # Target entry
    target_buy_price = models.DecimalField(max_digits=15, decimal_places=0, null=True, blank=True)
    current_yield = models.DecimalField(max_digits=5, decimal_places=2, null=True, blank=True)
    
    # Priority
    PRIORITY_CHOICES = [
        ('low', 'Low'),
        ('medium', 'Medium'),
        ('high', 'High'),
    ]
    priority = models.CharField(max_length=20, choices=PRIORITY_CHOICES, default='medium')
    
    # Rationale
    rationale = models.TextField(blank=True)
    
    # Status
    STATUS_CHOICES = [
        ('active', 'Active'),
        ('purchased', 'Purchased'),
        ('cancelled', 'Cancelled'),
    ]
    status = models.CharField(max_length=20, choices=STATUS_CHOICES, default='active')
    
    # Metadata
    added_date = models.DateField(auto_now_add=True)
    purchased_date = models.DateField(null=True, blank=True)
    
    class Meta:
        db_table = 'watchlist'
        indexes = [
            models.Index(fields=['portfolio', 'status']),
            models.Index(fields=['portfolio', 'tier']),
        ]
    
    def __str__(self):
        return f"{self.ticker} [{self.tier}]"
```

---

## 9. Management Commands & Signals

```python
# ============================================================================
# Django Signals (Auto-calculations)
# ============================================================================

from django.db.models.signals import post_save, post_delete
from django.dispatch import receiver

@receiver(post_save, sender=CryptoTransaction)
def update_crypto_holding_on_transaction(sender, instance, created, **kwargs):
    """Update crypto holding average cost after each transaction"""
    if created:
        instance._update_holding()
        # Invalidate cache
        cache.delete(f'net_worth_{instance.crypto_holding.portfolio.user.id}')

@receiver(post_save, sender=Dividend)
def create_deployment_plan(sender, instance, created, **kwargs):
    """Auto-create deployment plan for new dividend"""
    if created and instance.status == 'received':
        portfolio = instance.holding.portfolio
        settings = portfolio.settings
        
        DividendDeployment.objects.create(
            dividend=instance,
            crypto_allocation=int(instance.total_amount * settings.dividend_crypto_pct / 100),
            cash_allocation=int(instance.total_amount * settings.dividend_cash_pct / 100),
            reinvest_allocation=int(instance.total_amount * settings.dividend_reinvest_pct / 100),
        )

@receiver(post_save, sender=Holding)
def invalidate_portfolio_cache(sender, instance, **kwargs):
    """Invalidate cache when holding changes"""
    cache.delete(f'net_worth_{instance.portfolio.user.id}')
    cache.delete(f'tier_allocation_{instance.portfolio.user.id}')

@receiver(post_delete, sender=CryptoTransaction)
def update_holding_on_delete(sender, instance, **kwargs):
    """Recalculate holding when transaction deleted"""
    instance._update_holding()
```

---

## 10. Database Indexes Summary

```python
# Critical indexes for performance

indexes = [
    # User segregation (CRITICAL)
    models.Index(fields=['user']),
    models.Index(fields=['portfolio', 'user']),
    
    # Status filtering
    models.Index(fields=['status']),
    models.Index(fields=['portfolio', 'status']),
    
    # Date range queries
    models.Index(fields=['transaction_date']),
    models.Index(fields=['portfolio', 'transaction_date']),
    
    # Tier-based filtering
    models.Index(fields=['tier']),
    models.Index(fields=['portfolio', 'tier']),
    
    # Sector analysis
    models.Index(fields=['sector']),
    models.Index(fields=['portfolio', 'sector']),
    
    # Recent queries
    models.Index(fields=['-created_at']),
    
    # Combined queries
    models.Index(fields=['portfolio', 'ticker', 'status']),
]
```

---

## 11. Migration Strategy

```bash
# Generate migrations
python manage.py makemigrations apps.portfolio

# Create migrations for each app
python manage.py makemigrations apps.crypto
python manage.py makemigrations apps.cash
python manage.py makemigrations apps.analytics

# Apply migrations
python manage.py migrate

# Check migration status
python manage.py showmigrations

# Squash migrations (if needed, after development)
python manage.py squashmigrations apps.portfolio 0010
```

---

## 12. Data Flow & State Transitions

### 12.1 Dividend Processing Flow

```mermaid
graph LR
    A["Dividend<br/>Received"] -->|"Auto-create<br/>deployment plan"| B["DividendDeployment<br/>PENDING"]
    B -->|"Record crypto<br/>transactions"| C["Crypto DCA<br/>Executed"]
    B -->|"Add to<br/>cash reserve"| D["CashReserve<br/>Updated"]
    B -->|"Record stock<br/>purchase"| E["Holding<br/>Reinvested"]
    C --> F["DividendDeployment<br/>EXECUTED"]
    D --> F
    E --> F
    
    style A fill:#fff4e6
    style F fill:#e6f4ea
    style B fill:#fce5cd
```

### 12.2 Health Check & Rotation Flow

```mermaid
graph LR
    A["Quarterly<br/>Review<br/>Trigger"] -->|"Fetch holding<br/>data"| B["Input Financial<br/>Metrics"]
    B -->|"Calculate<br/>flags"| C["Health Check<br/>Results"]
    C -->|"red flags<br/>+ sector bearish"| D["SELL<br/>Recommendation"]
    C -->|"green flags<br/>+ sector bullish"| E["HOLD/BUY<br/>Recommendation"]
    D -->|"Execute"| F["Sell Holding"]
    E -->|"Monitor"| G["Continue<br/>Holding"]
    F --> H["Add to<br/>Watchlist:<br/>Replacement"]
    H -->|"Buy signal"| I["Purchase<br/>New Holding"]
    I -->|"Rebalance"| J["Tier Allocation<br/>Updated"]
    
    style A fill:#fff4e6
    style D fill:#ffcccc
    style E fill:#ccffcc
    style J fill:#e6f4ea
```

### 12.3 DCA Schedule Execution

```mermaid
graph TD
    A["DCA Schedule<br/>Created"] -->|"Generate N items<br/>with scheduled_date"| B["DCAScheduleItem x N"]
    B -->|"Scheduled date<br/>reached"| C["PENDING"]
    C -->|"Execute DCA"| D["Create<br/>CryptoTransaction"]
    D -->|"BTC/ETH split"| E["Update CryptoHolding<br/>avg_cost"]
    E -->|"All batches<br/>executed"| F["Schedule Status<br/>= COMPLETED"]
    C -->|"Skip batch"| G["Mark<br/>SKIPPED"]
    G -->|"All others<br/>executed"| F
    
    style F fill:#e6f4ea
    style G fill:#fff4e6
```

### 12.4 Rebalancing Logic

```mermaid
graph LR
    A["Portfolio<br/>Drift Check"] -->|"Compare actual<br/>vs target"| B["Drift > 10%?"]
    B -->|"Yes"| C["Calculate<br/>Adjustments"]
    B -->|"No"| D["No Action"]
    C -->|"Under-allocated<br/>tier"| E["Buy<br/>Recommendation"]
    C -->|"Over-allocated<br/>tier"| F["Sell<br/>Recommendation"]
    E -->|"From<br/>Watchlist"| G["Execute<br/>Buy"]
    F -->|"From<br/>Rotation"| H["Execute<br/>Sell"]
    G --> I["Tier Allocation<br/>Rebalanced"]
    H --> I
    
    style I fill:#e6f4ea
    style D fill:#f0f0f0
```

## 13. Database Relationships & Constraints

### 13.1 Critical Cardinality Relationships

```mermaid
graph TB
    subgraph Auth["Authentication Layer"]
        U["User<br/>(Django Auth)"]
    end
    
    subgraph Portfolio["Portfolio Container"]
        P["Portfolio<br/>(1:1 with User)"]
        PS["PortfolioSettings<br/>(1:1 with Portfolio)"]
        CR["CashReserve<br/>(1:1 with Portfolio)"]
    end
    
    subgraph Stocks["Stock Portfolio"]
        H["Holding<br/>(1:M with Portfolio)"]
        D["Dividend<br/>(1:M with Holding)"]
        DD["DividendDeployment<br/>(1:1 with Dividend)"]
        HC["HealthCheck<br/>(1:M with Holding)"]
    end
    
    subgraph Crypto["Crypto Portfolio"]
        CH["CryptoHolding<br/>(1:M with Portfolio<br/>MAX 2 per portfolio)"]
        CT["CryptoTransaction<br/>(1:M with CryptoHolding)"]
        DS["DCASchedule<br/>(1:M with Portfolio)"]
        DSI["DCAScheduleItem<br/>(1:M with DCASchedule)"]
    end
    
    subgraph Other["Other"]
        UT["UnifiedTransaction<br/>(1:M with Portfolio<br/>Audit Log)"]
        WL["Watchlist<br/>(1:M with Portfolio)"]
    end
    
    U -->|"1:1"| P
    P -->|"1:1"| PS
    P -->|"1:1"| CR
    P -->|"1:M"| H
    P -->|"1:M"| CH
    P -->|"1:M"| DS
    P -->|"1:M"| UT
    P -->|"1:M"| WL
    
    H -->|"1:M"| D
    H -->|"1:M"| HC
    D -->|"1:1"| DD
    
    CH -->|"1:M"| CT
    DS -->|"1:M"| DSI
    DSI -->|"0:1"| CT
    
    style U fill:#e3f2fd
    style P fill:#fff3e0
    style H fill:#fce4ec
    style CH fill:#f3e5f5
    style UT fill:#e0f2f1
```

### 13.2 ON DELETE Behavior Matrix

```mermaid
graph LR
    subgraph Delete["Deletion Cascade"]
        A["User Deleted"]
        B["Portfolio Deleted<br/>(CASCADE)"]
        C["All Holdings Deleted<br/>(CASCADE)"]
        D["All Dividends Deleted<br/>(CASCADE)"]
        E["All DCA Schedules<br/>Deleted (CASCADE)"]
    end
    
    subgraph SetNull["SET NULL Actions"]
        F["HealthCheck.sector_id<br/>= NULL"]
        G["HealthCheck.reviewed_by<br/>= NULL"]
        H["CryptoTransaction.dca_schedule<br/>= NULL"]
    end
    
    A --> B --> C --> D
    C --> E
    C --> F
    D --> G
    E --> H
    
    style A fill:#ffebee
    style E fill:#ffcccc
    style H fill:#fff3e0
```

---

**Next Steps:**
1. Create Django app structure
2. Implement models.py for each app
3. Run migrations
4. Create admin interface for data entry
5. Implement service layer with business logic

---

## 12. Multi-Portfolio Design Rationale (Option B)

### Why 1 User : N Portfolios?

**Real-world scenario (Mas Kaqfa):**
```
User: Kaqfa
├─ Stockbit Portfolio
│  ├─ Holdings: BBCA, BBRI, UNTR, TPMA
│  ├─ Cash: Rp 50jt (IDR)
│  ├─ Dividends: Quarterly from Stockbit
│  └─ Settings: 75% dividend to crypto
│
├─ Indodax Portfolio
│  ├─ Holdings: BTC, ETH
│  ├─ Cash: USDT or equivalent
│  ├─ DCA: Monthly from Stockbit dividends
│  └─ Settings: Conservative (crypto only)
│
└─ Mirae Portfolio (Future)
   ├─ Holdings: Separate from Stockbit
   ├─ Cash: Different account
   ├─ Settings: Different risk profile
   └─ Rebalancing: Independent strategy
```

### Benefits:

**1. Clear Separation of Concerns**
```python
# Each portfolio is independent context
stockbit_portfolio = Portfolio.objects.get(user=user, broker='stockbit')
indodax_portfolio = Portfolio.objects.get(user=user, broker='indodax')

# No ambiguity
stockbit_portfolio.cash_reserve  # Rp 50jt
indodax_portfolio.cash_reserve   # USDT equivalent in IDR

# Tier allocation per portfolio
stockbit_portfolio.get_tier_allocation()  # Clear
indodax_portfolio.get_tier_allocation()   # Separate calculation
```

**2. Per-Portfolio Settings**
```python
# Stockbit: Conservative
stockbit_settings.dividend_crypto_pct = 75  # Dividend mostly to crypto
stockbit_settings.cash_target_months = 6

# Indodax: Aggressive
indodax_settings.dividend_crypto_pct = 90  # Almost all to crypto
indodax_settings.btc_allocation_pct = 60   # More BTC than ETH
indodax_settings.eth_allocation_pct = 40
```

**3. Cross-Portfolio Transactions**
```python
# Dividend from Stockbit → Crypto DCA in Indodax
dividend = Dividend.objects.get(holding__portfolio=stockbit_portfolio)
dca_schedule = DCASchedule.objects.create(
    portfolio=indodax_portfolio,  # Different portfolio!
    source_dividend=dividend,      # Track source
    total_amount=750_000
)
```

**4. Accurate Reporting Per Broker**
```python
# Net worth breakdown
total_stocks = stockbit_portfolio.total_stock_value     # Rp 300jt
total_crypto = indodax_portfolio.total_crypto_value     # Rp 150jt
total_cash = (
    stockbit_portfolio.cash_reserve.current_balance +
    indodax_portfolio.cash_reserve.current_balance
)  # Consolidated

total_net_worth = total_stocks + total_crypto + total_cash  # Rp 500jt
```

**5. Tax & Compliance**
```python
# Each broker = separate tax entity
stockbit_transactions = stockbit_portfolio.all_transactions.all()
indodax_transactions = indodax_portfolio.all_transactions.all()

# Easy audit per broker
```

**6. Future-Proof**
```python
# Easy to add new broker
mirae_portfolio = Portfolio.objects.create(
    user=user,
    name="Mirae Securities",
    broker='mirae',
    primary_currency='IDR'
)

# Everything works automatically
```

### Migration Path:

**Phase 1 (Current MVP):** 
- Support single portfolio (Stockbit)
- Schema ready for multiple

**Phase 2 (Add Indodax):**
```python
# Just create new portfolio
indodax_portfolio = Portfolio.objects.create(
    user=user,
    broker='indodax',
    name='Indodax'
)
```

**Phase 3 (Add Mirae):**
```python
# Same process
mirae_portfolio = Portfolio.objects.create(
    user=user,
    broker='mirae',
    name='Mirae Securities'
)
```

### Dashboard Evolution:

**MVP (Single Portfolio):**
```
GET /portfolio/
  - Single portfolio dashboard
  - Holdings, dividends, crypto, cash
```

**Phase 2 (Multiple Portfolios):**
```
GET /portfolios/
  - List of portfolios: Stockbit, Indodax
  - Quick stats per portfolio

GET /portfolio/<id>/
  - Individual portfolio detail

GET /dashboard/aggregate/
  - Total net worth across all
  - Performance comparison
```

---

_Database schema designed for current multi-broker reality and future scalability._