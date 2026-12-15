# 🛠️ Troubleshooting Guide

This comprehensive guide helps you resolve common issues when using Laravel TDDraft and master the five-command workflow.

## 🚨 Installation Issues

### Pest 3 Compatibility Problems

#### Issue: Pest Version Mismatch
```
Laravel-TDDraft requires Pest 3.0 or higher. Current version: 2.x
```

**🔧 Solution:**
```bash
# Remove old Pest version
composer remove pestphp/pest --dev

# Install Pest 3
composer require pestphp/pest "^3.8" --dev

# Reinstall Pest configuration
php artisan pest:install

# Verify installation
pest --version
```

#### Issue: Pest Installation Conflicts
```
Package pestphp/pest conflicts with other packages
```

**🔧 Solution:**
```bash
# Update composer dependencies
composer update --dev

# Force install if safe
composer require pestphp/pest "^3.8" --dev --with-all-dependencies

# Check for conflicting packages
composer why-not pestphp/pest:^3.8
```

### Package Loading Issues

#### Issue: Service Provider Not Found
```
Class 'Grazulex\LaravelTddraft\LaravelTddraftServiceProvider' not found
```

**🔧 Solution:**
```bash
# 1. Verify package installation
composer show grazulex/laravel-tddraft

# 2. If not found, install package
composer require --dev grazulex/laravel-tddraft

# 3. Clear Laravel caches
php artisan config:clear
php artisan cache:clear
php artisan route:clear

# 4. Regenerate autoload files
composer dump-autoload
```

#### Issue: Commands Not Available
```
Command "tdd:init" is not defined
```

**🔧 Solution:**
```bash
# Check if commands are registered
php artisan list tdd

# If empty, try:
php artisan config:clear
php artisan cache:clear

# Verify service provider registration
php artisan config:show app.providers | grep -i tddraft

# Manual registration in config/app.php if needed (Laravel <11)
'providers' => [
    // ...
    Grazulex\LaravelTddraft\LaravelTddraftServiceProvider::class,
]
```

---

## 🏗️ Initialization Issues (`tdd:init`)

### PHPUnit Configuration Problems

#### Issue: Backup Creation Failed
```
Could not create backup of phpunit.xml
```

**🔧 Solution:**
```bash
# Check file permissions
ls -la phpunit.xml
chmod 644 phpunit.xml

# Ensure directory is writable
chmod 755 .

# Check disk space
df -h .

# Manual backup if needed
cp phpunit.xml phpunit.xml.backup
```

#### Issue: Invalid PHPUnit XML
```
phpunit.xml is not valid XML
```

**🔧 Solution:**
```bash
# Validate XML syntax
xmllint phpunit.xml

# Common fixes:
# 1. Ensure proper XML declaration
<?xml version="1.0" encoding="UTF-8"?>

# 2. Check for unclosed tags
# 3. Verify attribute quotes

# Restore from backup if corrupted
cp phpunit.xml.backup phpunit.xml
```

### Pest Configuration Issues

#### Issue: TDDraft Tests Run with Main Suite
```
TDDraft tests are running with main test suite
```

**🔧 Solution:**
```bash
# Check tests/Pest.php configuration
cat tests/Pest.php

# Should exclude TDDraft directory:
# Modern Pest syntax:
pest()->extend(Tests\TestCase::class)->in('Feature', 'Unit');

# Legacy Pest syntax:
uses(Tests\TestCase::class)->in('Feature', 'Unit');

# Manual fix if needed:
sed -i "s/->in('Feature', 'Unit')/->in('Feature', 'Unit')/g" tests/Pest.php
```

#### Issue: Pest Configuration Backup Failed
```
Could not backup tests/Pest.php
```

**🔧 Solution:**
```bash
# Check file permissions
ls -la tests/Pest.php
chmod 644 tests/Pest.php

# Ensure tests directory is writable
chmod 755 tests/

# Manual backup
cp tests/Pest.php tests/Pest.php.backup
```

### Directory Creation Problems

#### Issue: TDDraft Directory Creation Failed
```
Failed to create tests/TDDraft directory
```

**🔧 Solution:**
```bash
# Check tests directory permissions
ls -la tests/
chmod 755 tests/

# Create manually if needed
mkdir -p tests/TDDraft
touch tests/TDDraft/.gitkeep
chmod 755 tests/TDDraft

# Verify creation
ls -la tests/TDDraft/
```

