# 🎯 Basic Usage Examples

This guide demonstrates the complete Laravel TDDraft workflow with practical, step-by-step examples perfect for developers new to Test-Driven Development or Laravel TDDraft.

## 📚 Complete Five-Command Workflow

Laravel TDDraft provides **five essential commands** that work together for a complete TDD experience:

```bash
tdd:init    # 🏗️  Setup environment
tdd:make    # 🧪  Create draft tests  
tdd:test    # 🔄  Run and iterate
tdd:list    # 📋  Manage tests
tdd:promote # 🚀  Graduate to CI
```

---

## 🏗️ Step 1: Installation and Setup

### Package Installation

```bash
# Install Laravel TDDraft
composer require --dev grazulex/laravel-tddraft

# Install Pest 3 (required)
composer require pestphp/pest "^3.8" --dev
php artisan pest:install
```

### Environment Setup

```bash
# Publish configuration
php artisan vendor:publish --tag=tddraft-config

# Initialize TDDraft environment
php artisan tdd:init
```

### What Gets Created

After running `tdd:init`, you'll have:

```
tests/
├── TDDraft/
│   ├── .gitkeep
│   ├── .status.json (created after first test run)
│   └── ExampleDraftTest.php (optional)
├── Pest.php (modified to exclude TDDraft)
└── ...

config/
└── tddraft.php (with status tracking configuration)

phpunit.xml (modified to include TDDraft testsuite)
```

---

## 🧪 Step 2: Creating Draft Tests (`tdd:make`)

### Basic Test Creation

```bash
# Create a feature test
php artisan tdd:make "User can register"

# Create a unit test
php artisan tdd:make "Password validation" --type=unit

# Create organized test
php artisan tdd:make "API authentication" --path=Auth/Api
```

### Generated Test Structure

The `tdd:make` command creates tests with this structure:

```php
<?php

declare(strict_types=1);

/**
 * TDDraft Test: User can register
 * 
 * Reference: tdd-20250718142530-Abc123
 * Type: feature
 * Created: 2025-07-18 14:25:30
 */

it('user can register', function (): void {
    // TODO: Implement your test scenario here
    $this->fail('Not implemented yet: user can register');
})
->group('tddraft', 'feature', 'tdd-20250718142530-Abc123');
```

The generated test is **red by default**: it fails until you replace the `$this->fail(...)` placeholder with your scenario, for example:

```php
it('user can register', function (): void {
    $response = $this->post('/register', [
        'name' => 'John Doe',
        'email' => 'john@example.com',
        'password' => 'password',
        'password_confirmation' => 'password',
    ]);

    $response->assertStatus(201);
    $this->assertDatabaseHas('users', [
        'email' => 'john@example.com',
    ]);
})
->group('tddraft', 'feature', 'tdd-20250718142530-Abc123');
```

### Key Features

- **🔴 Red by Default**: The placeholder fails and the `red` status is recorded on creation
- **🔖 Unique Reference**: Each test gets a unique tracking ID
- **🏷️ Type Tags**: Automatic grouping by feature/unit type
- **📅 Timestamps**: Creation date for audit trails
- **📝 TODO Markers**: Clear indicators of work needed

---

## 🔄 Step 3: Running Tests (`tdd:test`)

### Basic Test Execution

```bash
# Run all draft tests
php artisan tdd:test

# Run with filtering
php artisan tdd:test --filter="registration"

# Run with coverage
php artisan tdd:test --coverage

# Run with options
php artisan tdd:test --parallel --stop-on-failure
```

### Status Tracking Features

Laravel TDDraft automatically tracks test execution:

```bash
🧪 Running TDDraft tests...

📋 Found TDDraft tests:
  🔖 tdd-20250718142530-Abc123 - User can register
  🔖 tdd-20250718141045-Def456 - Password validation

   PASS  Tests\TDDraft\UserCanRegisterTest
  ✓ user can register

   FAIL  Tests\TDDraft\PasswordValidationTest  
  ⨯ password must be at least 8 characters

Tests:  1 passed, 1 failed
Time:   0.15s

⚠️  Some tests failed (normal during TDD red phase)
📊 Status updated in tests/TDDraft/.status.json
```

### Status File Example

```json
{
  "tdd-20250718142530-Abc123": {
    "status": "passed",
    "updated_at": "2025-07-18T14:30:45+00:00",
    "history": [
      {
        "status": "red",
        "timestamp": "2025-07-18T14:25:30+00:00"
      },
      {
        "status": "failed",
        "timestamp": "2025-07-18T14:27:10+00:00"
      }
    ]
  }
}
```

