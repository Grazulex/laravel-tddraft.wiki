# 🔧 Commands Reference

Laravel TDDraft provides **seven commands** that work together to create a complete Test-Driven Development workflow. Each command serves a specific purpose in the TDD cycle.

## 🚀 Command Overview

| Command | Purpose | Phase |
|---------|---------|-------|
| **`tdd:init`** | Initialize TDDraft environment | Setup |
| **`tdd:make`** | Create new draft tests with tracking | Development |
| **`tdd:test`** | Run draft tests separately | Development |
| **`tdd:list`** | List and manage draft tests | Management |
| **`tdd:history`** | Show the status history of a draft test | Management |
| **`tdd:stats`** | Show status counts and red to green timings | Management |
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

# Generate the test from a spec file
php artisan tdd:make --from-spec=specs/user-login.spec.yaml
```

### Generating a test from a spec file (`--from-spec`)

A `.spec.yaml` file describes one scenario with Gherkin-like steps:

```yaml
feature: User authentication

scenario: User can login
given:
  - a user exists:
      email: john@example.com
      password: secret
when:
  - I post to "/login" with:
      email: john@example.com
      password: secret
then:
  - I expect status: 200
  - I expect to see: Dashboard
```

The generated draft contains:

```php
uses(\Tests\TestCase::class, \Illuminate\Foundation\Testing\RefreshDatabase::class);

it('User can login', function (): void {
    $user = \App\Models\User::factory()->create([
        'email' => 'john@example.com',
        'password' => bcrypt('secret'),
    ]);

    $response = $this->post('/login', [
        'email' => 'john@example.com',
        'password' => 'secret',
    ]);

    $response->assertStatus(200);
    $response->assertSee('Dashboard');
})
->group('tddraft', 'feature', 'tdd-...');
```

The path is relative to the application root (absolute paths work too). The `name` argument is optional: it defaults to the scenario and, when given, sets the file name. The `--type` and `--path` options work as usual.

**Supported steps**

| Section | Step | Generated code |
|---------|------|----------------|
| `given` | `a <model> exists` (optionally followed by attributes) | `\App\Models\<Model>::factory()->create(...)` (`password` is wrapped in `bcrypt()`) |
| `given` | `I am logged in` / `I am authenticated` | `$this->actingAs(...)` |
| `when` | `I get "<url>"` / `I visit "<url>"` | `$this->get(...)` |
| `when` | `I post to "<url>"`, `I put to "<url>"`, `I patch "<url>"`, `I delete "<url>"` (add `with:` to send data) | `$this->post(...)`, ... |
| `then` | `I expect status: <code>` | `assertStatus()` |
| `then` | `I expect to see: <text>` | `assertSee()` |
| `then` | `I expect not to see: <text>` | `assertDontSee()` |
| `then` | `I expect redirect to: <url>` | `assertRedirect()` |

`scenario` and at least one `then` step are required, `feature` is optional. Assertions apply to the latest request.

**Supported YAML**: the keys above, lists of steps, one level of `field: value` lines under a step, plain, single-quoted and double-quoted values, and comments. Anchors, inline lists or maps, multi-line blocks and deeper nesting are refused. Quote values containing `: ` or ` #`.

**Running and promoting**

- The `uses()` line lets the draft run although `tests/TDDraft` is outside your Pest configuration. `\Tests\TestCase` is left out when `tests/Pest.php` already covers `TDDraft` or when `tests/TestCase.php` does not exist.
- `RefreshDatabase` is added when a step needs the database. It resets the database your tests are configured to use, so make sure it is a testing database.
- Promotion keeps the test only, not the `uses()` line: the target suite must be bound to your test case in `tests/Pest.php`, with `RefreshDatabase` enabled if the test needs it.

