# 💡 Examples Collection

This collection contains practical, real-world examples demonstrating how to use Laravel TDDraft effectively in your Laravel applications with the complete five-command workflow.

## 📚 Examples Overview

### 🎯 [Basic Usage Examples](Basic-Usage)
Perfect for developers new to Laravel TDDraft or Test-Driven Development:

- ✅ Complete five-command workflow demonstration
- ✅ Package installation and setup with `tdd:init`
- ✅ Creating draft tests with `tdd:make` and unique reference tracking
- ✅ Running tests with `tdd:test` command with automatic status tracking
- ✅ Listing and managing tests with `tdd:list` command
- ✅ Promoting tests with `tdd:promote` command
- ✅ TDD Red-Green-Refactor cycle with status monitoring
- ✅ Automated and manual test graduation

**Perfect for:** Developers new to Laravel TDDraft or TDD in general.

### ⚡ [Advanced Usage Examples](Advanced-Usage)
For experienced developers building complex applications:

- 🚀 Complex end-to-end test scenarios with unique references
- 🚀 Test organization strategies using subdirectories
- 🚀 Advanced test patterns (parameterized tests, performance testing)
- 🚀 Professional test management with `tdd:list` filtering
- 🚀 Enterprise promotion strategies with `tdd:promote`
- 🚀 Configuration management for different environments
- 🚀 Custom test helpers and traits
- 🚀 CI/CD integration with automated promotion workflows
- 🚀 Performance monitoring and audit trails using status tracking
- 🚀 Reference-based test tracking and lineage

**Perfect for:** Experienced developers working on complex applications.

### 🧪 [Test Management Examples](Test-Management)
Specialized patterns for managing draft tests at scale:

- 📋 Status tracking and analytics
- 📋 Batch operations and automation
- 📋 Team workflow coordination
- 📋 Quality assurance processes

---

## 🚀 Quick Start Guide

### 1. 🏗️ Installation and Setup

```bash
# Install the package
composer require --dev grazulex/laravel-tddraft

# Initialize TDDraft environment
php artisan tdd:init

# Verify installation
php artisan list tdd
```

### 2. 🧪 Create Your First Draft Test

```bash
# Create a feature test
php artisan tdd:make "User can register with valid email"

# Create a unit test
php artisan tdd:make "Email validation service works correctly" --type=unit

# Create organized test
php artisan tdd:make "Admin can manage users" --path=Admin/Users
```

### 3. 🔄 Run Draft Tests

```bash
# Run all draft tests
php artisan tdd:test

# Run specific test
php artisan tdd:test --filter="user registration"

# Run with coverage
php artisan tdd:test --coverage
```

### 4. 📋 Manage Your Tests

```bash
# List all draft tests
php artisan tdd:list

# Show detailed information
php artisan tdd:list --details

# Filter by type or path
php artisan tdd:list --type=feature
php artisan tdd:list --path=Admin
```

### 5. 🚀 Follow TDD Workflow

1. **🧪 RED Phase**: Write failing test (expected)
2. **🟢 GREEN Phase**: Implement minimal code to pass
3. **🔵 REFACTOR Phase**: Clean up while keeping tests green
4. **📊 STATUS**: Monitor with automatic status tracking

### 6. 🎯 Promote Ready Tests

```bash
# Automated promotion (recommended)
php artisan tdd:promote tdd-20250718142530-Abc123

# Custom target and filename
php artisan tdd:promote tdd-20250718142530-Abc123 --target=Feature --new-file=UserRegistrationFlow
```

---

## 📂 Test Organization Patterns

### 🏗️ Domain-Driven Structure

