# 🏆 Best Practices Guide

This comprehensive guide outlines proven patterns and recommendations for using Laravel TDDraft effectively in your Test-Driven Development workflow with the complete five-command system.

## 🚀 Five-Command Workflow Mastery

### 🔄 Command Sequence Best Practices

Follow this optimized sequence for maximum TDD effectiveness:

```bash
# 1. 🏗️ Initialize once per project
php artisan tdd:init

# 2. 🧪 Create organized draft tests with tracking
php artisan tdd:make "Feature description" --type=feature --path=Domain/Feature

# 3. 🔄 Run and iterate rapidly
php artisan tdd:test --filter="feature description"

# 4. 📋 List and manage strategically
php artisan tdd:list --details

# 5. 🚀 Promote systematically
php artisan tdd:promote <reference> --target=Feature
```

### 📝 `tdd:make` Excellence

Create well-organized tests with proper metadata and structure:

#### Domain-Driven Organization
```bash
# Feature tests by business domain
php artisan tdd:make "User can complete checkout" --path=Ecommerce/Checkout
php artisan tdd:make "Customer can track order" --path=Ecommerce/Orders
php artisan tdd:make "Admin can process refunds" --path=Ecommerce/Admin

# Unit tests by service layer
php artisan tdd:make "Payment service validates credit cards" --type=unit --path=Services/Payment
php artisan tdd:make "Email service sends notifications" --type=unit --path=Services/Email

# API integration tests
php artisan tdd:make "Stripe payment gateway integration" --path=Integrations/Payment
```

#### Strategic Test Naming
```bash
# ✅ Good: Behavior-focused names
php artisan tdd:make "User receives welcome email after registration"
php artisan tdd:make "Order total includes tax calculation"
php artisan tdd:make "Admin can bulk update user permissions"

# ❌ Avoid: Technical or vague names
php artisan tdd:make "Test user model"
php artisan tdd:make "Check validation"
php artisan tdd:make "Database test"
```

### 🧪 `tdd:test` Optimization

#### Focused Testing Strategies
```bash
# Focus on current feature development
php artisan tdd:test --filter="checkout"

# Run performance-optimized testing
php artisan tdd:test --coverage --parallel

# Debug-focused testing
php artisan tdd:test --stop-on-failure --filter="failing test"

# Type-specific testing
# (tdd:test --filter matches test names, not types: use the Pest groups)
./vendor/bin/pest --testsuite=tddraft --group=unit     # Run all unit drafts
./vendor/bin/pest --testsuite=tddraft --group=feature  # Run all feature drafts
```

#### Test Iteration Patterns
```bash
# Red-Green-Refactor cycle
php artisan tdd:make "User can reset password"
php artisan tdd:test --filter="reset password"  # RED: Should fail
# ... implement feature ...
php artisan tdd:test --filter="reset password"  # GREEN: Should pass
# ... refactor code ...
php artisan tdd:test --filter="reset password"  # BLUE: Still passes
```

### 📊 Status Tracking Mastery

Leverage automatic status tracking for intelligent test management:

#### Monitor Test Evolution
```bash
# Show how a single test evolved over time
php artisan tdd:history tdd-20250718142530-Abc123

# Overall progress and average time from red to green
php artisan tdd:stats

# Check status file for test stability patterns
jq '.[] | select(.history | length > 3)' tests/TDDraft/.status.json

# Review failing tests
php artisan tdd:list --status=failed,error --details

# Find tests ready for promotion (passing)
php artisan tdd:list --status=passed
```

#### Environment-Specific Tracking
```env
# Development: Full tracking with extensive history
LARAVEL_TDDRAFT_TRACK_HISTORY=true
LARAVEL_TDDRAFT_MAX_HISTORY=100

# CI: Minimal tracking for performance
LARAVEL_TDDRAFT_TRACK_HISTORY=false
LARAVEL_TDDRAFT_MAX_HISTORY=1

# Team lead: Extended tracking for analysis
LARAVEL_TDDRAFT_MAX_HISTORY=200
```

#### Status-Based Decision Making
```bash
# Identify promotion candidates
php artisan tdd:list --details | awk '/Passed.*0 history/ {print $2}'

# Find problematic tests requiring attention
php artisan tdd:list --details | awk '/Failed.*[3-9] history/ {print $2}'
```

### 📋 `tdd:list` Strategic Management

Use listing capabilities for effective test portfolio management:

