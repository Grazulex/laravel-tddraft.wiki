# ⚡ Advanced Usage Examples

This guide demonstrates advanced patterns, enterprise-level strategies, and complex workflows for experienced developers using Laravel TDDraft in sophisticated applications.

## 🚀 Advanced Five-Command Mastery

For experienced developers ready to leverage the full power of Laravel TDDraft's **five-command workflow** in complex scenarios.

---

## 🏗️ Enterprise Test Organization

### 🎯 Domain-Driven Test Structure

```bash
# Organize by business domains
php artisan tdd:make "User can complete checkout workflow" --path=Ecommerce/Checkout
php artisan tdd:make "Admin can process bulk refunds" --path=Admin/Finance  
php artisan tdd:make "Customer can track order status" --path=Customer/Orders

# Service layer organization
php artisan tdd:make "Payment service validates cards" --type=unit --path=Services/Payment
php artisan tdd:make "Notification service sends emails" --type=unit --path=Services/Notification
php artisan tdd:make "Analytics service tracks events" --type=unit --path=Services/Analytics
```

### 📊 Complex Directory Structure

```
tests/TDDraft/
├── Core/                           # Core business logic
│   ├── User/
│   │   ├── RegistrationWorkflowTest.php
│   │   ├── ProfileManagementTest.php
│   │   └── PermissionsTest.php
│   ├── Product/
│   │   ├── CatalogManagementTest.php
│   │   ├── InventoryTrackingTest.php
│   │   └── PricingLogicTest.php
│   └── Order/
│       ├── CheckoutProcessTest.php
│       ├── PaymentProcessingTest.php
│       └── FulfillmentTest.php
├── Integration/                    # Third-party integrations
│   ├── Payment/
│   │   ├── StripeIntegrationTest.php
│   │   ├── PayPalIntegrationTest.php
│   │   └── BankTransferTest.php
│   ├── Shipping/
│   │   ├── FedExApiTest.php
│   │   └── UPSApiTest.php
│   └── Marketing/
│       ├── MailchimpTest.php
│       └── GoogleAnalyticsTest.php
├── Performance/                    # Performance testing
│   ├── Database/
│   │   ├── QueryOptimizationTest.php
│   │   └── IndexPerformanceTest.php
│   ├── API/
│   │   ├── ResponseTimeTest.php
│   │   └── ThroughputTest.php
│   └── Frontend/
│       └── LoadTimeTest.php
├── Security/                       # Security testing
│   ├── AuthenticationTest.php
│   ├── AuthorizationTest.php
│   ├── InputValidationTest.php
│   └── SqlInjectionTest.php
└── E2E/                           # End-to-end scenarios
    ├── UserJourneyTest.php
    ├── CheckoutFlowTest.php
    └── AdminWorkflowTest.php
```

---

## 🧪 Advanced Test Creation Patterns

### 🔬 Complex End-to-End Tests

```bash
# Create comprehensive E2E test
php artisan tdd:make "Complete customer order journey" --path=E2E/Customer
```

Generated test with advanced patterns:

