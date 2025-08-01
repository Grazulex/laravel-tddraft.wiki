# 🔧 Commands Reference

Laravel TDDraft provides **five powerful commands** that work together to create a complete Test-Driven Development workflow. Each command serves a specific purpose in the TDD cycle.

## 🚀 Command Overview

| Command | Purpose | Phase |
|---------|---------|-------|
| **`tdd:init`** | Initialize TDDraft environment | Setup |
| **`tdd:make`** | Create new draft tests with tracking | Development |
| **`tdd:test`** | Run draft tests separately | Development |
| **`tdd:list`** | List and manage draft tests | Management |
| **`tdd:promote`** | Graduate tests to CI suite | Promotion |

---

## 1. `tdd:init` - Initialize Environment

Sets up your Laravel project for Test-Driven Development with separate draft testing.

### Usage

```bash
php artisan tdd:init
```

### What it Does

1. ✅ **Creates TDDraft Directory Structure**
   - Creates `tests/TDDraft/` directory
   - Adds `.gitkeep` file for Git tracking

2. ✅ **Configures PHPUnit**
   - Modifies `phpunit.xml` with separate testsuite
   - Sets `defaultTestSuite="default"` to exclude drafts
   - Creates backup before modification

3. ✅ **Configures Pest**
   - Modifies `tests/Pest.php` to exclude TDDraft directory
   - Ensures clean separation from main test suite
   - Creates backup before modification

4. ✅ **Creates Example Files**
   - Optional `ExampleDraftTest.php` with sample structure
   - Shows proper TDDraft annotations and patterns

### Generated Configuration

**PHPUnit testsuite addition:**
```xml
<testsuites>
    <testsuite name="default">
        <directory suffix="Test.php">./tests/Feature</directory>
        <directory suffix="Test.php">./tests/Unit</directory>
    </testsuite>
    <testsuite name="tddraft">
        <directory suffix="Test.php">./tests/TDDraft</directory>
    </testsuite>
</testsuites>
```

**Pest configuration update:**
```php
pest()->extend(Tests\TestCase::class)->in('Feature', 'Unit');
```

---

## 2. `tdd:make` - Create Draft Tests

Create new TDDraft tests with unique reference tracking and intelligent path management.

### Usage

```bash
# Basic usage
php artisan tdd:make "User can register"

# Specify test type
php artisan tdd:make "Password validation" --type=unit

# Custom path within TDDraft
php artisan tdd:make "API authentication" --path=Auth/Api

# Custom class name
php artisan tdd:make "Complex scenario" --class=MyCustomTest
```

### Options

- `--type=feature|unit`: Test type (default: feature)
- `--path=`: Custom subdirectory within `tests/TDDraft/`
- `--class=`: Custom class name

### Generated Test Structure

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
    expect(true)->toBeTrue('Replace this with your actual test implementation');
})
->group('tddraft', 'feature', 'tdd-20250718142530-Abc123')
->todo('Implement the test scenario for: user can register');
```

### Reference System

Each test gets multiple groups:
- `tddraft`: Identifies as TDDraft test
- `feature|unit`: Test type for filtering
- `tdd-YYYYMMDDHHMMSS-RANDOM`: Unique tracking reference

---

## 3. `tdd:test` - Run Draft Tests

Run TDDraft tests with filtering, coverage, and automatic status tracking.

### Usage

```bash
# Run all TDDraft tests
php artisan tdd:test

# Filter by test name
php artisan tdd:test --filter="user registration"

# Generate coverage report
php artisan tdd:test --coverage

# Run in parallel
php artisan tdd:test --parallel

# Stop on first failure
php artisan tdd:test --stop-on-failure
```

### Features

1. **📋 Test Discovery**: Shows available tests before running
2. **🧪 Isolated Execution**: Runs only TDDraft tests
3. **📊 Status Tracking**: Records test results and history
4. **💬 Encouraging Messages**: Appropriate feedback for TDD phases

### Example Output

```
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

### Advanced Filtering

```bash
# Run by test type
pest --testsuite=tddraft --group=feature
pest --testsuite=tddraft --group=unit

# Run specific test by reference
pest --testsuite=tddraft --group=tdd-20250718142530-Abc123
```

---

## 4. `tdd:list` - Manage Draft Tests