```
tests/TDDraft/
├── Authentication/              # Authentication domain
│   ├── Registration/           # Feature subdomain
│   │   ├── UserCanRegisterTest.php
│   │   ├── EmailVerificationTest.php
│   │   └── WelcomeEmailTest.php
│   ├── Login/                  # Feature subdomain
│   │   ├── UserCanLoginTest.php
│   │   ├── PasswordResetTest.php
│   │   └── TwoFactorAuthTest.php
│   └── Services/               # Unit tests
│       ├── AuthServiceTest.php
│       └── TokenServiceTest.php
├── Ecommerce/                  # Business domain
│   ├── Checkout/
│   │   ├── GuestCheckoutTest.php
│   │   ├── PaymentProcessingTest.php
│   │   └── OrderConfirmationTest.php
│   ├── Inventory/
│   │   ├── StockManagementTest.php
│   │   └── ProductAvailabilityTest.php
│   └── Services/
│       ├── PaymentServiceTest.php
│       └── InventoryServiceTest.php
├── Admin/                      # Administrative features
│   ├── UserManagementTest.php
│   ├── SystemSettingsTest.php
│   └── ReportingTest.php
└── .status.json               # Status tracking file
```

### 📋 Layer-Based Structure

```
tests/TDDraft/
├── Feature/                    # Feature/Integration tests
│   ├── Api/
│   ├── Web/
│   └── Console/
├── Unit/                      # Unit tests
│   ├── Models/
│   ├── Services/
│   └── Helpers/
├── Integration/               # Third-party integrations
│   ├── Payment/
│   ├── Email/
│   └── Storage/
└── Performance/               # Performance tests
    ├── Database/
    └── Api/
```

---

## 🎯 Common Usage Patterns

### 📝 User Registration Feature (Complete Example)

```bash
# 1. Create draft tests for complete feature
php artisan tdd:make "User can register with valid data" --path=Auth/Registration
php artisan tdd:make "Registration validates email format" --type=unit --path=Auth/Validation
php artisan tdd:make "User receives welcome email after registration" --path=Auth/Registration

# 2. Implement using TDD cycle
php artisan tdd:test --filter="registration"
# RED: Tests fail (expected)

# Write minimal implementation
# ... create routes, controllers, models ...

php artisan tdd:test --filter="registration"
# GREEN: Tests pass

# Refactor code
# ... improve implementation ...

php artisan tdd:test --filter="registration"
# BLUE: Tests still pass after refactoring

# 3. Review and promote ready tests
php artisan tdd:list --path=Auth --status=passed
php artisan tdd:promote tdd-20250718142530-Abc123 --target=Feature --new-file=UserRegistrationFlow
```

### 🛒 E-commerce Checkout Flow

```bash
# 1. Plan checkout feature with draft tests
php artisan tdd:make "Guest can add items to cart" --path=Ecommerce/Cart
php artisan tdd:make "User can proceed to checkout" --path=Ecommerce/Checkout
php artisan tdd:make "Payment processing validates credit card" --type=unit --path=Ecommerce/Services
php artisan tdd:make "Order confirmation email is sent" --path=Ecommerce/Orders

# 2. Develop incrementally
for test in cart checkout payment confirmation; do
    php artisan tdd:test --filter="$test"
    # Implement feature
    echo "✅ $test feature implemented"
done

# 3. Integration testing
./vendor/bin/pest tests/TDDraft/Ecommerce  # tdd:test has no --path option; status is not recorded

# 4. Promote completed features
php artisan tdd:list --path=Ecommerce --details
php artisan tdd:promote tdd-20250718142531-Def456 --new-file=CheckoutWorkflowTest
```

### 🔐 API Development with TDD

```bash
# 1. Define API endpoints as tests
php artisan tdd:make "API returns user profile data" --path=Api/Users
php artisan tdd:make "API validates authentication token" --type=unit --path=Api/Auth
php artisan tdd:make "API handles rate limiting correctly" --path=Api/Middleware

# 2. Test-driven API development
./vendor/bin/pest tests/TDDraft/Api  # tdd:test has no --path option; status is not recorded
# Implement endpoints based on failing tests

# 3. Performance and security testing
php artisan tdd:make "API responds within 200ms" --path=Api/Performance
php artisan tdd:make "API prevents SQL injection" --path=Api/Security

# 4. Graduate stable API tests
php artisan tdd:list --path=Api --status=passed
# Promote individual endpoints or batch promote
```