---

## 📋 Step 4: Managing Tests (`tdd:list`)

### Basic Listing

```bash
# List all draft tests
php artisan tdd:list

# Show detailed information
php artisan tdd:list --details

# Filter by type or path
php artisan tdd:list --type=feature
php artisan tdd:list --path=Auth

# Filter by status (comma separated) or by reference (partial match)
php artisan tdd:list --status=failed,error
php artisan tdd:list --reference=tdd-20250718

# Machine-readable output for scripts
php artisan tdd:list --status=passed --json
```

### Example Output

```
📋 TDDraft Tests List

┌──────────────────────────┬─────────────────────────┬─────────┬─────────────┬─────────────────────────┐
│ Reference                │ Name                    │ Type    │ Status      │ File                    │
├──────────────────────────┼─────────────────────────┼─────────┼─────────────┼─────────────────────────┤
│ tdd-20250718142530-Abc123│ User can register       │ feature │ ✅ Passed   │ UserCanRegisterTest.php │
│ tdd-20250718141045-Def456│ Password validation     │ unit    │ ❌ Failed   │ PasswordValidationTest  │
│ tdd-20250718140012-Ghi789│ API authentication      │ feature │ ❓ Unknown  │ Auth/ApiAuthTest.php    │
└──────────────────────────┴─────────────────────────┴─────────┴─────────────┴─────────────────────────┘

📊 Total: 3 draft test(s)

💡 Tips:
  • Run specific: php artisan tdd:test --filter="<reference>"
  • Promote: php artisan tdd:promote <reference>
```

---

## 🚀 Step 5: Promoting Tests (`tdd:promote`)

### Basic Promotion

```bash
# Auto-promote (detects target based on test type)
php artisan tdd:promote tdd-20250718142530-Abc123

# Promote to specific directory
php artisan tdd:promote tdd-20250718142530-Abc123 --target=Feature

# Create with custom filename
php artisan tdd:promote tdd-20250718142530-Abc123 --new-file=UserRegistrationFlow

# Run the promoted test in its target suite after promotion
php artisan tdd:promote tdd-20250718142530-Abc123 --run
```

> **Promotion guard:** only tests whose last status recorded by `tdd:test` is `passed` can be promoted. Run `php artisan tdd:test --filter=<reference>` first, or pass `--force` to promote anyway.

### Promotion Process

**Before promotion (draft):**
```php
/**
 * TDDraft Test: User can register
 * Reference: tdd-20250718142530-Abc123
 * Type: feature
 * Created: 2025-07-18 14:25:30
 */

it('user can register', function (): void {
    // Test implementation
})
->group('tddraft', 'feature', 'tdd-20250718142530-Abc123')
->todo('Implement the test scenario');
```

**After promotion (CI suite):**
```php
it('user can register', function (): void {
    // Test implementation  
})
->group('feature', 'tdd-20250718142530-Abc123'); // Reference preserved
```

---

## 🔄 Complete TDD Workflow Example

### User Registration Feature

Let's walk through developing a complete user registration feature:

#### 1. Initialize Environment
```bash
php artisan tdd:init
```

#### 2. Create Draft Tests
```bash
php artisan tdd:make "User can register with valid data"
php artisan tdd:make "Registration validates email format" --type=unit
php artisan tdd:make "User receives welcome email after registration"
```

#### 3. TDD Red-Green-Refactor Cycle

**RED Phase (Test First):**
```bash
php artisan tdd:test --filter="register"
# ❌ Tests fail (expected - no implementation yet)
```

**GREEN Phase (Minimal Implementation):**
```bash
# Create registration route
Route::post('/register', [AuthController::class, 'register']);

# Create controller method
class AuthController extends Controller
{
    public function register(Request $request)
    {
        // Minimal implementation to make test pass
        $user = User::create([
            'name' => $request->name,
            'email' => $request->email,
            'password' => Hash::make($request->password),
        ]);
        
        return response()->json($user, 201);
    }
}

php artisan tdd:test --filter="register"
# ✅ Basic test passes
```

**REFACTOR Phase (Improve Code):**
```bash
# Add validation, improve structure, etc.
class AuthController extends Controller
{
    public function register(RegisterRequest $request)
    {
        $user = $this->userService->createUser($request->validated());
        
        event(new UserRegistered($user));
        
        return new UserResource($user);
    }
}

php artisan tdd:test --filter="register"
# ✅ Tests still pass after refactoring
```

