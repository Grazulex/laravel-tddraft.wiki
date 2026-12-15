# 🧪 Test Management Examples

This guide focuses on specialized patterns for managing draft tests at scale, including status tracking analytics, batch operations, team workflow coordination, and quality assurance processes.

## 📊 Status Tracking Analytics

Laravel TDDraft's automatic status tracking provides rich data for test management and quality insights.

### 🔎 Filtering by Status and Reference

`tdd:list` filters the drafts directly, no `grep` on the table needed:

```bash
# One or several statuses, comma separated, case-insensitive
php artisan tdd:list --status=passed
php artisan tdd:list --status=failed,error
php artisan tdd:list --status=unknown   # drafts without recorded status (never run)

# Case-insensitive partial match on the reference
php artisan tdd:list --reference=tdd-20250727   # drafts created on 2025-07-27

# Combine with --type, --path and --details (all filters must match)
php artisan tdd:list --type=feature --path=Auth --status=passed --details
```

Valid statuses: `red`, `passed`, `failed`, `error`, `skipped`, `incomplete`, `promoted`, `unknown`. Any other value is refused with the list of valid values and exit code 1.

### 📤 JSON Output for Scripts

For scripts, dashboards and CI, `tdd:list --json` and `tdd:test --json` print a single JSON document with stable keys instead of the human-readable output:

```bash
# Counts
php artisan tdd:list --status=failed,error --json | jq '.total'

# References only
php artisan tdd:list --status=passed --json | jq -r '.tests[].reference'

# Results of a run (exit code is the one of Pest)
php artisan tdd:test --json | jq '.summary'
```

