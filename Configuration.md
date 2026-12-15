# ⚙️ Configuration Guide

Laravel TDDraft can be customized through the `config/tddraft.php` configuration file that provides fine-grained control over test status tracking, file management, and TDD workflow behavior.

## 📝 Publishing Configuration

To customize Laravel TDDraft, first publish the configuration file:

```bash
php artisan vendor:publish --tag=tddraft-config
```

This creates `config/tddraft.php` with all available configuration options.

---

## 📊 Status Tracking Configuration

**NEW Feature**: Comprehensive test execution status tracking and history management.

### Basic Status Tracking

```php
/**
 * Test status tracking configuration
 * Controls how test execution results are tracked and persisted.
 */
'status_tracking' => [
    // Enable or disable status tracking
    'enabled' => env('LARAVEL_TDDRAFT_STATUS_TRACKING_ENABLED', true),

    // File path where test statuses are saved (relative to Laravel base path)
    'file_path' => env('LARAVEL_TDDRAFT_STATUS_FILE', 'tests/TDDraft/.status.json'),

    // Keep history of status changes for each test
    'track_history' => env('LARAVEL_TDDRAFT_TRACK_HISTORY', true),

    // Maximum number of history entries to keep per test
    'max_history_entries' => env('LARAVEL_TDDRAFT_MAX_HISTORY', 50),
],
```

### Status Tracking Features

#### ✅ **Automatic Tracking**
Test results are automatically tracked when you run `php artisan tdd:test`:
- Captures test outcomes in real-time
- Links results to unique test references
- Updates status file after each test run

#### 📈 **Status History**
Maintains a complete history of status changes:
- Track test evolution from failing to passing
- See patterns in test reliability
- Audit trail for compliance and review

#### 🔍 **Supported Test Statuses**
- **`passed`** - Test executed successfully
- **`failed`** - Test failed with assertion errors
- **`error`** - Test had runtime errors
- **`skipped`** - Test was skipped
- **`incomplete`** - Test is marked as incomplete
- **`unknown`** - Status could not be determined

#### 💾 **JSON Storage**
Statuses stored in `tests/TDDraft/.status.json` by default:
- Human-readable format
- Version control friendly
- Easy to parse and analyze

---

## 🌐 Environment Variables

Override configuration values using environment variables in your `.env` file:

```env
# .env file

# Status tracking configuration
LARAVEL_TDDRAFT_STATUS_TRACKING_ENABLED=true
LARAVEL_TDDRAFT_STATUS_FILE=tests/TDDraft/.status.json
LARAVEL_TDDRAFT_TRACK_HISTORY=true
LARAVEL_TDDRAFT_MAX_HISTORY=50

# Alternative status file locations
# LARAVEL_TDDRAFT_STATUS_FILE=storage/tddraft/status.json
# LARAVEL_TDDRAFT_STATUS_FILE=tests/status.json
```

### Environment-Specific Configuration

```env
# Production: Disable status tracking
LARAVEL_TDDRAFT_STATUS_TRACKING_ENABLED=false

# Development: Full tracking with extended history
LARAVEL_TDDRAFT_STATUS_TRACKING_ENABLED=true
LARAVEL_TDDRAFT_TRACK_HISTORY=true
LARAVEL_TDDRAFT_MAX_HISTORY=100

# CI: Tracking enabled but no history
LARAVEL_TDDRAFT_STATUS_TRACKING_ENABLED=true
LARAVEL_TDDRAFT_TRACK_HISTORY=false
```

---

## 📁 Status File Structure

When status tracking is enabled, Laravel TDDraft creates a `.status.json` file with comprehensive test information:

### Example Status File

```json
{
  "tdd-20250718142530-Abc123": {
    "status": "passed",
    "updated_at": "2025-07-18T14:30:45+00:00",
    "test_name": "User can register",
    "file_path": "tests/TDDraft/UserCanRegisterTest.php",
    "type": "feature",
    "history": [
      {
        "status": "failed",
        "timestamp": "2025-07-18T14:25:30+00:00"
      },
      {
        "status": "error", 
        "timestamp": "2025-07-18T14:27:15+00:00"
      }
    ]
  },
  "tdd-20250718143000-Def456": {
    "status": "failed",
    "updated_at": "2025-07-18T14:32:10+00:00",
    "test_name": "Password validation",
    "file_path": "tests/TDDraft/PasswordValidationTest.php", 
    "type": "unit",
    "history": []
  }
}
```

### Status File Benefits

- 📈 **Track TDD Progress**: Monitor test evolution from failing to passing
- 🎯 **Identify Ready Tests**: Quickly spot tests ready for promotion
- 📋 **Audit Trail**: Maintain history for compliance and review
- 🔍 **Debug Issues**: Track when tests started failing
- 📊 **Analytics**: Analyze test reliability and patterns

---

## 🔧 Advanced Configuration Options

### Custom Status File Location

```php
'status_tracking' => [
    'enabled' => true,
    
    // Store in storage directory (not tracked by Git)
    'file_path' => 'storage/tddraft/status.json',
    
    // Or in a dedicated directory
    'file_path' => 'tests/tracking/status.json',
],
```

### History Management

```php
'status_tracking' => [
    'track_history' => true,
    
    // Keep only recent entries for performance
    'max_history_entries' => 25,
    
    // Or keep extensive history for analysis
    'max_history_entries' => 200,
],
```

