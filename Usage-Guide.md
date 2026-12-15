# 🎓 Usage Guide

This comprehensive guide shows you how to use Laravel TDDraft for Test-Driven Development in your Laravel projects using the innovative **five-command workflow**.

## 🚀 The Five-Command TDD Workflow

**Laravel TDDraft is built around a five-command workflow that enables true Test-Driven Development.** This structured approach is the key innovation that provides a complete TDD cycle from experimentation to production.

### 🔄 Understanding the Complete Flow

The five commands work together in a specific sequence that mirrors and enhances the traditional TDD Red-Green-Refactor cycle:

```
🏗️  SETUP      → 🧪  RED PHASE  → 🔄  ITERATION  → 📋  REVIEW     → 🚀  GRADUATE
tdd:init       → tdd:make      → tdd:test      → tdd:list     → tdd:promote
```

### 📋 Commands and Their Role in TDD

| Command | TDD Phase | Purpose | Example Usage |
|---------|-----------|---------|---------------|
| **`tdd:init`** | 🏗️ **Setup** | Create isolated TDD environment | `php artisan tdd:init` |
| **`tdd:make`** | 🧪 **Red Phase** | Write failing tests safely | `php artisan tdd:make "User can login"` |
| **`tdd:test`** | 🔄 **Red-Green Cycle** | Iterate on drafts without affecting CI | `php artisan tdd:test` |
| **`tdd:list`** | 📋 **Review** | Manage and inspect draft tests | `php artisan tdd:list --details` |
| **`tdd:promote`** | 🚀 **Graduate** | Move ready tests to production | `php artisan tdd:promote <reference>` |

### 🎯 Why This Workflow Is Essential

**This five-command sequence solves the core problems of practicing TDD in real projects:**

1. ✅ **Fear of breaking CI** - Draft tests run separately from main suite
2. ✅ **Experimental test clutter** - Clear separation between draft and production tests  
3. ✅ **Lost test context** - Unique references track test evolution
4. ✅ **Promotion friction** - Automated graduation from draft to CI
5. ✅ **Team coordination** - Standardized TDD workflow for all developers

---

## 🔄 The Complete Five-Command Cycle

**This is the heart of Laravel TDDraft** - a structured workflow that enables real TDD practice without compromising your CI pipeline:

### Phase 1: 🏗️ Setup (One-time)
```bash
php artisan tdd:init
```
**Purpose**: Create the isolated TDDraft environment
- ✅ Creates `tests/TDDraft/` directory
- ✅ Configures PHPUnit to separate draft from CI tests
- ✅ Sets up Pest configuration for draft test suite

### Phase 2: 🧪 Red Phase (Feature Start)
```bash
php artisan tdd:make "User can register with valid email"
```
**Purpose**: Create failing tests that define the feature
- ✅ Generates test with unique reference for tracking
- ✅ Creates initially failing test (Red phase of TDD)
- ✅ Test runs in isolation from CI suite

### Phase 3: 🔄 Red-Green Iteration (Development)
```bash
php artisan tdd:test --filter="User can register"
```
**Purpose**: Rapid feedback loop for TDD cycle
- ✅ Run ONLY draft tests (not CI tests)
- ✅ Quick iterations without affecting team
- ✅ Follow Red → Green → Refactor cycle safely

### Phase 4: 📋 Review (Quality Check)
```bash
php artisan tdd:list --details
```
**Purpose**: Manage and inspect all draft tests
- ✅ View test metadata and references
- ✅ Filter by type, path, or status
- ✅ Decide which tests are ready for promotion

### Phase 5: 🚀 Graduate (Production Ready)
```bash
php artisan tdd:promote tdd-20250718142530-Abc123
```
**Purpose**: Move mature tests to CI suite
- ✅ Automated promotion from draft to production
- ✅ Maintains reference tracking for audit trail
- ✅ Cleans up draft directory

---

## 🎯 Real-World Example: Complete Feature Development

Let's walk through developing a **user registration feature** using the five-command workflow:

### 🏗️ Step 1: Initialize Environment (if not already done)
```bash
php artisan tdd:init
```

### 🧪 Step 2: Define the Feature with Failing Tests
```bash
php artisan tdd:make "User can register with valid data"
php artisan tdd:make "User registration validates email format" --type=unit
php artisan tdd:make "User registration sends welcome email"
```

### 🔄 Step 3: TDD Red-Green-Refactor Cycles

#### First Test: User Registration
```bash
# Run test (RED phase)
php artisan tdd:test --filter="User can register with valid data"
# ❌ FAILS: Route doesn't exist

# Add route and controller (GREEN phase)
# → Add registration route in routes/web.php
# → Create RegistrationController

php artisan tdd:test --filter="User can register with valid data"  
# ❌ FAILS: Controller method missing

# Add controller method (GREEN phase)
# → Implement register() method in controller

php artisan tdd:test --filter="User can register with valid data"
# ✅ PASSES: Basic registration works
```