```php
<?php

declare(strict_types=1);

/**
 * TDDraft Test: Complete customer order journey
 * 
 * Reference: tdd-20250718151230-E2e987
 * Type: feature
 * Created: 2025-07-18 15:12:30
 * Domain: E2E Customer Experience
 * Estimated Duration: 15-30 seconds
 * Dependencies: Stripe, Email, Database
 */

use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Mail;
use Illuminate\Support\Facades\Event;
use App\Models\{User, Product, Order, Payment};
use App\Events\{OrderPlaced, PaymentProcessed};
use App\Mail\{OrderConfirmation, ShippingNotification};

uses(RefreshDatabase::class);

it('completes customer order journey successfully', function (): void {
    // Arrange: Complex test setup
    Mail::fake();
    Event::fake([OrderPlaced::class, PaymentProcessed::class]);
    
    $customer = User::factory()
        ->hasProfile()
        ->hasShippingAddress()
        ->create(['email' => 'customer@example.com']);
    
    $products = Product::factory()
        ->count(3)
        ->sequence(
            ['name' => 'Widget A', 'price' => 29.99, 'stock' => 100],
            ['name' => 'Widget B', 'price' => 49.99, 'stock' => 50],
            ['name' => 'Widget C', 'price' => 19.99, 'stock' => 200]
        )
        ->create();

    // Act: Multi-step workflow simulation
    $this->actingAs($customer);
    
    // Step 1: Add items to cart
    $cartResponse = $this->postJson('/api/cart/add', [
        'items' => [
            ['product_id' => $products[0]->id, 'quantity' => 2],
            ['product_id' => $products[1]->id, 'quantity' => 1],
        ]
    ]);
    
    // Step 2: Apply discount code
    $discountResponse = $this->postJson('/api/cart/discount', [
        'code' => 'SAVE10'
    ]);
    
    // Step 3: Proceed to checkout
    $checkoutResponse = $this->postJson('/api/checkout', [
        'shipping_address_id' => $customer->shippingAddresses->first()->id,
        'payment_method' => 'stripe',
        'payment_token' => 'tok_visa', // Stripe test token
    ]);

    // Assert: Comprehensive verification
    $checkoutResponse->assertStatus(201);
    
    $order = Order::where('user_id', $customer->id)->latest()->first();
    
    // Verify order details
    expect($order)->not->toBeNull();
    expect($order->total)->toBe(98.97); // With discount applied
    expect($order->status)->toBe('pending');
    expect($order->items)->toHaveCount(2);
    
    // Verify inventory updates
    expect($products[0]->fresh()->stock)->toBe(98);
    expect($products[1]->fresh()->stock)->toBe(49);
    
    // Verify events were dispatched
    Event::assertDispatched(OrderPlaced::class);
    Event::assertDispatched(PaymentProcessed::class);
    
    // Verify emails were queued
    Mail::assertSent(OrderConfirmation::class);
    
    // Verify payment record
    $payment = Payment::where('order_id', $order->id)->first();
    expect($payment)->not->toBeNull();
    expect($payment->status)->toBe('completed');
})
->group('tddraft', 'feature', 'tdd-20250718151230-E2e987', 'e2e', 'customer-journey')
->todo('Implement complete customer order processing workflow');
```

### 🔧 Advanced Service Layer Tests

```bash
# Complex service integration test
php artisan tdd:make "Payment service handles multiple providers" --type=unit --path=Services/Payment
```

```php
it('payment service handles multiple providers with fallback', function (): void {
    // Mock multiple payment providers
    $stripeProvider = Mockery::mock(StripePaymentProvider::class);
    $paypalProvider = Mockery::mock(PayPalPaymentProvider::class);
    
    $paymentService = new PaymentService([
        'primary' => $stripeProvider,
        'fallback' => $paypalProvider,
    ]);
    
    // Test primary provider failure with fallback success
    $stripeProvider->shouldReceive('charge')
        ->once()
        ->andThrow(new PaymentProviderException('Service unavailable'));
    
    $paypalProvider->shouldReceive('charge')
        ->once()
        ->with(1999, 'usd', 'tok_test')
        ->andReturn(new PaymentResult('txn_123', 'completed'));
    
    $result = $paymentService->processPayment(1999, 'usd', 'tok_test');
    
    expect($result->isSuccessful())->toBeTrue();
    expect($result->getTransactionId())->toBe('txn_123');
    expect($result->getProvider())->toBe('paypal');
})
->group('tddraft', 'unit', 'tdd-20250718151231-Srv456', 'payment-service', 'fallback');
```

---

## 📋 Advanced Test Management (`tdd:list`)

### 🔍 Sophisticated Filtering and Analysis

```bash
# Advanced filtering combinations
php artisan tdd:list --type=feature --path=E2E
php artisan tdd:list --type=unit --path=Services

# Status-based analysis (comma separated, case-insensitive)
php artisan tdd:list --status=failed,error --details
php artisan tdd:list --type=feature --status=passed
php artisan tdd:list --status=unknown   # drafts never run

# Reference-based lookup (partial match)
php artisan tdd:list --reference=tdd-20250727 --details   # drafts created on 2025-07-27

# Domain-specific reviews
php artisan tdd:list --path=Core/Order --details
php artisan tdd:list --path=Integration/Payment
```