---

## 📊 Status Tracking Examples

### 📈 Monitoring Test Evolution

```bash
# View current test status
php artisan tdd:list --details

# Find tests with status history (evolving tests)
jq '.[] | select(.history | length > 0)' tests/TDDraft/.status.json

# Identify tests ready for promotion
php artisan tdd:list --status=passed

# Find problematic tests requiring attention
php artisan tdd:list --status=failed,error

# Find drafts that were never run
php artisan tdd:list --status=unknown
```

### 🔍 Analytics and Reporting

```bash
# Generate weekly TDD report
echo "TDD Status Report - $(date)" > tdd-report.md
echo "=====================" >> tdd-report.md
echo "Total draft tests: $(find tests/TDDraft -name "*.php" | wc -l)" >> tdd-report.md
echo "Tests by status:" >> tdd-report.md
php artisan tdd:list --json | jq -r '.tests | group_by(.status)[] | "  \(.[0].status): \(length)"' >> tdd-report.md

# Track test promotion rate
git log --grep="Promoted from TDDraft" --oneline --since="1 week ago" | wc -l
```

---

## 🤝 Team Collaboration Patterns

### 👥 Sprint Planning Integration

```bash
# Sprint start: Create draft tests for planned features
php artisan tdd:make "User can create project" --path=ProjectManagement
php artisan tdd:make "User can invite team members" --path=ProjectManagement
php artisan tdd:make "User can assign tasks" --path=ProjectManagement

# Daily standups: Check the drafts created today
php artisan tdd:list --reference="tdd-$(date +%Y%m%d)" --details

# Sprint review: Promote completed features
php artisan tdd:list --path=ProjectManagement --status=passed --json | jq -r '.tests[].reference' | while read -r ref; do
    php artisan tdd:promote "$ref"
done
```

### 🔄 Code Review Workflow

```bash
# Before creating PR: Check draft test status
php artisan tdd:list --details

# Include TDDraft references in PR description
git log --oneline | grep "tdd-"

# After approval: Promote tests to main suite
php artisan tdd:promote tdd-20250718142532-Ghi789 --new-file=FeatureImplementation
```

---

## 🎓 Learning Exercises

### Exercise 1: Basic TDD Flow
1. Create a draft test for user login
2. Run test (should fail)
3. Implement minimal login functionality
4. Run test again (should pass)
5. Refactor and improve
6. Promote test to main suite

### Exercise 2: Feature Development
1. Plan a complete feature (e.g., blog post management)
2. Create multiple draft tests covering different aspects
3. Implement feature using TDD cycle
4. Use status tracking to monitor progress
5. Batch promote completed tests

### Exercise 3: Team Workflow
1. Set up shared TDD practices
2. Create naming conventions
3. Establish promotion criteria
4. Use status tracking for team coordination

---

## 🔗 Related Resources

- 📖 **[Installation Guide](Installation)** - Set up Laravel TDDraft
- 🔧 **[Commands Reference](Commands)** - Master all five commands
- 🎓 **[Usage Guide](Usage-Guide)** - Complete workflow guide
- 🏆 **[Best Practices](Best-Practices)** - Proven patterns and tips
- ⚙️ **[Configuration](Configuration)** - Customize your setup
- 🛠️ **[Troubleshooting](Troubleshooting)** - Solve common issues

---

**🎉 These examples will help you master Test-Driven Development with Laravel TDDraft's powerful five-command workflow!**

---

[🏠 Home](Home) | [📖 Installation](Installation) | [🔧 Commands](Commands) | [🎓 Usage Guide](Usage-Guide)

Made with ❤️ for the Laravel TDD community
