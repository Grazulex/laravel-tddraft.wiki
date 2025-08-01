# 📖 Installation Guide

Laravel TDDraft is a Laravel package that helps you set up separate TDD testing environments using Pest 3, providing a complete five-command workflow for Test-Driven Development.

## 🔧 Requirements

- **PHP 8.3** or higher
- **Laravel 12.19** or higher  
- **Pest 3.8** or higher

## 🚀 Installation Steps

### 1. Install the Package

```bash
composer require --dev grazulex/laravel-tddraft
```

### 2. Install Pest (if not already installed)

Laravel TDDraft requires Pest v3 to function properly:

```bash
composer require pestphp/pest --dev
php artisan pest:install
```

### 3. Publish Configuration

```bash
php artisan vendor:publish --tag=tddraft-config
```

This will create a `config/tddraft.php` configuration file with advanced settings.

### 4. Initialize TDDraft

Run the initialization command to set up your TDDraft environment:

```bash
php artisan tdd:init
```

This command will:
- ✅ Create a `tests/TDDraft/` directory for your draft tests
- ✅ Configure PHPUnit to exclude TDDraft tests from your main test suite
- ✅ Configure Pest to exclude TDDraft tests from your main test suite
- ✅ Set up automatic status tracking for test results
- ✅ Optionally create an example draft test file

## 📂 What Gets Created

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

## ⚙️ Configuration Overview

The published configuration file (`config/tddraft.php`) contains settings for:

- **Status tracking configuration**
  - Automatic test result tracking
  - Historical status data management
  - Configurable status file location
- Package enablement controls
- Environment-specific settings

> 📖 **See [Configuration Guide](Configuration) for detailed configuration options.**

## 🔧 The Five Essential Commands

After installation, you'll have access to **five powerful commands** for complete TDD workflow:

| Command | Purpose | Status |
|---------|---------|---------|
| **`tdd:init`** | Initialize TDDraft environment | ✅ Already used |
| **`tdd:make`** | Create new draft tests with unique tracking | 🆕 Ready to use |
| **`tdd:test`** | Run your draft tests separately from main suite | 🆕 Ready to use |
| **`tdd:list`** | List and manage all your draft tests | 🆕 Ready to use |
| **`tdd:promote`** | Graduate ready tests to your CI test suite | 🆕 Ready to use |

## 🎯 Quick Start with Commands

Now that TDDraft is installed, start your TDD journey:

```bash
# 1. Create your first draft test
php artisan tdd:make "User can register"

# 2. Run your draft tests
php artisan tdd:test

# 3. List your draft tests
php artisan tdd:list

# 4. When ready, promote to CI
php artisan tdd:promote REF001
```

## ✅ Verify Installation

To verify that Laravel TDDraft is properly installed:

```bash
# Check if TDDraft commands are available
php artisan list tdd

# Should show:
# tdd:init     Initialize TDDraft environment
# tdd:make     Create a new draft test
# tdd:test     Run TDDraft tests
# tdd:list     List draft tests
# tdd:promote  Promote draft test to CI
```

## 🚨 Troubleshooting Installation

If you encounter issues during installation:

1. **Pest not found**: Make sure Pest v3 is installed
2. **Permission errors**: Check directory write permissions
3. **Configuration conflicts**: Backup existing PHPUnit/Pest configurations
4. **Laravel version**: Ensure Laravel 12.19+ compatibility

> 🛠️ **For detailed troubleshooting, see [Troubleshooting Guide](Troubleshooting)**

## 🎯 Next Steps

After successful installation:

1. 📖 **Read the [Usage Guide](Usage-Guide)** - Learn the complete TDD workflow
2. 💡 **Explore [Examples](Examples)** - See TDDraft in action
3. 🔧 **Review [Commands Reference](Commands)** - Master all five commands
4. 🏆 **Follow [Best Practices](Best-Practices)** - Adopt proven TDD patterns

---

**🎉 Congratulations!** Laravel TDDraft is now installed and ready to transform your Test-Driven Development workflow.

---

[🏠 Home](Home) | [🎓 Usage Guide](Usage-Guide) | [💡 Examples](Examples) | [🔧 Commands](Commands)

Made with ❤️ for the Laravel TDD community