---

## 🧪 Test Creation Issues (`tdd:make`)

### File Generation Problems

#### Issue: Test File Not Created
```
Could not create test file
```

**🔧 Solution:**
```bash
# Check TDDraft directory permissions
ls -la tests/TDDraft/
chmod 755 tests/TDDraft/

# Check for path issues
php artisan tdd:make "Test Name" --path=SubDir
# Ensure SubDir doesn't conflict with existing files

# Manual creation if needed
mkdir -p tests/TDDraft/SubDir
```

#### Issue: Invalid Test Name
```
Invalid test name format
```

**🔧 Solution:**
```bash
# Use quotes for complex names
php artisan tdd:make "User can register with email"

# Avoid special characters
php artisan tdd:make "User registration" # ✓
php artisan tdd:make "User@registration" # ✗

# Check name length (avoid very long names)
```

### Reference Generation Issues

#### Issue: Duplicate Reference IDs
```
Reference ID already exists
```

**🔧 Solution:**
```bash
# This is extremely rare - check for clock issues
date

# Check existing references
grep -r "tdd-" tests/TDDraft/

# Manually regenerate if needed (contact support)
```

---

## 🔄 Test Execution Issues (`tdd:test`)

### Test Discovery Problems

#### Issue: No Tests Found
```
No tests found in testsuite "tddraft"
```

**🔧 Solution:**
```bash
# 1. Check file naming (must end with Test.php)
ls tests/TDDraft/*Test.php

# 2. Verify PHPUnit testsuite configuration
grep -A 5 'testsuite name="tddraft"' phpunit.xml

# 3. Check for valid test structure
head -20 tests/TDDraft/ExampleTest.php

# 4. Run with explicit testsuite
pest --testsuite=tddraft --list-tests
```

#### Issue: Tests Run But No Output
```
Command executes but shows no results
```

**🔧 Solution:**
```bash
# Check for syntax errors in test files
php -l tests/TDDraft/*.php

# See Pest's full output: Artisan's --verbose does not change what tdd:test prints,
# so run Pest directly on the TDDraft suite
./vendor/bin/pest --testsuite=tddraft

# Check Pest configuration
pest --configuration=phpunit.xml --testsuite=tddraft
```

### Status Tracking Issues

#### Issue: Status File Not Created
```
Status tracking not working
```

**🔧 Solution:**
```bash
# Check configuration
php artisan config:show tddraft.status_tracking

# Verify directory permissions
ls -la tests/TDDraft/
chmod 755 tests/TDDraft/

# Manual status file creation
touch tests/TDDraft/.status.json
chmod 644 tests/TDDraft/.status.json
echo '{}' > tests/TDDraft/.status.json
```

#### Issue: Status File Corrupted
```
Invalid JSON in status file
```

**🔧 Solution:**
```bash
# Validate JSON
jq . tests/TDDraft/.status.json

# Backup and reset if corrupted
cp tests/TDDraft/.status.json tests/TDDraft/.status.json.backup
echo '{}' > tests/TDDraft/.status.json

# Regenerate by running tests
php artisan tdd:test
```

---

## 📋 Test Management Issues (`tdd:list`)

### Listing Problems

#### Issue: No Tests Listed
```
No TDDraft tests found
```

**🔧 Solution:**
```bash
# Check if TDDraft directory exists
ls -la tests/TDDraft/

# Verify test files exist
find tests/TDDraft -name "*.php" -type f

# Check file contents for proper format
grep -l "TDDraft Test:" tests/TDDraft/*.php

# Run with debug output
php artisan tdd:list --details
```

#### Issue: Parsing Errors
```
Could not parse test file metadata
```

**🔧 Solution:**
```bash
# Check test file format
head -15 tests/TDDraft/ProblematicTest.php

# Should have proper header:
/**
 * TDDraft Test: Description
 * 
 * Reference: tdd-YYYYMMDDHHMMSS-RANDOM
 * Type: feature|unit
 * Created: YYYY-MM-DD HH:MM:SS
 */

# Fix manually or recreate with tdd:make
```

### Status Display Issues

#### Issue: Incorrect Status Shown
```
Status shows wrong information
```