#### Portfolio Overview
```bash
# Comprehensive portfolio review
php artisan tdd:list --details

# Focus on specific domains
php artisan tdd:list --path=Ecommerce --type=feature
php artisan tdd:list --path=Services --type=unit

# Status-based filtering
php artisan tdd:list --status=passed         # Ready for promotion
php artisan tdd:list --status=failed,error   # Needs attention
php artisan tdd:list --status=unknown        # Never run
```

#### Sprint Planning Integration
```bash
# Weekly review for sprint planning
php artisan tdd:list --details > docs/tdd-status-$(date +%Y%m%d).md

# Feature completeness check
php artisan tdd:list --path=UserManagement | wc -l
```

### 🚀 `tdd:promote` Excellence

Promote tests systematically and safely with full audit trail:

#### Pre-Promotion Verification
```bash
# Always test before promoting
php artisan tdd:test --filter="<reference>"

# Verify test isolation (a reference filter runs only that draft's Pest group)
php artisan tdd:test --filter=tdd-20250718142530-Abc123

# Check for external dependencies
grep -n "TODO\|FIXME\|HACK" tests/TDDraft/*Test.php
```

#### Strategic Promotion Patterns
```bash
# Descriptive file organization
php artisan tdd:promote tdd-20250718142530-Abc123 --new-file=UserCheckoutWorkflowTest --target=Feature

# Batch promotion for related features
php artisan tdd:promote tdd-20250718142530-Abc123 --file=UserManagementTest.php
php artisan tdd:promote tdd-20250718142531-Def456 --file=UserManagementTest.php

# Safe promotion with backup
php artisan tdd:promote tdd-20250718142530-Abc123 --keep-draft

# Target-specific promotion (into a subfolder of tests/Unit)
php artisan tdd:promote tdd-20250718142530-Abc123 --target=Unit --new-file=Services/PaymentServiceTest
```

#### Post-Promotion Verification
```bash
# Verify in main test suite
pest tests/Feature/UserCheckoutWorkflowTest.php

# Run full suite for integration
pest

# Check for naming conflicts
find tests/ -name "*Checkout*Test.php"
```

---

## 📂 Test Organization Excellence

### 🏗️ Directory Structure Best Practices

Organize draft tests by business domain and technical layer:

```
tests/TDDraft/
├── Auth/                          # Authentication domain
│   ├── Registration/              # Feature subdomain
│   │   ├── UserCanRegisterTest.php
│   │   ├── EmailVerificationTest.php
│   │   └── WelcomeEmailTest.php
│   ├── Authentication/            # Feature subdomain
│   │   ├── UserCanLoginTest.php
│   │   ├── PasswordResetTest.php
│   │   └── TwoFactorAuthTest.php
│   └── Authorization/             # Feature subdomain
│       ├── RoleBasedAccessTest.php
│       └── PermissionCheckTest.php
├── Ecommerce/                     # Business domain
│   ├── Checkout/
│   │   ├── GuestCheckoutTest.php
│   │   ├── PaymentProcessingTest.php
│   │   └── OrderConfirmationTest.php
│   ├── Inventory/
│   │   ├── StockManagementTest.php
│   │   └── ProductAvailabilityTest.php
│   └── Services/                  # Unit tests for services
│       ├── PaymentServiceTest.php
│       ├── InventoryServiceTest.php
│       └── ShippingServiceTest.php
├── Admin/                         # Administrative features
│   ├── UserManagementTest.php
│   ├── SystemSettingsTest.php
│   └── ReportingTest.php
└── .status.json                   # Status tracking file
```

### 🏷️ Naming Conventions Excellence

#### Test File Names
Use behavior-driven names that express business value:

```php
// ✅ Excellent: Clear business behavior
UserCanCompleteCheckoutWithValidPaymentTest.php
AdminCanBulkUpdateUserPermissionsTest.php
CustomerReceivesOrderConfirmationEmailTest.php
PaymentServiceValidatesCreditCardFormatTest.php

// ✅ Good: Clear technical behavior
ProductInventoryUpdatesAfterPurchaseTest.php
EmailServiceSendsWelcomeNotificationTest.php
AuthenticationServiceValidatesTokenTest.php

// ❌ Avoid: Vague or technical focus
UserTest.php
PaymentTest.php
ValidationTest.php
TestCase1.php
```

#### Test Description Names
Write test descriptions as specifications:

```php
// ✅ Excellent: Reads like a specification
it('prevents order submission when inventory is insufficient', function (): void {
    // ...
});

it('applies discount code to order total before tax calculation', function (): void {
    // ...
});

it('sends email notification to admin when suspicious payment detected', function (): void {
    // ...
});

// ❌ Avoid: Technical or implementation-focused
it('tests order validation', function (): void {
    // ...
});

it('checks database integrity', function (): void {
    // ...
});
```

