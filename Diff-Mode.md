# Diff Mode

Lint only files that changed - perfect for large projects, CI/CD, and pre-commit hooks.

## Table of Contents

- [Quick Start](#quick-start)
- [Command Options](#command-options)
- [Use Cases](#use-cases)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)
- [Best Practices](#best-practices)

## Quick Start

### Basic Usage

```bash
# Lint only files changed since main branch (auto-detects main/master)
yard-lint lib/ --diff

# Lint only files changed since specific branch/commit
yard-lint lib/ --diff develop
yard-lint lib/ --diff HEAD~3

# Lint only staged files (perfect for pre-commit hooks)
yard-lint lib/ --staged

# Lint only uncommitted files
yard-lint lib/ --changed
```

## Command Options

### --diff [REF]

Lint only files that changed since a specific git reference.

**Syntax**:
```bash
yard-lint lib/ --diff [BRANCH|COMMIT|TAG]
```

**Examples**:
```bash
# Auto-detect main branch (main or master)
yard-lint lib/ --diff

# Specific branch
yard-lint lib/ --diff develop
yard-lint lib/ --diff origin/main

# Specific commit
yard-lint lib/ --diff HEAD~3
yard-lint lib/ --diff abc123f

# Specific tag
yard-lint lib/ --diff v1.0.0
```

**How it works**:
1. Runs `git diff --name-only REF...HEAD`
2. Filters for Ruby files (`.rb`)
3. Lints only those files

### --staged

Lint only files in the git staging area (files added with `git add`).

**Syntax**:
```bash
yard-lint lib/ --staged
```

**How it works**:
1. Runs `git diff --cached --name-only`
2. Filters for Ruby files
3. Lints only those files

**Perfect for**: Pre-commit hooks

### --changed

Lint only uncommitted changes (both staged and unstaged).

**Syntax**:
```bash
yard-lint lib/ --changed
```

**How it works**:
1. Runs `git diff HEAD --name-only`
2. Filters for Ruby files
3. Lints only those files

**Perfect for**: Local development workflow

## Use Cases

### Pre-Commit Hook

Validate documentation before committing:

```bash
#!/bin/bash
# .git/hooks/pre-commit

# Lint only staged files
bundle exec yard-lint lib/ --staged --fail-on-severity error

if [ $? -ne 0 ]; then
  echo "Documentation violations found. Fix before committing."
  exit 1
fi
```

**Better: Use a pre-commit framework**

```yaml
# .pre-commit-config.yaml
repos:
  - repo: local
    hooks:
      - id: yard-lint
        name: YARD-Lint
        entry: bundle exec yard-lint
        args: [lib/, --staged, --fail-on-severity, error]
        language: system
        types: [ruby]
```

### GitHub Actions CI/CD

Lint only changed files in pull requests:

```yaml
name: YARD Lint
on: [pull_request]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # Important! Need full history for --diff

      - name: Set up Ruby
        uses: ruby/setup-ruby@v1
        with:
          bundler-cache: true

      - name: Run YARD-Lint on changed files
        run: bundle exec yard-lint lib/ --diff origin/${{ github.base_ref }}
```

**Important**: `fetch-depth: 0` is required to get full git history for diff comparison.

### GitLab CI

```yaml
yard-lint:
  stage: test
  script:
    - git fetch origin $CI_MERGE_REQUEST_TARGET_BRANCH_NAME
    - bundle exec yard-lint lib/ --diff origin/$CI_MERGE_REQUEST_TARGET_BRANCH_NAME
  only:
    - merge_requests
```

### CircleCI

```yaml
jobs:
  lint:
    docker:
      - image: circleci/ruby:3.0
    steps:
      - checkout
      - run: bundle install
      - run: |
          git fetch origin main
          bundle exec yard-lint lib/ --diff origin/main
```

### Legacy Codebase Incremental Adoption

**Problem**: Thousands of existing violations make YARD-Lint unusable.

**Solution**: Only enforce on new/changed code:

```bash
# Only check files changed since main
yard-lint lib/ --diff main

# Combine with strict settings
yard-lint lib/ --diff main --min-coverage 100
```

**In CI**:
```yaml
# .github/workflows/ci.yml
- name: Check NEW code documentation
  run: |
    bundle exec yard-lint \
      lib/ \
      --diff origin/${{ github.base_ref }} \
      --min-coverage 100 \
      --fail-on-severity warning
```

Result: New code must be fully documented, but existing code is ignored.

### Local Development Workflow

Check only your current changes before pushing:

```bash
# After making changes
yard-lint lib/ --changed

# Before committing
yard-lint lib/ --staged

# Before pushing
yard-lint lib/ --diff origin/main
```

### Feature Branch Development

Ensure your branch is fully documented:

```bash
# Switch to feature branch
git checkout feature/new-api

# Check all changes since branching from main
yard-lint lib/ --diff main
```

## Configuration

### Set Default Base Ref

Configure default branch for `--diff` in `.yard-lint.yml`:

```yaml
AllValidators:
  DiffMode:
    DefaultBaseRef: develop  # Use develop instead of auto-detected main/master
```

Now `--diff` without arguments uses `develop`:

```bash
yard-lint lib/ --diff
# Equivalent to: yard-lint lib/ --diff develop
```

### Combine with Other Options

Diff mode works with all other CLI options:

```bash
# Diff + quiet mode
yard-lint lib/ --diff main --quiet

# Diff + minimum coverage
yard-lint lib/ --diff main --min-coverage 90

# Diff + specific validators
yard-lint lib/ --diff main --only Documentation/UndocumentedObjects

# Diff + JSON output
yard-lint lib/ --diff main --format json

# Diff + stats
yard-lint lib/ --diff main --stats
```

### Combine with Todo File

Use diff mode with incremental adoption:

```yaml
# .yard-lint.yml
inherit_from:
  - .yard-lint-todo.yml  # Exclude legacy violations

AllValidators:
  DiffMode:
    DefaultBaseRef: main
```

```bash
# In CI
yard-lint lib/ --diff
# ✓ Legacy violations excluded by todo file
# ✓ Only checks changed files
# ✗ Fails only on new violations in changed files
```

## Troubleshooting

### "fatal: bad revision"

**Error**:
```bash
yard-lint lib/ --diff main
fatal: bad revision 'main'
```

**Cause**: Branch `main` doesn't exist locally.

**Solution**:
```bash
# Fetch the branch first
git fetch origin main

# Use remote ref
yard-lint lib/ --diff origin/main
```

### "No files to lint"

**Error**:
```bash
yard-lint lib/ --diff main
No files to lint
```

**Cause**: No Ruby files changed since the specified ref.

**Solution**: This is normal if you haven't changed any `.rb` files.

### GitHub Actions: "unknown revision"

**Error in CI**:
```
fatal: bad revision 'origin/main...HEAD'
```

**Cause**: Shallow clone (missing git history).

**Solution**: Use `fetch-depth: 0`:

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0  # Get full history
```

### Diff Includes Deleted Files

**Problem**: `--diff` tries to lint files that were deleted.

**Current behavior**: YARD-Lint automatically skips files that don't exist.

**No action needed**: This is handled automatically.

### Only Linting Modified Lines?

**Question**: Does `--diff` lint only modified lines within changed files?

**Answer**: No. YARD-Lint lints **entire files** that have any changes. This ensures:
- No broken references (e.g., `@param` tags for parameters added elsewhere in the file)
- Complete documentation for changed files
- Consistent documentation quality

If you only want to lint specific files, use the path argument:

```bash
# Lint only specific files
yard-lint lib/user.rb lib/order.rb
```

## Best Practices

### 1. Use in CI for Pull Requests

Always lint changed files in PRs:

```yaml
# GitHub Actions
on: [pull_request]
jobs:
  lint:
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - run: bundle exec yard-lint lib/ --diff origin/${{ github.base_ref }}
```

### 2. Use --staged in Pre-Commit Hooks

Catch violations before committing:

```bash
# .git/hooks/pre-commit
bundle exec yard-lint lib/ --staged --fail-on-severity error
```

### 3. Combine with --min-coverage

Enforce coverage on new code:

```bash
# Require 100% coverage on changed files
yard-lint lib/ --diff main --min-coverage 100
```

### 4. Use with --quiet in Scripts

For automated checks:

```bash
#!/bin/bash
if ! bundle exec yard-lint lib/ --diff main --quiet; then
  echo "Documentation violations in changed files"
  exit 1
fi
```

### 5. Set Up Pre-Push Hook

Catch violations before pushing:

```bash
#!/bin/bash
# .git/hooks/pre-push

# Get the remote branch being pushed to
remote="$1"
url="$2"

# Lint files changed since origin/main
bundle exec yard-lint lib/ --diff origin/main --fail-on-severity warning
```

### 6. Document in README

Tell contributors about your workflow:

```markdown
# Contributing

Before submitting a PR, ensure your changes pass documentation linting:

\`\`\`bash
bundle exec yard-lint lib/ --diff main
\`\`\`
```

### 7. Use Different Severities for Different Contexts

```bash
# Pre-commit: Only block errors
yard-lint lib/ --staged --fail-on-severity error

# CI: Block warnings too
yard-lint lib/ --diff main --fail-on-severity warning

# Pre-release: Block even conventions
yard-lint lib/ --diff main --fail-on-severity convention
```

## See Also

- [Incremental Adoption](Incremental-Adoption) - Use with `--auto-gen-config`
- [CI/CD Integration](CI-CD-Integration) - Complete CI examples
- [Advanced Usage](Advanced-Usage) - Other CLI options
- [Configuration](Configuration) - Set default base ref