List all TDDraft tests with metadata, filtering, and status information.

### Usage

```bash
# Basic listing
php artisan tdd:list

# Show detailed information
php artisan tdd:list --details

# Filter by type
php artisan tdd:list --type=feature
php artisan tdd:list --type=unit

# Filter by path
php artisan tdd:list --path=Auth
```

### Options

- `--type=feature|unit`: Filter by test type
- `--path=`: Filter by directory path
- `--details`: Show detailed view

### Compact Output

```
📋 TDDraft Tests List

┌──────────────────────────┬─────────────────────────┬─────────┬─────────────┬─────────────────────────┐
│ Reference                │ Name                    │ Type    │ Status      │ File                    │
├──────────────────────────┼─────────────────────────┼─────────┼─────────────┼─────────────────────────┤
│ tdd-20250718142530-Abc123│ User can register       │ feature │ ✅ Passed   │ UserCanRegisterTest.php │
│ tdd-20250718141045-Def456│ Password validation     │ unit    │ ❌ Failed   │ PasswordValidationTest  │
└──────────────────────────┴─────────────────────────┴─────────┴─────────────┴─────────────────────────┘

📊 Total: 2 draft test(s)

💡 Tips:
  • Run specific: php artisan tdd:test --filter="<reference>"
  • Promote: php artisan tdd:promote <reference>
```

---

## 5. `tdd:promote` - Graduate to CI Suite

Promote TDDraft tests to the main CI test suite with automated file management.

### Usage

```bash
# Auto-promote (detects target based on type)
php artisan tdd:promote tdd-20250718142530-Abc123

# Promote to specific directory
php artisan tdd:promote tdd-20250718142530-Abc123 --target=Unit
php artisan tdd:promote tdd-20250718142530-Abc123 --target=Feature

# Create new file with custom name
php artisan tdd:promote tdd-20250718142530-Abc123 --new-file=UserRegistrationTest

# Append to existing file
php artisan tdd:promote tdd-20250718142530-Abc123 --file=ExistingTest.php

# Keep original draft
php artisan tdd:promote tdd-20250718142530-Abc123 --keep-draft
```

### Options

- `reference` (required): Unique reference ID
- `--target=Feature|Unit`: Target directory
- `--file=`: Existing file to append to
- `--new-file=`: New file name to create
- `--class=`: Custom test class name
- `--force`: Overwrite without confirmation
- `--keep-draft`: Keep original draft file

### Promotion Process

**Before (Draft):**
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

**After (CI Suite):**
```php
it('user can register', function (): void {
    // Test implementation  
})
->group('feature', 'tdd-20250718142530-Abc123'); // Reference preserved
```

---

## 🔄 Complete TDD Workflow

The five commands work together for a complete TDD experience:

### 1. Setup Phase
```bash
php artisan tdd:init
```

### 2. Development Phase
```bash
# Create test (Red)
php artisan tdd:make "User can register"

# Run test (should fail)
php artisan tdd:test

# Implement code (Green)
# ... write implementation ...

# Run test (should pass)
php artisan tdd:test

# Refactor (Blue)
# ... improve code ...
```

### 3. Management Phase
```bash
# Review all drafts
php artisan tdd:list

# Check detailed status
php artisan tdd:list --details
```

### 4. Promotion Phase
```bash
# Promote ready tests
php artisan tdd:promote tdd-20250718142530-Abc123
```

## 🎯 Command Integration

### Cross-Command Reference System

Each test includes:
- **Unique reference**: `tdd-YYYYMMDDHHMMSS-RANDOM`
- **Type tags**: `feature` or `unit`
- **TDDraft markers**: `tddraft` group

This enables flexible filtering:

```bash
# Find feature tests to promote
php artisan tdd:list --type=feature

# Run specific test
php artisan tdd:test --filter="tdd-20250718142530-Abc123"

# Promote specific test
php artisan tdd:promote tdd-20250718142530-Abc123
```

---

**🎉 Master these five commands to unlock the full power of Test-Driven Development with Laravel TDDraft!**

---

[🏠 Home](Home) | [📖 Installation](Installation) | [🎓 Usage Guide](Usage-Guide) | [💡 Examples](Examples)

Made with ❤️ for the Laravel TDD community