---

## ✍️ Writing Exceptional Draft Tests

### 🧪 TDD Red-Green-Refactor Excellence

#### Start with Intentionally Failing Tests (Red Phase)
```php
it('allows user registration with valid data', function (): void {
    // RED PHASE: This will fail initially - that's expected in TDD!
    $response = $this->post('/register', [
        'name' => 'John Doe',
        'email' => 'john@example.com',
        'password' => 'securepassword123',
        'password_confirmation' => 'securepassword123',
    ]);

    $response->assertStatus(201);
    $response->assertJsonStructure([
        'user' => ['id', 'name', 'email'],
        'token'
    ]);
    
    $this->assertDatabaseHas('users', [
        'email' => 'john@example.com',
    ]);
})->group('tddraft', 'feature', 'tdd-20250718142530-Abc123');
```

#### Green Phase Implementation
```php
// After implementing minimal feature code:
php artisan tdd:test --filter="user registration"
// ✅ Now passes - achieved GREEN phase
```

#### Refactor Phase Excellence
```php
// Refactor with confidence, tests provide safety net:
it('validates registration data comprehensively', function (): void {
    // Test remains stable while refactoring implementation
    $response = $this->post('/register', [
        'email' => 'invalid-email-format',
    ]);

    $response->assertStatus(422);
    $response->assertJsonValidationErrors(['email']);
})->group('tddraft', 'feature', 'tdd-20250718142531-Def456');
```

### 🎯 Atomic Test Principles

#### One Behavior Per Test
```php
// ✅ Excellent: Single responsibility
it('validates email format during registration', function (): void {
    $response = $this->post('/register', [
        'email' => 'invalid-email',
        'name' => 'John Doe',
        'password' => 'password123',
    ]);

    $response->assertStatus(422);
    $response->assertJsonValidationErrors(['email']);
})->group('tddraft', 'feature', 'tdd-20250718142532-Ghi789');

// ✅ Separate test for password validation
it('validates password strength during registration', function (): void {
    $response = $this->post('/register', [
        'email' => 'john@example.com',
        'name' => 'John Doe',
        'password' => '123',  // Weak password
    ]);

    $response->assertStatus(422);
    $response->assertJsonValidationErrors(['password']);
})->group('tddraft', 'feature', 'tdd-20250718142533-Jkl012');

// ❌ Avoid: Multiple behaviors in one test
it('handles all registration validation', function (): void {
    // Don't test email, password, name validation all together
});
```

#### Test Independence
```php
// ✅ Excellent: Self-contained test
it('calculates order total with multiple items correctly', function (): void {
    // Setup data within test
    $user = User::factory()->create();
    $product1 = Product::factory()->create(['price' => 29.99]);
    $product2 = Product::factory()->create(['price' => 15.50]);
    
    $response = $this->actingAs($user)->post('/cart/add', [
        'items' => [
            ['product_id' => $product1->id, 'quantity' => 2],
            ['product_id' => $product2->id, 'quantity' => 1],
        ]
    ]);
    
    $expectedTotal = (29.99 * 2) + (15.50 * 1);
    $response->assertJsonPath('total', $expectedTotal);
})->group('tddraft', 'feature', 'tdd-20250718142534-Mno345');
```

### 📋 Documentation and Metadata

#### Rich Test Headers
```php
<?php

declare(strict_types=1);

/**
 * TDDraft Test: User can complete checkout with multiple payment methods
 * 
 * Reference: tdd-20250718142535-Pqr678
 * Type: feature
 * Created: 2025-07-18 14:25:35
 * Domain: Ecommerce/Checkout
 * Dependencies: Stripe API, PayPal SDK
 * Estimated Effort: 4 hours
 */

it('processes checkout with credit card payment successfully', function (): void {
    // Comprehensive test implementation
})->group('tddraft', 'feature', 'ecommerce', 'payment', 'tdd-20250718142535-Pqr678');
```

#### Strategic Grouping
```php
// Use multiple groups for flexible filtering
it('user can update profile information', function (): void {
    // Test implementation
})
->group('tddraft', 'feature', 'user-management', 'profile', 'tdd-20250718142536-Stu901')
->todo('Implement profile update validation and avatar upload');
```

---

## 🔄 Advanced TDD Workflow Patterns

### 📈 Sprint-Based TDD Workflow