### 📊 Test Portfolio Analytics

```bash
#!/bin/bash
# scripts/tdd-analytics.sh

echo "📊 TDD Portfolio Analytics"
echo "=========================="

echo "📈 Test Distribution:"
echo "Feature tests: $(php artisan tdd:list --type=feature --json | jq '.total')"
echo "Unit tests: $(php artisan tdd:list --type=unit --json | jq '.total')"

echo "📍 Domain Coverage:"
for domain in Core Integration Performance Security E2E; do
    count=$(php artisan tdd:list --path=$domain --json | jq '.total')
    echo "$domain: $count tests"
done

echo "🎯 Status Summary:"
php artisan tdd:list --json | jq -r '.tests | group_by(.status)[] | "\(.[0].status): \(length)"'

echo "🔄 Promotion Candidates:"
php artisan tdd:list --status=passed --json | jq '.total'

echo "⚠️  Tests Needing Attention:"
php artisan tdd:list --status=failed,error --json | jq '.total'
```

> `--json` prints a single JSON document with stable keys (`total`, `filters`, `tests`), so scripts no longer depend on the table layout. See [Commands › JSON Output](Commands#-json-output).

---

## 🚀 Enterprise Promotion Strategies (`tdd:promote`)

### 🎯 Systematic Batch Promotion

```bash
#!/bin/bash
# scripts/batch-promote.sh

echo "🚀 Starting batch promotion process..."

# Find passing tests (reference and type), limited to 10 per batch
STABLE_TESTS=$(php artisan tdd:list --status=passed --json | 
    jq -r '.tests[:10][] | "\(.reference) \(.type)"')

echo "$STABLE_TESTS" | while read -r ref type; do
    [[ -z "$ref" ]] && continue
    echo "📋 Reviewing test: $ref ($type)"
    
    # Show test metadata
    php artisan tdd:list --reference="$ref" --details
    
    # Promote with organized structure
    if [[ $type == "feature" ]]; then
        echo "🎯 Promoting feature test: $ref"
        php artisan tdd:promote "$ref" --target=Feature
    elif [[ $type == "unit" ]]; then
        echo "🔧 Promoting unit test: $ref"
        php artisan tdd:promote "$ref" --target=Unit
    fi
    
    echo "✅ Promoted: $ref"
    echo "---"
done

echo "🎉 Batch promotion complete!"
```

### 🏗️ Domain-Specific Promotion

```bash
# Promote by business domain
php artisan tdd:list --path=Core/User --status=passed --json | jq -r '.tests[].reference' | while read -r ref; do
    php artisan tdd:promote "$ref" --target=Feature --new-file=User/$(date +%Y%m%d)UserFeatures
done

# Promote service layer tests
php artisan tdd:list --path=Services --type=unit --status=passed --json | jq -r '.tests[].reference' | while read -r ref; do
    php artisan tdd:promote "$ref" --target=Unit --keep-draft  # Keep for audit
done
```

### 🔄 Continuous Integration Promotion

```bash
#!/bin/bash
# ci/promote-stable-tests.sh

# CI-friendly promotion script
if [ "$CI" = "true" ]; then
    echo "🤖 CI: Promoting stable tests automatically"
    
    # Only promote tests stable for >3 days
    STABLE_REFS=$(jq -r '
        to_entries[] | 
        select(.value.status == "passed" and 
               (.value.history | length) == 0 and
               (now - (.value.updated_at | fromdateiso8601)) > 259200) | 
        .key
    ' tests/TDDraft/.status.json)
    
    for ref in $STABLE_REFS; do
        echo "🚀 Auto-promoting stable test: $ref"
        php artisan tdd:promote "$ref" --force
    done
else
    echo "⚠️  Manual promotion required (not in CI environment)"
fi
```

---

## 🔄 Advanced Testing Workflows

### 🎯 Performance Testing Integration

```bash
# Create performance benchmarks
php artisan tdd:make "API responds within 100ms" --path=Performance/API
php artisan tdd:make "Database query under 50ms" --path=Performance/Database
php artisan tdd:make "Page loads under 2 seconds" --path=Performance/Frontend
```

Performance test example:

```php
it('API endpoint responds within performance threshold', function (): void {
    $user = User::factory()->create();
    
    $startTime = microtime(true);
    
    $response = $this->actingAs($user)
        ->getJson('/api/dashboard/stats');
    
    $executionTime = (microtime(true) - $startTime) * 1000; // Convert to milliseconds
    
    $response->assertStatus(200);
    expect($executionTime)->toBeLessThan(100, 
        "API response time was {$executionTime}ms, expected <100ms"
    );
})
->group('tddraft', 'feature', 'tdd-20250718151232-Perf789', 'performance', 'api');
```

### 🔒 Security Testing Patterns

```bash
# Security-focused tests
php artisan tdd:make "API prevents SQL injection" --path=Security
php artisan tdd:make "Authentication blocks brute force" --path=Security
php artisan tdd:make "Authorization enforces permissions" --path=Security
```

Security test example:

```php
it('prevents SQL injection in search endpoint', function (): void {
    $maliciousInput = "'; DROP TABLE users; --";
    
    $response = $this->getJson("/api/search?q=" . urlencode($maliciousInput));
    
    // Should handle malicious input safely
    $response->assertStatus(200);
    
    // Verify database integrity
    expect(User::count())->toBeGreaterThan(0);
    
    // Verify no SQL errors in logs
    $this->assertDatabaseMissing('logs', [
        'level' => 'error',
        'message' => 'SQLSTATE'
    ]);
})
->group('tddraft', 'feature', 'tdd-20250718151233-Sec012', 'security', 'sql-injection');
```

---

## 📊 Advanced Status Tracking Usage

### 🔍 Status Analytics and Reporting

```bash
#!/bin/bash
# scripts/tdd-status-report.sh

echo "📊 Advanced TDD Status Report"
echo "============================="

# Test stability analysis
echo "🎯 Test Stability Analysis:"
jq -r '
    to_entries[] | 
    select(.value.history | length > 5) |
    "\(.key): \(.value.status) (\(.value.history | length) changes)"
' tests/TDDraft/.status.json | head -10

# Success rate calculation
echo "📈 Success Rate Trends:"
jq -r '
    [to_entries[].value | select(.status == "passed")] | length as $passed |
    [to_entries[]] | length as $total |
    "Passing tests: \($passed)/\($total) (\(($passed / $total * 100) | round)%)"
' tests/TDDraft/.status.json

# Promotion readiness score
echo "🚀 Promotion Readiness:"
jq -r '
    [to_entries[] | select(.value.status == "passed" and (.value.history | length) < 2)] | length as $ready |
    "Ready for promotion: \($ready) tests"
' tests/TDDraft/.status.json
```

### 📈 Historical Trend Analysis

There is no built-in trend command: build the report from `tdd:list --json`, `tdd:stats` and `tdd:history`.

```bash
#!/bin/bash
# scripts/tdd-trends.sh: drafts created in the last 30 days
since=$(date -d '30 days ago' '+%Y-%m-%d %H:%M:%S')

php artisan tdd:list --json | jq -r --arg since "$since" '
    [.tests[] | select(.created >= $since)] as $recent
    | ($recent | length) as $total
    | ([$recent[] | select(.status == "passed")] | length) as $passed
    | "📈 TDD Trends (drafts created since \($since))",
      "Tests created: \($total)",
      "Passing: \($passed)/\($total)",
      "Most active domains: " + (
          [$recent[] | .path | split("/") | if length > 1 then .[0] else "(root)" end]
          | group_by(.) | map("\(.[0]) (\(length))") | join(", ")
      )
'

# Red to green cycles and overall counts
php artisan tdd:stats

# Status timeline of a single draft
php artisan tdd:history tdd-20250718142530-Abc123
```

---

## 🤖 Automation and CI/CD Integration

### 🔄 GitHub Actions Integration

```yaml
# .github/workflows/tdd-promotion.yml
name: TDD Auto-Promotion

on:
  schedule:
    - cron: '0 2 * * 1'  # Weekly on Monday 2 AM
  workflow_dispatch:      # Manual trigger

jobs:
  promote-stable-tests:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: 8.3
          
      - name: Install dependencies
        run: composer install --no-dev --optimize-autoloader
        
      - name: Promote stable tests
        run: |
          # Find tests passing for >7 days
          php artisan tdd:list --status=passed --json | 
            jq -r '.tests[] | select(.status_updated_at != null) | select((now - (.status_updated_at[0:19] + "Z" | fromdateiso8601)) > 7 * 86400) | .reference' | 
            head -5 |
            xargs -I {} php artisan tdd:promote {}
            
      - name: Create PR with promoted tests
        uses: peter-evans/create-pull-request@v5
        with:
          title: 'Auto-promote stable TDD tests'
          body: 'Automatically promoted stable tests that have been passing for >7 days'
          branch: tdd-auto-promotion
```

### 🎯 Custom Automation Scripts

```bash
#!/bin/bash
# scripts/smart-promotion.sh

echo "🧠 Smart TDD Promotion Analysis"

# Analyze test patterns for promotion readiness
for ref in $(php artisan tdd:list --status=passed --json | jq -r '.tests[].reference'); do
    # Get test history
    history=$(jq -r ".\"$ref\".history | length" tests/TDDraft/.status.json)
    age_days=$(jq -r "
        (.\"$ref\".updated_at | fromdateiso8601) as \$updated |
        (now - \$updated) / 86400 | floor
    " tests/TDDraft/.status.json)
    
    # Promotion criteria
    if [[ $history -eq 0 && $age_days -gt 3 ]]; then
        echo "✅ High confidence promotion: $ref (stable $age_days days)"
        php artisan tdd:promote "$ref" --force
    elif [[ $history -le 2 && $age_days -gt 7 ]]; then
        echo "🎯 Medium confidence promotion: $ref ($history changes, $age_days days)"
        php artisan tdd:promote "$ref" --keep-draft
    else
        echo "⏳ Needs more time: $ref ($history changes, $age_days days)"
    fi
done
```

---

## 🎓 Advanced Team Workflows

### 👥 Multi-Team Coordination

```bash
# Team-specific test creation
php artisan tdd:make "Frontend team: Component testing" --path=Frontend/Components
php artisan tdd:make "Backend team: API optimization" --path=Backend/Performance  
php artisan tdd:make "DevOps team: Deployment validation" --path=DevOps/Deploy

# Cross-team integration tests
php artisan tdd:make "Frontend-Backend integration" --path=Integration/Teams
```

### 📋 Code Review Integration

```bash
#!/bin/bash
# scripts/pr-tdd-status.sh

echo "📋 TDD Status for PR Review"
echo "=========================="

# Get tests modified in current branch
MODIFIED_TESTS=$(git diff main --name-only | grep "tests/TDDraft")

if [[ -n "$MODIFIED_TESTS" ]]; then
    echo "🧪 Modified TDD tests:"
    echo "$MODIFIED_TESTS"
    
    echo "📊 Test status summary:"
    for test in $MODIFIED_TESTS; do
        ref=$(grep -o "tdd-[0-9]\{14\}-[A-Za-z0-9]\{6\}" "$test")
        if [[ -n "$ref" ]]; then
            status=$(jq -r ".\"$ref\".status // \"unknown\"" tests/TDDraft/.status.json)
            echo "$ref: $status"
        fi
    done
else
    echo "ℹ️  No TDD tests modified in this PR"
fi
```

---

## 🎯 Next Steps for Advanced Users

After mastering advanced patterns:

1. 🏗️ **Custom Commands**: Create project-specific TDD commands
2. 🔌 **IDE Integration**: Set up editor shortcuts and snippets
3. 📊 **Metrics Dashboard**: Build custom analytics for TDD metrics
4. 🤖 **AI Integration**: Use LLMs to suggest test scenarios
5. 🌐 **Team Templates**: Create standardized test templates

---

**🚀 These advanced patterns will help you scale Test-Driven Development across complex, enterprise-level Laravel applications with Laravel TDDraft's powerful five-command workflow!**

---

[🏠 Home](Home) | [💡 Examples](Examples) | [🎯 Basic Usage](Basic-Usage) | [🔧 Commands](Commands)

Made with ❤️ for the Laravel TDD community