Example spec files are available in the [`examples/`](https://github.com/Grazulex/laravel-tddraft/tree/main/examples) directory of the repository.

**Custom steps**: implement `Grazulex\LaravelTddraft\Spec\SpecStepGenerator` and bind the converter in a service provider:

```php
use Grazulex\LaravelTddraft\Spec\SpecToPestConverter;

$this->app->bind(SpecToPestConverter::class, fn () => new SpecToPestConverter([
    ...SpecToPestConverter::defaultGenerators(),
    new MyStep,
]));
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
    $this->fail('Not implemented yet: user can register');
})
->group('tddraft', 'feature', 'tdd-20250718142530-Abc123');
```

### Red by Default

A freshly generated test starts in the TDD **red** phase:

- The placeholder `$this->fail('Not implemented yet: ...')` makes the test fail until you replace it with your real scenario.
- The `red` status is recorded for the new reference in `tests/TDDraft/.status.json` (unless status tracking is disabled), so `tdd:list` shows it as `🔴 Red` before it has ever been run.
- The next `tdd:test` run replaces it with the actual result (`failed`, `passed`, ...), and `red` is kept in the history.
- `tdd:promote` removes the placeholder line if it is still present.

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

# Print only a JSON summary of the run (for CI and dashboards)
php artisan tdd:test --json
```

### Options

- `--filter=`: Filter tests by name or reference
- `--coverage`: Generate coverage report
- `--parallel`: Run tests in parallel
- `--stop-on-failure`: Stop on first failure
- `--json`: Print only a JSON summary of the run instead of the Pest output (see [JSON Output](#-json-output))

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

# Filter by status (comma separated, case-insensitive)
php artisan tdd:list --status=passed
php artisan tdd:list --status=failed,error
php artisan tdd:list --status=unknown   # tests without recorded status

# Filter by reference (case-insensitive partial match)
php artisan tdd:list --reference=tdd-20250718142530-Abc123
php artisan tdd:list --reference=tdd-20250718   # every draft created on 2025-07-18

# Combine filters (all of them must match)
php artisan tdd:list --type=feature --path=Auth --status=failed --details

# Print only the (filtered) list as JSON
php artisan tdd:list --status=failed,error --json
```

### Options

- `--type=feature|unit`: Filter by test type
- `--path=`: Filter by directory path
- `--status=`: Filter by status, one or several values separated by commas, case-insensitive (`red`, `passed`, `failed`, `error`, `skipped`, `incomplete`, `promoted`, `unknown`). `unknown` matches the tests without recorded status
- `--reference=`: Filter by reference (case-insensitive partial match)
- `--details`: Show detailed view
- `--json`: Print only the (filtered) list as JSON (see [JSON Output](#-json-output))

`--type`, `--path`, `--status` and `--reference` can be combined with each other and with `--details` or `--json`: a test is listed only when it matches every filter.

An unknown `--status` value is refused with exit code 1 and the list of valid values:

```
❌ Invalid --status value "green". Valid values: red, passed, failed, error, skipped, incomplete, promoted, unknown (comma separated).
```

### Status Values

| Status | Display | Meaning |
|--------|---------|---------|
| `red` | 🔴 Red | Created by `tdd:make`, not run yet |
| `passed` | ✅ Passed | Last run passed |
| `failed` | ❌ Failed | Last run failed |
| `error` | 💥 Error | Last run raised an error |
| `skipped` | ⏭️ Skipped | Last run was skipped |
| `incomplete` | ⏸️ Incomplete | Last run was incomplete |
| `promoted` | 🎯 Promoted | Promoted to the CI suite |
| `unknown` | ❓ Unknown | No status recorded |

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

## 📤 JSON Output

`tdd:list --json` and `tdd:test --json` print a single JSON document on stdout and nothing else, for dashboards and CI. The keys are always present, in this order.

### `tdd:list --json`

```bash
php artisan tdd:list --status=failed,error --json
```

```json
{
    "total": 1,
    "filters": {
        "type": null,
        "path": null,
        "status": ["failed", "error"],
        "reference": null
    },
    "tests": [
        {
            "reference": "tdd-20250718142530-Abc123",
            "name": "user can login",
            "type": "feature",
            "status": "failed",
            "status_updated_at": "2025-07-18T14:30:00+00:00",
            "file": "UserCanLoginTest.php",
            "path": "Auth/UserCanLoginTest.php",
            "created": "2025-07-18 14:25:30"
        }
    ]
}
```

- `total` is the number of tests after filtering.
- `filters` echoes the filters in use (`null` when not given); `status` is the normalized list of statuses (lowercase, without duplicates).
- `status` is `unknown` and `status_updated_at` is `null` for a test without recorded status.
- All filters work with `--json`; `--details` has no effect.

### `tdd:test --json`

```bash
php artisan tdd:test --json
```

```json
{
    "success": false,
    "exit_code": 1,
    "filter": null,
    "summary": {
        "total": 2,
        "passed": 1,
        "failed": 1,
        "error": 0,
        "skipped": 0
    },
    "tests": [
        {
            "reference": "tdd-20250718142530-Abc123",
            "name": "it user can login",
            "file": "tests/TDDraft/Auth/UserCanLoginTest.php",
            "status": "failed",
            "time": 0.021
        }
    ]
}
```

- One entry per Pest test case, read from Pest's JUnit report.
- `status` is `passed`, `failed`, `error` or `skipped`; `time` is in seconds.
- `reference` is `null` when the test case cannot be linked to a draft.
- The exit code is the one of Pest, as without `--json`. Status tracking still happens.

### Errors

On error (invalid `--status`, no `tests/TDDraft` directory, Pest not installed), the output is a JSON object with an `error` key on stdout, and the exit code is 1:

```json
{"error": "No TDDraft directory found. Run `php artisan tdd:init` first."}
```

### Examples with `jq`

```bash
# References of the draft tests that are not green
php artisan tdd:test --json | jq -r '.tests[] | select(.status != "passed") | .reference'

# Number of failed drafts, for a dashboard
php artisan tdd:list --status=failed --json | jq '.total'

# References of the feature drafts ready for promotion
php artisan tdd:list --type=feature --status=passed --json | jq -r '.tests[].reference'
```

---

## 5. `tdd:history` - Status History

Show every status a draft test went through, as recorded in `tests/TDDraft/.status.json`.

### Usage

```bash
php artisan tdd:history tdd-20250718142530-Abc123
```

### Arguments

- `reference` (required): Unique reference ID

### Example Output

```
📜 Status history for tdd-20250718142530-Abc123
+---+-----------+---------------------------+----------------+
| # | Status    | Changed at                | Time in status |
+---+-----------+---------------------------+----------------+
| 1 | 🔴 Red    | 2025-07-18T14:25:30+00:00 | 2m 10s         |
| 2 | ❌ Failed | 2025-07-18T14:27:40+00:00 | 12m 5s         |
| 3 | ✅ Passed | 2025-07-18T14:39:45+00:00 | current        |
+---+-----------+---------------------------+----------------+
⏱️  Red to green: 1 cycle(s), average 14m 15s
```

- Entries are listed oldest first; the last row is the current status.
- **Time in status** is the time until the next status change.
- The **red to green** line is shown once the test went from a red status to `passed` at least once (see [`tdd:stats`](#6-tddstats---statistics) for how cycles are counted).
- The command fails when no status is recorded for the reference.

Only status *changes* are recorded, and the history is limited by `max_history_entries` (default 50). With `track_history` disabled, only the current status is shown. See [Configuration](Configuration).

---

## 6. `tdd:stats` - Statistics

Show an overview of all tracked draft tests and how long they take to go from red to green.

### Usage

```bash
php artisan tdd:stats
```

### Example Output

```
📈 TDDraft Statistics
📊 Tracked tests: 3
+-------------+-------+
| Status      | Tests |
+-------------+-------+
| ✅ Passed   | 2     |
| ❌ Failed   | 1     |
+-------------+-------+
+--------------+---------+
| Red to green | Value   |
+--------------+---------+
| Cycles       | 2       |
| Average      | 20m     |
| Fastest      | 10m     |
| Slowest      | 30m     |
+--------------+---------+
```

### How Red to Green Cycles Are Counted

- A cycle starts at the first red status (`red`, `failed` or `error`) and ends at the next `passed` status.
- Other statuses (`skipped`, `incomplete`, `promoted`, ...) neither start nor end a cycle.
- A test can contribute several cycles (for example if it fails again after passing).
- Cycles that fall outside the kept history (`max_history_entries`) are not counted.

---

## 7. `tdd:promote` - Graduate to CI Suite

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

# Run the promoted test in its target suite right after promotion
php artisan tdd:promote tdd-20250718142530-Abc123 --run

# Promote even if the last recorded status is not "passed"
php artisan tdd:promote tdd-20250718142530-Abc123 --force
```

### Options

- `reference` (required): Unique reference ID
- `--target=Feature|Unit`: Target directory
- `--file=`: Existing file to append to
- `--new-file=`: New file name to create
- `--class=`: Custom test class name
- `--force`: Overwrite without confirmation, and promote even if the last status is not `passed`
- `--keep-draft`: Keep original draft file
- `--run`: Run the promoted test file with Pest after promotion; the command fails if it does not pass

### Promotion Guard

`tdd:promote` reads the status recorded by `tdd:test` and refuses to promote a test whose last status is not `passed` (for example `red`, `failed`, `error`, `skipped`, or a test that was never run):

```
❌ Cannot promote tdd-20250718142530-Abc123: last status is 'failed', expected 'passed'
  • Run the test first: php artisan tdd:test --filter=tdd-20250718142530-Abc123
  • Or use --force to promote anyway
```

Nothing is written or deleted when the promotion is refused. Use `--force` to override the guard. When status tracking is disabled (`tddraft.status_tracking.enabled = false`) no status is available, so the guard is skipped.

With `--run`, the promoted file is run with `./vendor/bin/pest <file>` from the project root. When appending with `--file`, the whole target file is run. If the run fails, or Pest is not installed, the command exits with a failure code; the promotion itself is kept.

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

The commands work together for a complete TDD experience:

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

# Focus on the drafts that need attention
php artisan tdd:list --status=failed,error

# Review how a test evolved
php artisan tdd:history tdd-20250718142530-Abc123

# Check overall progress and red to green timings
php artisan tdd:stats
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
php artisan tdd:list --type=feature --status=passed

# Find a test from (part of) its reference
php artisan tdd:list --reference=Abc123

# Run specific test
php artisan tdd:test --filter="tdd-20250718142530-Abc123"

# Promote specific test
php artisan tdd:promote tdd-20250718142530-Abc123
```

---

**🎉 Master these commands to unlock the full power of Test-Driven Development with Laravel TDDraft!**

---

[🏠 Home](Home) | [📖 Installation](Installation) | [🎓 Usage Guide](Usage-Guide) | [💡 Examples](Examples)

Made with ❤️ for the Laravel TDD community