#### Second Test: Email Validation
```bash
# Run email validation test (RED phase)
php artisan tdd:test --filter="email format"
# ❌ FAILS: No validation

# Add validation rules (GREEN phase)
# → Add validation in controller

php artisan tdd:test --filter="email format"
# ✅ PASSES: Email validation works
```

#### Third Test: Welcome Email
```bash
# Run welcome email test (RED phase)
php artisan tdd:test --filter="welcome email"
# ❌ FAILS: No email sent

# Add email notification (GREEN phase)
# → Create WelcomeEmail mailable
# → Send email in controller

php artisan tdd:test --filter="welcome email"
# ✅ PASSES: Email functionality works
```

#### Final Check: Run All Related Tests
```bash
php artisan tdd:test --filter="registration"
# ✅ ALL PASS: Feature complete and ready for promotion
```

### 📋 Step 4: Review Before Promotion
```bash
php artisan tdd:list
```

Example output:
```
📋 TDDraft Tests List

┌──────────────────────────┬─────────────────────────┬─────────┬─────────────┬─────────────────────────┐
│ Reference                │ Name                    │ Type    │ Status      │ File                    │
├──────────────────────────┼─────────────────────────┼─────────┼─────────────┼─────────────────────────┤
│ tdd-20250718142530-Abc123│ User can register       │ feature │ ✅ Passed   │ UserCanRegisterTest.php │
│ tdd-20250718142531-Def456│ Email validation        │ unit    │ ✅ Passed   │ EmailValidationTest.php │
│ tdd-20250718142532-Ghi789│ Welcome email           │ feature │ ✅ Passed   │ WelcomeEmailTest.php    │
└──────────────────────────┴─────────────────────────┴─────────┴─────────────┴─────────────────────────┘
```

### 🚀 Step 5: Graduate to CI Suite
```bash
# Promote all tests to main test suite
php artisan tdd:promote tdd-20250718142530-Abc123  # User registration
php artisan tdd:promote tdd-20250718142531-Def456  # Email validation  
php artisan tdd:promote tdd-20250718142532-Ghi789  # Welcome email

# Verify in CI
pest  # Should include promoted tests and pass
```

---

## 🧠 Why This Flow Works

**The five-command workflow solves key TDD adoption barriers:**

1. ✅ **No CI Pollution**: Draft tests never interfere with team's main test suite
2. ✅ **Safe Experimentation**: You can write failing tests without breaking builds
3. ✅ **Clear Progression**: Explicit steps from idea to production-ready test
4. ✅ **Team Coordination**: Everyone follows same structured approach
5. ✅ **Audit Trail**: Unique references track test evolution for compliance

**This workflow transforms TDD from a risky practice to a safe, structured development approach.**

---

## 📊 Status Tracking Features

Laravel TDDraft automatically tracks test execution results to help you manage your TDD workflow:

### Automatic Status Updates
When you run `php artisan tdd:test`, the system automatically:
- ✅ Captures test outcomes (passed/failed/error/skipped)
- ✅ Maintains history of status changes for each test reference
- ✅ Saves results to `tests/TDDraft/.status.json`
- ✅ Links results to unique test references for precise tracking

### Status File Example
```json
{
  "tdd-20250718142530-Abc123": {
    "status": "passed",
    "updated_at": "2025-07-18T14:30:45+00:00",
    "history": [
      {
        "status": "failed", 
        "timestamp": "2025-07-18T14:25:30+00:00"
      }
    ]
  }
}
```

### Benefits of Status Tracking
- 📈 **Track TDD Progress**: See how tests evolve from failing to passing
- 🎯 **Identify Ready Tests**: Easily spot tests ready for promotion
- 📋 **Audit Trail**: Maintain history for compliance and review
- 🔍 **Debug Issues**: Track when tests started failing

---

## 📂 Test Organization

### Draft Tests Structure
```
tests/
├── TDDraft/
│   ├── .status.json              # Status tracking file
│   ├── UserCanRegisterTest.php   # Feature draft test
│   ├── EmailValidationTest.php   # Unit draft test
│   └── Auth/                     # Organized in subdirectories
│       └── ApiAuthTest.php
├── Feature/                      # Production feature tests
│   └── Auth/
│       └── UserRegistrationTest.php
└── Unit/                         # Production unit tests
    └── UserModelTest.php
```

### Naming Conventions

Use descriptive names that express the behavior being tested:

- ✅ `UserCanRegisterTest.php`
- ✅ `ProductCanBeUpdatedTest.php`
- ✅ `OrderCanBeCancelledTest.php`
- ✅ `AdminCanManageUsersTest.php`

---

## 🧪 Writing Effective Draft Tests

### Use the TDDraft Group
Always mark your draft tests with the `tddraft` group:

```php
it('describes the behavior being tested', function (): void {
    // Test implementation
})->group('tddraft', 'feature', 'tdd-20250718142530-Abc123');
```

### Start with Failing Tests (Red Phase)
Draft tests should initially fail to follow the TDD Red-Green-Refactor cycle:

```php
it('user can register with valid data', function (): void {
    // This test will initially fail - that's the RED phase!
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
})->group('tddraft', 'feature', 'tdd-20250718142530-Abc123');
```

### Use Descriptive Test Names
Write test names that clearly describe the expected behavior:

```php
// ✅ Good: Describes specific behavior
it('user receives welcome email after successful registration', function (): void {
    // Test implementation
});

// ❌ Avoid: Vague or technical
it('test registration', function (): void {
    // Test implementation
});
```

---

## 🔄 Advanced TDD Patterns

### Test-First Feature Development
```bash
# 1. Start with feature outline
php artisan tdd:make "User can view their profile"
php artisan tdd:make "User can update their profile"
php artisan tdd:make "Profile updates are validated"

# 2. Implement one test at a time
php artisan tdd:test --filter="view their profile"
# → Implement view functionality
php artisan tdd:test --filter="update their profile"  
# → Implement update functionality
php artisan tdd:test --filter="updates are validated"
# → Implement validation
```

### Red-Green-Refactor Cycle
```bash
# RED: Write failing test
php artisan tdd:make "API returns user data"
php artisan tdd:test --filter="returns user data"  # Should fail

# GREEN: Make it pass with minimal code
# → Add basic API endpoint
php artisan tdd:test --filter="returns user data"  # Should pass

# REFACTOR: Improve the code
# → Refactor controller, add service layer
php artisan tdd:test --filter="returns user data"  # Should still pass
```

### Batch Operations
```bash
# Create multiple related tests
php artisan tdd:make "Order can be created"
php artisan tdd:make "Order calculates total correctly" --type=unit
php artisan tdd:make "Order sends confirmation email"

# Run all order-related tests
php artisan tdd:test --filter="order"

# Review all tests before promotion
php artisan tdd:list --details

# Promote all ready tests
php artisan tdd:list --type=feature --status=passed --json | jq -r '.tests[].reference' | # Find ready tests
while read -r ref; do php artisan tdd:promote "$ref"; done
```

---

## 🎯 Best Practices for Success

### 1. Keep Tests Focused
Each test should verify one specific behavior:

```php
// ✅ Good: Single responsibility
it('validates email format during registration', function (): void {
    $response = $this->post('/register', [
        'email' => 'invalid-email'
    ]);
    
    $response->assertSessionHasErrors('email');
});

// ❌ Avoid: Testing multiple behaviors
it('handles registration validation and success', function (): void {
    // Too much in one test
});
```

### 2. Use Meaningful Groups
Organize tests with descriptive groups:

```php
it('user can login with valid credentials', function (): void {
    // Test implementation
})->group('tddraft', 'feature', 'authentication', 'tdd-20250718142530-Abc123');
```

### 3. Regular Promotion
Don't let draft tests accumulate - promote regularly:

```bash
# Weekly promotion check
php artisan tdd:list --status=passed
# Promote ready tests to keep draft suite clean
```

### 4. Team Coordination
Share TDD references in pull requests:

```
PR Description:
- Implements user registration feature
- Tests promoted from drafts: tdd-20250718142530-Abc123, tdd-20250718142531-Def456
- All tests passing in CI
```

---

## 🚨 Troubleshooting Common Issues

### Tests Not Running
```bash
# Check TDDraft configuration
php artisan tdd:list

# Verify Pest configuration
cat tests/Pest.php

# Re-initialize if needed
php artisan tdd:init
```

### References Not Working
```bash
# Check test file format
php artisan tdd:list --details

# Verify group assignments
pest --testsuite=tddraft --group=tdd-20250718142530-Abc123
```

### Status Tracking Issues
```bash
# Check status file
cat tests/TDDraft/.status.json

# Clear status if corrupted
rm tests/TDDraft/.status.json
php artisan tdd:test  # Regenerates status
```

---

## 🎉 Next Steps

Now that you understand the complete TDD workflow:

1. 📖 **Master the Commands**: Read the detailed [Commands Reference](Commands)
2. 💡 **See Examples**: Explore [Examples Collection](Examples) for real scenarios
3. 🏆 **Follow Best Practices**: Read [Best Practices Guide](Best-Practices)
4. ⚙️ **Customize Setup**: Review [Configuration Guide](Configuration)

---

**🎊 Congratulations!** You now understand how to use Laravel TDDraft's five-command workflow to practice Test-Driven Development safely and effectively.

---

[🏠 Home](Home) | [📖 Installation](Installation) | [🔧 Commands](Commands) | [💡 Examples](Examples)

Made with ❤️ for the Laravel TDD community