Each `tdd:list` entry has `reference`, `name`, `type`, `status`, `status_updated_at`, `file`, `path` and `created`. On error the output is `{"error": "<message>"}` with exit code 1. See [Commands › JSON Output](Commands#-json-output) for the full format.

### 📈 Test Health Monitoring

```bash
#!/bin/bash
# scripts/test-health-check.sh

echo "🏥 TDD Test Health Monitor"
echo "========================="

# Overall health metrics
if list=$(php artisan tdd:list --json); then
    total_tests=$(echo "$list" | jq '.total')
    passed=$(echo "$list" | jq '[.tests[] | select(.status == "passed")] | length')
    failed=$(echo "$list" | jq '[.tests[] | select(.status == "failed" or .status == "error")] | length')
    unknown=$(echo "$list" | jq '[.tests[] | select(.status == "unknown")] | length')
    
    echo "📊 Health Overview:"
    echo "  Total tests: $total_tests"
    echo "  ✅ Passing: $passed"
    echo "  ❌ Failed: $failed"
    echo "  ❓ Unknown: $unknown"
    if [[ $total_tests -gt 0 ]]; then
        echo "  🎯 Success rate: $(( passed * 100 / total_tests ))%"
    fi
else
    echo "⚠️  $(echo "$list" | jq -r '.error')"
fi
```

### 🔍 Flaky Test Detection

```bash
#!/bin/bash
# scripts/detect-flaky-tests.sh

echo "🔍 Flaky Test Detection"
echo "======================"

# Find tests with frequent status changes
jq -r '
    to_entries[] | 
    select(.value.history | length > 3) |
    select([.value.history[].status] | unique | length > 1) |
    "\(.key): \(.value.status) (changes: \(.value.history | length))"
' tests/TDDraft/.status.json | head -10

echo ""
echo "💡 Flaky tests require attention:"
echo "  • Review test logic for race conditions"
echo "  • Check external dependencies"
echo "  • Consider test data setup issues"
```

### 📅 Age-Based Analysis

```bash
#!/bin/bash
# scripts/test-age-analysis.sh

echo "📅 Test Age Analysis"
echo "==================="

current_time=$(date +%s)

jq -r --arg current "$current_time" '
    to_entries[] | 
    (.value.updated_at | fromdateiso8601) as $updated |
    (($current | tonumber) - $updated) / 86400 | floor as $age_days |
    "\(.key): \(.value.status) (age: \($age_days) days)"
' tests/TDDraft/.status.json | sort -k3 -nr | head -15

echo ""
echo "🎯 Promotion Guidelines:"
echo "  • 0-3 days: Let test stabilize"
echo "  • 3-7 days: Review for promotion if passing"
echo "  • 7+ days: High priority for promotion or cleanup"
```

---

## 🔄 Batch Operations

### 🚀 Intelligent Batch Promotion

```bash
#!/bin/bash
# scripts/intelligent-batch-promotion.sh

echo "🧠 Intelligent Batch Promotion"
echo "==============================="

# Promotion criteria weights
declare -A criteria
criteria[stability]=40    # 40% weight for stability
criteria[age]=30         # 30% weight for age
criteria[success]=30     # 30% weight for consistent success

# Calculate promotion scores
jq -r '
    to_entries[] | 
    select(.value.status == "passed") |
    (.value.updated_at | fromdateiso8601) as $updated |
    ((now - $updated) / 86400 | floor) as $age_days |
    (.value.history | length) as $changes |
    
    # Scoring algorithm
    if $age_days > 7 then 30 elif $age_days > 3 then 20 else 10 end as $age_score |
    if $changes == 0 then 40 elif $changes <= 2 then 20 else 0 end as $stability_score |
    30 as $success_score |  # Already passing
    
    ($age_score + $stability_score + $success_score) as $total_score |
    
    "\(.key):\($total_score):\(.value.status):\($age_days):\($changes)"
' tests/TDDraft/.status.json | \
sort -t: -k2 -nr | \
head -10 | \
while IFS=: read -r ref score status age changes; do
    if [[ $score -ge 70 ]]; then
        echo "🚀 Auto-promoting high-score test: $ref (score: $score)"
        php artisan tdd:promote "$ref" --force
    elif [[ $score -ge 50 ]]; then
        echo "🎯 Candidate for manual review: $ref (score: $score)"
    else
        echo "⏳ Needs more time: $ref (score: $score)"
    fi
done
```

### 📦 Domain-Based Batch Operations

```bash
#!/bin/bash
# scripts/domain-batch-operations.sh

declare -A domains=(
    ["Auth"]="Authentication and authorization"
    ["Ecommerce"]="E-commerce functionality"
    ["Admin"]="Administrative features"
    ["API"]="API endpoints"
    ["Core"]="Core business logic"
)

echo "📦 Domain-Based Batch Operations"
echo "================================"

for domain in "${!domains[@]}"; do
    echo ""
    echo "🏗️  Processing domain: $domain (${domains[$domain]})"
    
    # Count tests in domain
    test_count=$(php artisan tdd:list --path="$domain" --json | jq '.total')
    
    if [[ $test_count -gt 0 ]]; then
        echo "  📊 Found $test_count tests"
        
        # Get passing tests for promotion
        passing_tests=$(php artisan tdd:list --path="$domain" --status=passed --json | jq -r '.tests[].reference')
        
        if [[ -n "$passing_tests" ]]; then
            echo "  ✅ Passing tests ready for review:"
            echo "$passing_tests" | while read -r ref; do
                echo "    • $ref"
            done
            
            echo "  🎯 Promote all passing tests in $domain? (y/N)"
            read -r response
            if [[ "$response" =~ ^[Yy]$ ]]; then
                echo "$passing_tests" | while read -r ref; do
                    php artisan tdd:promote "$ref" --target=Feature --new-file="${domain}$(date +%m%d)Tests"
                done
                echo "  ✅ Promoted all passing tests in $domain"
            fi
        else
            echo "  ℹ️  No passing tests ready for promotion"
        fi
    else
        echo "  📭 No tests found"
    fi
done
```

### 🧹 Automated Cleanup Operations

```bash
#!/bin/bash
# scripts/automated-cleanup.sh

echo "🧹 Automated TDD Cleanup"
echo "========================"

# Archive old tests (>30 days)
echo "📦 Archiving old tests..."
current_time=$(date +%s)
archive_dir="archive/tddraft/$(date +%Y%m)"
mkdir -p "$archive_dir"

# Find tests older than 30 days
old_tests=$(jq -r --arg current "$current_time" '
    to_entries[] | 
    select(
        (.value.updated_at | fromdateiso8601) < (($current | tonumber) - (30 * 86400))
    ) |
    .key
' tests/TDDraft/.status.json)

if [[ -n "$old_tests" ]]; then
    echo "📁 Archiving tests older than 30 days:"
    echo "$old_tests" | while read -r ref; do
        # Find test file
        test_file=$(grep -r "Reference: $ref" tests/TDDraft | cut -d: -f1)
        if [[ -f "$test_file" ]]; then
            echo "  📦 Archiving: $(basename "$test_file")"
            mv "$test_file" "$archive_dir/"
        fi
    done
    
    # Update status file (remove archived tests)
    temp_file=$(mktemp)
    echo "$old_tests" | while read -r ref; do
        jq "del(.\"$ref\")" tests/TDDraft/.status.json > "$temp_file"
        mv "$temp_file" tests/TDDraft/.status.json
    done
    
    echo "✅ Archived $(echo "$old_tests" | wc -l) old tests"
else
    echo "ℹ️  No old tests to archive"
fi

# Clean up orphaned status entries
echo ""
echo "🧽 Cleaning orphaned status entries..."
temp_file=$(mktemp)
jq -r 'keys[]' tests/TDDraft/.status.json | while read -r ref; do
    if ! grep -r "Reference: $ref" tests/TDDraft/ >/dev/null 2>&1; then
        echo "  🗑️  Removing orphaned status: $ref"
        jq "del(.\"$ref\")" tests/TDDraft/.status.json > "$temp_file"
        mv "$temp_file" tests/TDDraft/.status.json
    fi
done
```

---

## 👥 Team Workflow Coordination

### 🎯 Sprint Planning Integration

```bash
#!/bin/bash
# scripts/sprint-planning-tdd.sh

echo "🎯 Sprint Planning TDD Integration"
echo "=================================="

# Sprint planning helper
sprint_start_date=$(date +%Y-%m-%d)
sprint_number=${1:-$(date +%U)}

echo "📅 Sprint $sprint_number starting $sprint_start_date"

# Analyze current TDD status
echo ""
echo "📊 Current TDD Portfolio:"
php artisan tdd:list | head -20

# Create sprint planning template
sprint_file="docs/sprint-${sprint_number}-tdd-plan.md"
cat > "$sprint_file" << EOF
# Sprint $sprint_number TDD Plan

## Start Date: $sprint_start_date

## Current Test Status
\`\`\`
$(php artisan tdd:list)
\`\`\`

## Planned Features for TDD
- [ ] Feature 1: Create draft test with \`tdd:make\`
- [ ] Feature 2: Create draft test with \`tdd:make\`
- [ ] Feature 3: Create draft test with \`tdd:make\`

## Promotion Targets
Tests ready for promotion to CI:
$(php artisan tdd:list --status=passed --json | jq -r '.tests[:5][] | "- \(.reference): \(.name)"')

## Team Assignment
- **Frontend Team**: Focus on UI/UX tests in \`tests/TDDraft/Frontend/\`
- **Backend Team**: Focus on API tests in \`tests/TDDraft/API/\`
- **QA Team**: Focus on E2E tests in \`tests/TDDraft/E2E/\`

## Success Criteria
- [ ] All planned features have draft tests
- [ ] 80% of draft tests are passing by sprint end
- [ ] At least 5 tests promoted to CI suite
- [ ] Zero flaky tests in the pipeline

## Commands Reference
\`\`\`bash
# Create feature test
php artisan tdd:make \"Feature description\" --path=Domain/Feature

# Run tests during development
php artisan tdd:test --filter=\"feature\"

# Review test status
php artisan tdd:list --details

# Promote completed tests
php artisan tdd:promote <reference>
\`\`\`
EOF

echo "📝 Sprint plan created: $sprint_file"
```

### 🤝 Code Review TDD Integration

```bash
#!/bin/bash
# scripts/pr-tdd-analysis.sh

echo "🔍 Pull Request TDD Analysis"
echo "============================"

# Analyze TDD changes in current branch
base_branch=${1:-main}
current_branch=$(git branch --show-current)

echo "📊 Comparing $current_branch with $base_branch"

# Find TDDraft files changed
changed_tdd_files=$(git diff "$base_branch"..HEAD --name-only | grep "tests/TDDraft" || true)

if [[ -n "$changed_tdd_files" ]]; then
    echo ""
    echo "🧪 TDDraft Files Changed:"
    echo "$changed_tdd_files"
    
    # Extract and analyze references
    echo ""
    echo "📋 Test References in PR:"
    for file in $changed_tdd_files; do
        if [[ -f "$file" ]]; then
            ref=$(grep -o "tdd-[0-9]\{14\}-[A-Za-z0-9]\{6\}" "$file" | head -1)
            if [[ -n "$ref" ]]; then
                status=$(jq -r ".\"$ref\".status // \"unknown\"" tests/TDDraft/.status.json)
                echo "  🔖 $ref: $status ($(basename "$file"))"
            fi
        fi
    done
    
    # Generate PR template content
    echo ""
    echo "📝 PR Description Template:"
    echo "## TDDraft Changes"
    echo "This PR includes the following TDD changes:"
    echo ""
    for file in $changed_tdd_files; do
        if [[ -f "$file" ]]; then
            ref=$(grep -o "tdd-[0-9]\{14\}-[A-Za-z0-9]\{6\}" "$file" | head -1)
            test_name=$(grep "TDDraft Test:" "$file" | sed 's/.*TDDraft Test: //' | head -1)
            echo "- **$ref**: $test_name"
        fi
    done
    
    echo ""
    echo "### Test Status"
    echo "- [ ] All TDDraft tests are passing"
    echo "- [ ] Tests follow project TDD guidelines"
    echo "- [ ] Ready for promotion (if applicable)"
    
else
    echo "ℹ️  No TDDraft files changed in this PR"
fi

# Check if any tests were promoted
promoted_files=$(git diff "$base_branch"..HEAD --name-only | grep -E "tests/(Feature|Unit)" | grep -v TDDraft || true)

if [[ -n "$promoted_files" ]]; then
    echo ""
    echo "🚀 Tests Promoted to CI:"
    echo "$promoted_files"
    
    # Check for TDD references in promoted tests
    for file in $promoted_files; do
        if [[ -f "$file" ]]; then
            ref=$(grep -o "tdd-[0-9]\{14\}-[A-Za-z0-9]\{6\}" "$file" | head -1)
            if [[ -n "$ref" ]]; then
                echo "  ✅ Promoted from TDDraft: $ref ($(basename "$file"))"
            fi
        fi
    done
fi
```

### 📊 Team Performance Metrics

```bash
#!/bin/bash
# scripts/team-tdd-metrics.sh

echo "📊 Team TDD Performance Metrics"
echo "==============================="

# Weekly metrics
week_start=$(date -d "last monday" +%Y-%m-%d)
echo "📅 Week starting: $week_start"

# Git-based metrics
echo ""
echo "📈 Git Activity:"
tdd_commits=$(git log --since="$week_start" --grep="tdd:" --oneline | wc -l)
promotion_commits=$(git log --since="$week_start" --grep="Promoted from TDDraft" --oneline | wc -l)

echo "  🧪 TDD-related commits: $tdd_commits"
echo "  🚀 Test promotion commits: $promotion_commits"

# Current status metrics
echo ""
echo "🎯 Current TDD Status:"
total_drafts=$(find tests/TDDraft -name "*.php" | wc -l)
passing_drafts=$(php artisan tdd:list --status=passed --json | jq '.total')
failing_drafts=$(php artisan tdd:list --status=failed,error --json | jq '.total')

echo "  📝 Total draft tests: $total_drafts"
echo "  ✅ Passing: $passing_drafts"
echo "  ❌ Failing: $failing_drafts"

if [[ $total_drafts -gt 0 ]]; then
    success_rate=$(( passing_drafts * 100 / total_drafts ))
    echo "  🎯 Success rate: $success_rate%"
fi

# Domain distribution
echo ""
echo "🏗️  Domain Distribution:"
for domain in Auth Ecommerce Admin API Core E2E; do
    count=$(php artisan tdd:list --path="$domain" --json | jq '.total')
    if [[ $count -gt 0 ]]; then
        echo "  $domain: $count tests"
    fi
done

# Generate team report
report_file="reports/tdd-team-report-$(date +%Y%m%d).md"
mkdir -p reports

cat > "$report_file" << EOF
# Team TDD Report - $(date +%Y-%m-%d)

## Weekly Activity
- TDD commits: $tdd_commits
- Promotions: $promotion_commits
- Net draft tests: $total_drafts

## Quality Metrics
- Success rate: ${success_rate:-0}%
- Failing tests needing attention: $failing_drafts

## Recommendations
$(if [[ $failing_drafts -gt 5 ]]; then echo "- 🚨 High number of failing tests - review and fix"; fi)
$(if [[ $success_rate -lt 80 ]]; then echo "- 📈 Success rate below 80% - improve test quality"; fi)
$(if [[ $total_drafts -gt 50 ]]; then echo "- 🧹 High number of drafts - increase promotion rate"; fi)

## Action Items
- [ ] Review failing tests
- [ ] Promote stable tests
- [ ] Update team TDD guidelines
EOF

echo ""
echo "📄 Team report generated: $report_file"
```

---

## 🎯 Quality Assurance Processes

### ✅ TDD Quality Gates

```bash
#!/bin/bash
# scripts/tdd-quality-gates.sh

echo "🚧 TDD Quality Gates"
echo "==================="

exit_code=0

# Gate 1: No tests without references
echo "🔍 Gate 1: Reference Validation"
tests_without_refs=$(find tests/TDDraft -name "*.php" -exec grep -L "Reference: tdd-" {} \;)

if [[ -n "$tests_without_refs" ]]; then
    echo "❌ Tests without proper references found:"
    echo "$tests_without_refs"
    exit_code=1
else
    echo "✅ All tests have proper references"
fi

# Gate 2: No orphaned status entries
echo ""
echo "🔍 Gate 2: Status Consistency"
orphaned_count=0

if [[ -f tests/TDDraft/.status.json ]]; then
    jq -r 'keys[]' tests/TDDraft/.status.json | while read -r ref; do
        if ! grep -r "Reference: $ref" tests/TDDraft/ >/dev/null 2>&1; then
            echo "❌ Orphaned status entry: $ref"
            ((orphaned_count++))
        fi
    done
    
    if [[ $orphaned_count -eq 0 ]]; then
        echo "✅ No orphaned status entries"
    else
        exit_code=1
    fi
else
    echo "⚠️  No status file found"
fi

# Gate 3: Reasonable test age distribution
echo ""
echo "🔍 Gate 3: Test Age Distribution"
old_test_count=$(jq -r --arg limit "$(date -d '30 days ago' +%s)" '
    [to_entries[] | select(
        (.value.updated_at | fromdateiso8601) < ($limit | tonumber)
    )] | length
' tests/TDDraft/.status.json 2>/dev/null || echo "0")

if [[ $old_test_count -gt 10 ]]; then
    echo "⚠️  $old_test_count tests older than 30 days - consider cleanup"
    # Don't fail, just warn
else
    echo "✅ Test age distribution is healthy"
fi

# Gate 4: Success rate threshold
echo ""
echo "🔍 Gate 4: Success Rate Threshold"
if [[ -f tests/TDDraft/.status.json ]]; then
    passed=$(jq '[.[] | select(.status == "passed")] | length' tests/TDDraft/.status.json)
    total=$(jq '. | length' tests/TDDraft/.status.json)
    
    if [[ $total -gt 0 ]]; then
        success_rate=$(( passed * 100 / total ))
        
        if [[ $success_rate -lt 70 ]]; then
            echo "❌ Success rate too low: $success_rate% (minimum: 70%)"
            exit_code=1
        else
            echo "✅ Success rate acceptable: $success_rate%"
        fi
    else
        echo "ℹ️  No tests to evaluate"
    fi
else
    echo "ℹ️  No status data available"
fi

echo ""
if [[ $exit_code -eq 0 ]]; then
    echo "🎉 All quality gates passed!"
else
    echo "❌ Quality gates failed - please address issues above"
fi

exit $exit_code
```

### 📋 Test Review Checklist

```bash
#!/bin/bash
# scripts/test-review-checklist.sh

test_ref=$1

if [[ -z "$test_ref" ]]; then
    echo "Usage: $0 <test-reference>"
    echo "Example: $0 tdd-20250718142530-Abc123"
    exit 1
fi

echo "📋 Test Review Checklist: $test_ref"
echo "===================================="

# Find test file
test_file=$(grep -r "Reference: $test_ref" tests/TDDraft | cut -d: -f1)

if [[ -z "$test_file" ]]; then
    echo "❌ Test file not found for reference: $test_ref"
    exit 1
fi

echo "📄 Test file: $test_file"

# Checklist items
echo ""
echo "🔍 Review Checklist:"

# 1. Test structure
echo -n "1. ✅ Proper test structure (it/describe): "
if grep -q "it('.*', function" "$test_file"; then
    echo "✅ PASS"
else
    echo "❌ FAIL"
fi

# 2. Groups
echo -n "2. ✅ Proper groups assigned: "
if grep -q "->group('tddraft'" "$test_file"; then
    echo "✅ PASS"
else
    echo "❌ FAIL"
fi

# 3. TODO markers
echo -n "3. ⚠️  No TODO markers remaining: "
if grep -q "TODO\|FIXME\|XXX" "$test_file"; then
    echo "❌ FAIL (TODOs found)"
else
    echo "✅ PASS"
fi

# 4. Test name clarity
echo -n "4. ✅ Descriptive test name: "
test_name=$(grep "it('" "$test_file" | head -1 | sed "s/.*it('\([^']*\)'.*/\1/")
if [[ ${#test_name} -gt 10 ]]; then
    echo "✅ PASS ($test_name)"
else
    echo "❌ FAIL (name too short)"
fi

# 5. Status check
echo -n "5. ✅ Test is passing: "
if [[ -f tests/TDDraft/.status.json ]]; then
    status=$(jq -r ".\"$test_ref\".status // \"unknown\"" tests/TDDraft/.status.json)
    if [[ "$status" == "passed" ]]; then
        echo "✅ PASS"
    else
        echo "❌ FAIL (status: $status)"
    fi
else
    echo "❓ UNKNOWN (no status file)"
fi

# 6. Test age
echo -n "6. ⏰ Appropriate age for promotion: "
if [[ -f tests/TDDraft/.status.json ]]; then
    updated=$(jq -r ".\"$test_ref\".updated_at // \"\"" tests/TDDraft/.status.json)
    if [[ -n "$updated" ]]; then
        age_days=$(( ($(date +%s) - $(date -d "$updated" +%s)) / 86400 ))
        if [[ $age_days -ge 3 ]]; then
            echo "✅ PASS ($age_days days old)"
        else
            echo "⏳ WAIT ($age_days days old, minimum 3)"
        fi
    else
        echo "❓ UNKNOWN"
    fi
else
    echo "❓ UNKNOWN"
fi

echo ""
echo "📊 Review Summary:"
echo "  📄 File: $test_file"
echo "  🔖 Reference: $test_ref"
echo "  📝 Name: $test_name"
echo "  📊 Status: ${status:-unknown}"
echo "  📅 Age: ${age_days:-unknown} days"

echo ""
echo "🎯 Recommendation:"
if [[ "$status" == "passed" && ${age_days:-0} -ge 3 ]]; then
    echo "✅ Ready for promotion"
    echo "   Command: php artisan tdd:promote $test_ref"
else
    echo "⏳ Needs more time or attention"
fi
```

---

## 🎉 Next Steps

After mastering test management:

1. 🤖 **Automation**: Set up automated quality checks and promotion
2. 📊 **Dashboards**: Create visual TDD metrics dashboards  
3. 🔄 **CI Integration**: Integrate with your CI/CD pipeline
4. 👥 **Team Training**: Share these patterns with your team
5. 📈 **Continuous Improvement**: Refine processes based on metrics

---

**🎊 These test management patterns will help you maintain high-quality TDD practices at scale with Laravel TDDraft!**

---

[🏠 Home](Home) | [💡 Examples](Examples) | [🎯 Basic Usage](Basic-Usage) | [⚡ Advanced Usage](Advanced-Usage)

Made with ❤️ for the Laravel TDD community