#### Sprint Planning Integration
```bash
# Week 1: Create draft tests for sprint features
php artisan tdd:make "User can create project" --path=ProjectManagement
php artisan tdd:make "User can invite team members" --path=ProjectManagement
php artisan tdd:make "User can assign tasks" --path=ProjectManagement

# Week 2: Implement features using TDD cycle
./vendor/bin/pest tests/TDDraft/ProjectManagement  # tdd:test has no --path option; status is not recorded
# Repeat RED-GREEN-REFACTOR for each feature

# Week 3: Review and promote completed features
php artisan tdd:list --path=ProjectManagement --details
php artisan tdd:promote tdd-20250718142537-Vwx234 --target=Feature
```

#### Feature Branch Workflow
```bash
# Create feature branch with draft tests
git checkout -b feature/user-notifications
php artisan tdd:make "User receives email notifications" --path=Notifications
php artisan tdd:make "User can configure notification preferences" --path=Notifications

# Develop using TDD
./vendor/bin/pest tests/TDDraft/Notifications  # tdd:test has no --path option; status is not recorded

# Before merging: promote stable tests
php artisan tdd:list --path=Notifications --status=passed
php artisan tdd:promote tdd-20250718142538-Yza567 --target=Feature

# Merge with promoted tests in main test suite
git add tests/Feature/NotificationPreferencesTest.php
git commit -m "Add user notification preferences feature

Promoted from TDDraft reference: tdd-20250718142538-Yza567
All tests passing and feature complete."
```

### 🧪 Complex Feature Development

#### Multi-Layer TDD Approach
```bash
# Step 1: Domain model tests (Unit)
php artisan tdd:make "Order calculates total correctly" --type=unit --path=Models
php artisan tdd:make "Order applies discount codes" --type=unit --path=Models

# Step 2: Service layer tests (Unit)
php artisan tdd:make "OrderService processes payments" --type=unit --path=Services
php artisan tdd:make "OrderService sends confirmations" --type=unit --path=Services

# Step 3: Controller tests (Feature)
php artisan tdd:make "User can submit order via API" --path=Api/Orders
php artisan tdd:make "User receives order confirmation" --path=Api/Orders

# Step 4: Integration tests (Feature)
php artisan tdd:make "End-to-end order processing flow" --path=Integration
```

#### API Development TDD
```php
it('creates order via API with proper validation and response', function (): void {
    $user = User::factory()->create();
    $product = Product::factory()->create(['price' => 99.99, 'stock' => 10]);
    
    $response = $this->actingAs($user)
        ->postJson('/api/orders', [
            'items' => [
                [
                    'product_id' => $product->id,
                    'quantity' => 2,
                    'price' => 99.99
                ]
            ],
            'shipping_address' => [
                'street' => '123 Main St',
                'city' => 'Anytown',
                'postal_code' => '12345',
                'country' => 'US'
            ],
            'payment_method' => 'credit_card',
            'payment_token' => 'stripe_token_123'
        ]);

    $response->assertStatus(201);
    $response->assertJsonStructure([
        'order' => [
            'id',
            'total',
            'status',
            'items' => [
                '*' => ['product_id', 'quantity', 'price']
            ]
        ]
    ]);
    
    $this->assertDatabaseHas('orders', [
        'user_id' => $user->id,
        'total' => 199.98,
        'status' => 'pending'
    ]);
})->group('tddraft', 'feature', 'api', 'orders', 'tdd-20250718142539-Bcd890');
```

---

## 📊 Test Management Excellence

### 🔄 Regular Cleanup Practices

#### Weekly Cleanup Routine
```bash
#!/bin/bash
# scripts/weekly-tdd-cleanup.sh

echo "🧹 Weekly TDDraft Cleanup"
echo "========================"

# Review test counts
echo "📊 Current draft test count:"
find tests/TDDraft -name "*.php" | wc -l

# Show tests by status
echo "📋 Tests by status:"
php artisan tdd:list --json | jq -r '.tests | group_by(.status)[] | "\(.[0].status): \(length)"'

# Find old tests (>30 days)
echo "⏰ Tests older than 30 days:"
find tests/TDDraft -name "*.php" -mtime +30 -exec basename {} \;

# Identify promotion candidates
echo "🚀 Promotion candidates (stable passing tests):"
php artisan tdd:list --details | awk '/Passed.*0 changes/ {print $2}'

echo "✨ Cleanup complete!"
```