**🔧 Solution:**
```bash
# Clear and regenerate status
rm tests/TDDraft/.status.json
php artisan tdd:test

# Check for multiple files with same reference
grep -r "tdd-20250718142530-Abc123" tests/

# Manually fix status file if needed
jq '.["tdd-20250718142530-Abc123"].status = "unknown"' tests/TDDraft/.status.json
```

---

## 🚀 Test Promotion Issues (`tdd:promote`)

### Reference Not Found

#### Issue: Test Reference Not Found
```
Could not find test with reference: tdd-20250718142530-Abc123
```

**🔧 Solution:**
```bash
# Search for the reference
grep -r "tdd-20250718142530-Abc123" tests/TDDraft/

# List all available references
php artisan tdd:list --json | jq -r '.tests[].reference'

# Look up a reference (case-insensitive partial match)
php artisan tdd:list --reference=Abc123

# Check if already promoted
grep -r "tdd-20250718142530-Abc123" tests/Feature tests/Unit

# Verify reference format
echo "tdd-20250718142530-Abc123" | grep -E "tdd-[0-9]{14}-[A-Za-z0-9]{6}"
```

### Promotion Refused

#### Issue: Last Status Is Not Passed
```
❌ Cannot promote tdd-20250718142530-Abc123: last status is 'never run', expected 'passed'
```

**🔧 Solution:**
```bash
# Run the draft test so its status is recorded
php artisan tdd:test --filter=tdd-20250718142530-Abc123

# Check the recorded status
php artisan tdd:list --details

# Promote anyway (not recommended)
php artisan tdd:promote tdd-20250718142530-Abc123 --force
```

#### Issue: Promoted Test Fails With `--run`
```
❌ The promoted test failed in its target suite
```

The test was promoted but fails in `tests/Feature` or `tests/Unit`, often because it relied on setup that only exists for the TDDraft suite. Fix the promoted test, or check that Pest is installed (`vendor/bin/pest`).

### File Operation Problems

#### Issue: Permission Denied During Promotion
```
Permission denied when moving test file
```

**🔧 Solution:**
```bash
# Check source permissions
ls -la tests/TDDraft/

# Check target permissions
ls -la tests/Feature/ tests/Unit/

# Fix permissions
chmod 755 tests/Feature tests/Unit
chmod 644 tests/TDDraft/*.php

# Create target directories if missing
mkdir -p tests/Feature tests/Unit
```

#### Issue: File Already Exists
```
Target file already exists
```

**🔧 Solution:**
```bash
# Use --force to overwrite
php artisan tdd:promote tdd-20250718142530-Abc123 --force

# Or use different filename
php artisan tdd:promote tdd-20250718142530-Abc123 --new-file=AlternativeName

# Or append to existing file
php artisan tdd:promote tdd-20250718142530-Abc123 --file=ExistingTest.php
```

---

## 🔧 Configuration Issues

### Status Tracking Configuration

#### Issue: Environment Variables Not Working
```
Status tracking not respecting environment variables
```

**🔧 Solution:**
```bash
# Check .env file
grep LARAVEL_TDDRAFT .env

# Clear config cache
php artisan config:clear

# Verify configuration
php artisan config:show tddraft

# Test environment variable
php -r "echo env('LARAVEL_TDDRAFT_STATUS_TRACKING_ENABLED') ? 'true' : 'false';"
```

### Configuration File Issues

#### Issue: Configuration Not Published
```
Configuration file not found
```

**🔧 Solution:**
```bash
# Publish configuration
php artisan vendor:publish --tag=tddraft-config --force

# Verify creation
ls -la config/tddraft.php

# Check contents
cat config/tddraft.php
```

---

## 🔍 Performance Issues

### Slow Test Execution

#### Issue: TDDraft Tests Run Slowly
```
Tests take too long to execute
```

**🔧 Solution:**
```bash
# Use parallel execution
php artisan tdd:test --parallel

# Limit test scope
php artisan tdd:test --filter="specific-feature"

# Check for database issues
# Ensure using :memory: database for tests

# Profile slow tests
pest --profile
```

### Large Status File

#### Issue: Status File Becomes Too Large
```
.status.json file is very large
```