#### 4. Review Progress
```bash
php artisan tdd:list --details
```

#### 5. Promote Completed Tests
```bash
# Find tests ready for promotion
php artisan tdd:list --status=passed

# Promote stable tests
php artisan tdd:promote tdd-20250718142530-Abc123 --target=Feature
php artisan tdd:promote tdd-20250718142531-Def456 --target=Unit

# Verify in main test suite
pest tests/Feature/ tests/Unit/
```

---

## 🎯 Real-World Examples

### 📝 Blog Post Management

```bash
# 1. Create comprehensive test suite
php artisan tdd:make "User can create blog post" --path=Blog
php artisan tdd:make "Blog post validates required fields" --type=unit --path=Blog
php artisan tdd:make "Published posts appear on homepage" --path=Blog
php artisan tdd:make "User can edit their own posts" --path=Blog

# 2. Develop using TDD cycle
./vendor/bin/pest tests/TDDraft/Blog  # tdd:test has no --path option; status is not recorded
# Implement each feature incrementally

# 3. Review and organize
php artisan tdd:list --path=Blog --details

# 4. Promote when ready
php artisan tdd:promote tdd-20250718142532-Ghi789 --new-file=BlogPostManagement
```

### 🛒 E-commerce Cart System

```bash
# 1. Plan cart functionality
php artisan tdd:make "User can add items to cart" --path=Ecommerce/Cart
php artisan tdd:make "Cart calculates total correctly" --type=unit --path=Ecommerce/Cart
php artisan tdd:make "Cart persists between sessions" --path=Ecommerce/Cart

# 2. TDD development cycle
for feature in "add items" "calculate total" "persist sessions"; do
    php artisan tdd:test --filter="$feature"
    echo "Implementing: $feature"
    # Write minimal code to pass test
    php artisan tdd:test --filter="$feature"
    echo "✅ $feature implemented"
done

# 3. Integration testing
./vendor/bin/pest tests/TDDraft/Ecommerce  # tdd:test has no --path option; status is not recorded

# 4. Graduate stable features
php artisan tdd:list --path=Ecommerce --status=passed
```

---

## 💡 Pro Tips for Success

### 🎯 Effective Test Names

```bash
# ✅ Good: Behavior-focused
php artisan tdd:make "User receives confirmation email after order"
php artisan tdd:make "Payment service validates credit card format"
php artisan tdd:make "Admin can bulk update user permissions"

# ❌ Avoid: Technical or vague
php artisan tdd:make "Test user model"
php artisan tdd:make "Check validation"
php artisan tdd:make "Database test"
```

### 📂 Smart Organization

```bash
# Domain-based organization
php artisan tdd:make "Customer can track order" --path=Ecommerce/Orders
php artisan tdd:make "Admin can process refunds" --path=Admin/Orders
php artisan tdd:make "Email service sends notifications" --type=unit --path=Services/Email

# Layer-based organization  
php artisan tdd:make "Order model calculates total" --type=unit --path=Models
php artisan tdd:make "Order API endpoint validation" --path=Api/Orders
php artisan tdd:make "Order checkout workflow" --path=Features/Checkout
```

### 🔄 Iteration Patterns

```bash
# Red-Green-Refactor with status tracking
php artisan tdd:make "Feature description"
php artisan tdd:test --filter="Feature description"  # RED: Should fail
# Implement minimal code
php artisan tdd:test --filter="Feature description"  # GREEN: Should pass  
# Refactor and improve
php artisan tdd:test --filter="Feature description"  # BLUE: Still passes
```

### 📊 Status Monitoring

```bash
# Track test evolution
php artisan tdd:history tdd-20250718142530-Abc123

# Find tests ready for promotion
php artisan tdd:list --status=passed

# Identify problematic tests
php artisan tdd:list --status=failed,error
```

---

## 🎉 Next Steps

After mastering basic usage:

1. 📖 **Read [Commands Reference](Commands)** - Master all five commands
2. ⚡ **Explore [Advanced Usage](Advanced-Usage)** - Complex patterns and strategies  
3. 🏆 **Follow [Best Practices](Best-Practices)** - Proven patterns for success
4. ⚙️ **Customize [Configuration](Configuration)** - Tailor to your needs

---

**🎊 Congratulations! You now understand the complete Laravel TDDraft workflow and can practice Test-Driven Development safely and effectively.**

---

[🏠 Home](Home) | [💡 Examples](Examples) | [⚡ Advanced Usage](Advanced-Usage) | [🔧 Commands](Commands)

Made with ❤️ for the Laravel TDD community