#### Automated Test Promotion
```bash
#!/bin/bash
# scripts/auto-promote-stable-tests.sh

# Find tests that have been passing for >7 days without changes
STABLE_TESTS=$(php artisan tdd:list --details | 
    awk '/Passed/ && /0 changes/ {print $2}' |
    head -5)  # Limit to 5 tests per run

for ref in $STABLE_TESTS; do
    echo "🚀 Promoting stable test: $ref"
    php artisan tdd:promote "$ref" --force
done
```

### 🎯 Promotion Strategy Excellence

#### Promotion Readiness Checklist
Before promoting any test, ensure:

- [ ] ✅ Test passes consistently (no flaky behavior)
- [ ] ✅ Feature implementation is complete
- [ ] ✅ Test covers main path and edge cases
- [ ] ✅ No TODO/FIXME comments remain
- [ ] ✅ Code review completed
- [ ] ✅ Performance acceptable (<1s unit, <5s feature)
- [ ] ✅ Documentation updated
- [ ] ✅ Dependencies clearly identified

#### Batch Promotion Workflow
```bash
# 1. Review promotion candidates
php artisan tdd:list --status=passed --json | jq -r '.tests[].reference' > promotion-candidates.txt

# 2. Test each candidate individually
while read -r ref; do
    echo "Testing $ref..."
    php artisan tdd:test --filter="$ref"
done < promotion-candidates.txt

# 3. Promote in logical groups
php artisan tdd:promote tdd-20250718142540-Efg123 --new-file=UserAuthenticationFlow
php artisan tdd:promote tdd-20250718142541-Hij456 --file=UserAuthenticationFlow.php

# 4. Verify promotions
pest tests/Feature/UserAuthenticationFlow.php
```

---

## 🚨 Troubleshooting and Recovery

### 🔍 Common Issues and Solutions

#### Status File Corruption
```bash
# Backup and reset status file
cp tests/TDDraft/.status.json tests/TDDraft/.status.json.backup
rm tests/TDDraft/.status.json
php artisan tdd:test  # Regenerates with current status
```

#### Test Reference Conflicts
```bash
# Find duplicate references (shouldn't happen with tdd:make)
grep -r "tdd-20250718142542-Klm789" tests/

# Fix manually if found
sed -i 's/tdd-20250718142542-Klm789/tdd-20250718142542-Klm790/g' problematic-file.php
```

#### Large Draft Test Accumulation
```bash
# Archive old drafts instead of deleting
mkdir -p archive/tddraft/$(date +%Y%m)
mv tests/TDDraft/*OldFeature* archive/tddraft/$(date +%Y%m)/

# Reset status tracking for archived tests
jq 'del(.["tdd-20250718142543-Nop012"])' tests/TDDraft/.status.json > tmp.json
mv tmp.json tests/TDDraft/.status.json
```

### 📈 Performance Optimization

#### Large Test Suite Management
```bash
# Run tests in parallel for performance
php artisan tdd:test --parallel

# Use focused filtering for development
php artisan tdd:test --filter="current-feature"

# Split large test files into focused tests
php artisan tdd:make "User can login with email" --path=Auth/Login
php artisan tdd:make "User can login with username" --path=Auth/Login
# Instead of one large "User authentication" test
```

---

## 🎯 Team Collaboration Excellence

### 👥 Shared TDD Practices

#### Code Review Integration
```bash
# Include TDDraft references in PR descriptions
git log --oneline | grep "tdd-"

# PR Template:
# ## TDDraft References
# - tdd-20250718142544-Qrs345: User authentication flow
# - tdd-20250718142545-Tuv678: Password reset functionality
# 
# ## Promotion Status
# - ✅ tdd-20250718142544-Qrs345: Promoted to tests/Feature/Auth/
# - 🔄 tdd-20250718142545-Tuv678: Still in draft (pending email service)
```

#### Team Status Reviews
```bash
# Daily standup TDD status: drafts created today
php artisan tdd:list --reference="tdd-$(date +%Y%m%d)" --details

# Sprint retrospective TDD metrics
echo "TDD Metrics for Sprint:"
echo "======================"
echo "Total drafts created: $(grep -c "Created: $(date +%Y-%m)" tests/TDDraft/*.php)"
echo "Tests promoted: $(git log --grep="Promoted from TDDraft" --oneline | wc -l)"
echo "Current draft count: $(find tests/TDDraft -name "*.php" | wc -l)"
```

---

**🎉 Mastering these best practices will transform your team's Test-Driven Development workflow with Laravel TDDraft!**

---

[🏠 Home](Home) | [📖 Installation](Installation) | [🔧 Commands](Commands) | [🎓 Usage Guide](Usage-Guide)

Made with ❤️ for the Laravel TDD community