**🔧 Solution:**
```bash
# Check file size
ls -lh tests/TDDraft/.status.json

# Reduce history entries in config
LARAVEL_TDDRAFT_MAX_HISTORY=10

# Clean old entries manually
jq 'with_entries(.value.history |= .[-10:])' tests/TDDraft/.status.json > tmp.json
mv tmp.json tests/TDDraft/.status.json
```

---

## 🧪 Advanced Troubleshooting

### Complete Reset Procedure

If all else fails, perform a complete reset:

```bash
#!/bin/bash
echo "🔄 Performing complete Laravel TDDraft reset..."

# 1. Backup current state
mkdir -p backup/$(date +%Y%m%d)
cp -r tests/TDDraft backup/$(date +%Y%m%d)/
cp phpunit.xml backup/$(date +%Y%m%d)/
cp tests/Pest.php backup/$(date +%Y%m%d)/

# 2. Remove TDDraft components
rm -rf tests/TDDraft
rm config/tddraft.php

# 3. Restore original configurations from backup
cp phpunit.xml.backup phpunit.xml 2>/dev/null || echo "No phpunit.xml backup found"
cp tests/Pest.php.backup tests/Pest.php 2>/dev/null || echo "No Pest.php backup found"

# 4. Reinstall and reconfigure
php artisan vendor:publish --tag=tddraft-config --force
php artisan tdd:init

echo "✅ Reset complete! Restore your test files from backup/$(date +%Y%m%d)/"
```

### Debug Mode

Enable debug output for troubleshooting:

```bash
# Set debug environment
export APP_DEBUG=true
export LOG_LEVEL=debug

# Run commands with maximum verbosity
php artisan tdd:init -vvv
php artisan tdd:make "Debug Test" -vvv
php artisan tdd:test -vvv

# Check Laravel logs
tail -f storage/logs/laravel.log
```

### System Information Collection

Collect system information for support:

```bash
#!/bin/bash
echo "🔍 Laravel TDDraft System Information"
echo "===================================="
echo "Laravel Version: $(php artisan --version)"
echo "PHP Version: $(php --version | head -1)"
echo "Pest Version: $(pest --version)"
echo "TDDraft Configuration:"
php artisan config:show tddraft
echo "File Permissions:"
ls -la tests/TDDraft/ 2>/dev/null || echo "TDDraft directory not found"
echo "PHPUnit Configuration:"
grep -A 10 -B 2 'testsuite name="tddraft"' phpunit.xml 2>/dev/null || echo "TDDraft testsuite not found"
```

---

## 📞 Getting Help

If you're still experiencing issues after trying these solutions:

### 🔍 Self-Diagnosis Checklist

- [ ] ✅ Laravel 12.19+ installed
- [ ] ✅ PHP 8.3+ installed  
- [ ] ✅ Pest 3.8+ installed
- [ ] ✅ Package properly installed via Composer
- [ ] ✅ Configuration published
- [ ] ✅ `tdd:init` completed successfully
- [ ] ✅ File permissions correct
- [ ] ✅ No syntax errors in test files

### 🐛 Bug Report Template

When reporting issues, include:

```
## Environment
- Laravel Version: X.X.X
- PHP Version: X.X.X
- Pest Version: X.X.X
- TDDraft Version: X.X.X
- OS: Linux/macOS/Windows

## Issue Description
[Describe the problem]

## Steps to Reproduce
1. [First step]
2. [Second step]
3. [Third step]

## Expected Behavior
[What should happen]

## Actual Behavior
[What actually happens]

## Error Messages
```
[Include full error messages and stack traces]
```

## Configuration
[Include relevant config/tddraft.php settings]
```

### 📚 Additional Resources

- 📖 **[Installation Guide](Installation)** - Complete installation instructions
- 🔧 **[Commands Reference](Commands)** - Detailed command documentation
- 🎓 **[Usage Guide](Usage-Guide)** - Complete workflow guide
- 🏆 **[Best Practices](Best-Practices)** - Proven patterns and tips

---

**🎯 Most issues can be resolved by following this troubleshooting guide. When in doubt, try the complete reset procedure!**

---

[🏠 Home](Home) | [📖 Installation](Installation) | [🔧 Commands](Commands) | [🎓 Usage Guide](Usage-Guide)

Made with ❤️ for the Laravel TDD community