The recorded history is displayed by `php artisan tdd:history <reference>`, and `php artisan tdd:stats` uses it to compute the average time from red to green. With `track_history` disabled, both commands only see the current status of each test; with a low `max_history_entries`, older red to green cycles are no longer counted. See [Commands](Commands).

### Performance Configuration

```php
'status_tracking' => [
    'enabled' => true,
    
    // For large test suites, consider reducing history
    'max_history_entries' => 10,
    
    // Or disable history entirely for CI environments
    'track_history' => false,
],
```

---

## 📋 Complete Default Configuration

The full `config/tddraft.php` configuration file:

```php
<?php

declare(strict_types=1);

return [
    /*
    |--------------------------------------------------------------------------
    | Laravel TDDraft Configuration
    |--------------------------------------------------------------------------
    |
    | This file contains the configuration for the Laravel TDDraft package.
    | You can customize these settings according to your project needs.
    |
    */

    /**
     * Test status tracking configuration
     *
     * Controls how test execution results are tracked and persisted.
     * This enables monitoring of test evolution during TDD cycles.
     */
    'status_tracking' => [
        // Enable or disable status tracking globally
        'enabled' => env('LARAVEL_TDDRAFT_STATUS_TRACKING_ENABLED', true),

        // File path where test statuses are saved (relative to Laravel base path)
        'file_path' => env('LARAVEL_TDDRAFT_STATUS_FILE', 'tests/TDDraft/.status.json'),

        // Keep history of status changes for each test reference
        'track_history' => env('LARAVEL_TDDRAFT_TRACK_HISTORY', true),

        // Maximum number of history entries to keep per test
        // Older entries are automatically pruned to maintain performance
        'max_history_entries' => env('LARAVEL_TDDRAFT_MAX_HISTORY', 50),
    ],

    /*
    |--------------------------------------------------------------------------
    | Future Configuration Options
    |--------------------------------------------------------------------------
    |
    | Additional configuration options may be added in future versions:
    | - Custom test templates
    | - Promotion rules and validation
    | - Integration with external tracking systems
    | - Custom reference ID formats
    |
    */
];
```

---

## 🚀 Using Configuration in Practice

### Development Environment Setup

```php
// config/tddraft.php for development
'status_tracking' => [
    'enabled' => true,
    'file_path' => 'tests/TDDraft/.status.json',
    'track_history' => true,
    'max_history_entries' => 100, // Extended history for analysis
],
```

```env
# .env for development
LARAVEL_TDDRAFT_STATUS_TRACKING_ENABLED=true
LARAVEL_TDDRAFT_TRACK_HISTORY=true
LARAVEL_TDDRAFT_MAX_HISTORY=100
```

### CI/CD Environment Setup

```env
# .env for CI/CD
LARAVEL_TDDRAFT_STATUS_TRACKING_ENABLED=false
# Or minimal tracking without history
LARAVEL_TDDRAFT_TRACK_HISTORY=false
LARAVEL_TDDRAFT_MAX_HISTORY=1
```

### Team Shared Configuration

```php
// Team standard configuration
'status_tracking' => [
    'enabled' => true,
    'file_path' => 'tests/TDDraft/.status.json',
    'track_history' => true,
    'max_history_entries' => 50, // Balanced for team use
],
```

---

## 🔍 Status Tracking in Action

### Viewing Status Information

```bash
# Basic status view
php artisan tdd:list

# Detailed status with history
php artisan tdd:list --details

# Check status file directly
cat tests/TDDraft/.status.json | jq '.'
```

### Understanding Status Flow

```bash
# Create and run a new test
php artisan tdd:make "User can login"
php artisan tdd:test --filter="login"
# Status: "failed" (expected in TDD red phase)

# Implement feature
# ... write code ...

php artisan tdd:test --filter="login"  
# Status: "passed"

# View status evolution
php artisan tdd:list --details
# Shows: failed → passed progression
```

### Status-Based Promotion

```bash
# Find tests ready for promotion
php artisan tdd:list --status=passed

# Promote specific passing tests
php artisan tdd:promote tdd-20250718142530-Abc123
```

---

## 🛠️ Troubleshooting Configuration

### Status File Issues

```bash
# Check if status file exists and is writable
ls -la tests/TDDraft/.status.json

# Reset status file if corrupted
rm tests/TDDraft/.status.json
php artisan tdd:test  # Regenerates status file
```

### Permission Problems

```bash
# Ensure directory is writable
chmod 755 tests/TDDraft/
touch tests/TDDraft/.status.json
chmod 644 tests/TDDraft/.status.json
```

### Configuration Validation

```bash
# Check current configuration
php artisan config:show tddraft

# Clear configuration cache
php artisan config:clear
```

---

## 🎯 Next Steps

Now that you understand configuration:

1. 📖 **Explore Commands**: Learn all five commands in [Commands Reference](Commands)
2. 🎓 **Follow Workflow**: Practice with [Usage Guide](Usage-Guide)
3. 💡 **See Examples**: Try real scenarios in [Examples Collection](Examples)
4. 🏆 **Adopt Patterns**: Read [Best Practices Guide](Best-Practices)

---

**🎉 Your TDDraft environment is now perfectly configured for your team's TDD workflow!**

---

[🏠 Home](Home) | [📖 Installation](Installation) | [🔧 Commands](Commands) | [🎓 Usage Guide](Usage-Guide)

Made with ❤️ for the Laravel TDD community
