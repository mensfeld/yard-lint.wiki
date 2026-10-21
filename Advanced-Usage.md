# Advanced Usage

Advanced features and CLI options for power users.

## Table of Contents

- [Validating Code Example Style](#validating-code-example-style)
- [Documentation Coverage Statistics](#documentation-coverage-statistics)
- [Running Specific Validators](#running-specific-validators)
- [Explaining a Validator](#explaining-a-validator)
- [CLI Options Reference](#cli-options-reference)
- [JSON Output Format](#json-output-format)
- [SARIF Output Format](#sarif-output-format)
- [Quickfix Output Format](#quickfix-format)
- [Output Formatting](#output-formatting)
- [Exit Codes](#exit-codes)

## Validating Code Example Style

The `Tags/ExampleStyle` validator ensures code examples in `@example` tags follow your project's style guidelines using RuboCop or StandardRB.

### Requirements

- RuboCop or StandardRB gem must be installed in your project
- Validator auto-detects which linter to use based on your project setup

### Enable the Validator

```yaml
# .yard-lint.yml
Tags/ExampleStyle:
  Enabled: true
```

The validator will automatically:
- Detect RuboCop or StandardRB from your project
- Use your project's `.rubocop.yml` or `.standard.yml` configuration
- Report style offenses in code examples

### Skipping Specific Examples

For examples intentionally showing bad code (anti-patterns, common mistakes):

```ruby
# @example Bad code (skip-lint)
#   user = User.new("invalid")
```

Or use inline RuboCop directives:

```ruby
# @example
#   # rubocop:disable Style/StringLiterals
#   user = User.new("invalid")
#   # rubocop:enable Style/StringLiterals
```

### Advanced Configuration

```yaml
Tags/ExampleStyle:
  Enabled: true
  Linter: auto  # Options: 'auto', 'rubocop', 'standard', 'none'

  # Patterns to skip (regex)
  SkipPatterns:
    - '/skip-lint/i'
    - '/bad code/i'
    - '/anti-pattern/i'

  # Override default disabled cops (replaces entire list)
  DisabledCops:
    - 'Style/FrozenStringLiteralComment'
    - 'Layout/TrailingEmptyLines'
    - 'Style/SomeCustomCop'
```

### Linter Detection

**Auto mode** (default):
1. Checks for StandardRB gem → uses Standard if found
2. Checks for RuboCop gem → uses RuboCop if found
3. Warns if neither found

**Force specific linter**:
```yaml
Tags/ExampleStyle:
  Linter: rubocop  # or 'standard'
```

### Default Disabled Cops

Some cops are automatically disabled for examples because they don't make sense:
- `Style/FrozenStringLiteralComment` - Examples don't need magic comments
- `Layout/TrailingEmptyLines` - Examples are extracted snippets
- Additional cops based on linter

### Example Violations

```ruby
# Bad: Style violations in example
# @example Create a user
#   user = User.new("John", "john@example.com")  # Single quotes preferred
#   if user.valid?
#     user.save
#   end
```

Output:
```
lib/user.rb:10: [convention] Style violation in example: Use single quotes
lib/user.rb:11: [convention] Style violation in example: Favor modifier if usage
```

### Best Practices

**1. Enable for public APIs**:
```yaml
Tags/ExampleStyle:
  Enabled: true
  Exclude:
    - 'lib/internal/**/*'
    - 'spec/**/*'
```

**2. Use skip-lint for intentional violations**:
```ruby
# @example Common mistake (skip-lint)
#   # This shows what NOT to do
#   user = User.new(name)  # Missing required email parameter
```

**3. Keep examples short**:
```ruby
# Good: Concise examples
# @example
#   user = User.create(name: 'John', email: 'john@example.com')

# Bad: Long examples (use external files instead)
# @example
#   # 50 lines of code...
```

### Note

This validator is **opt-in** (disabled by default). Style violations have `convention` severity by default and won't fail CI unless your `FailOnSeverity` is set to `convention`.

## Documentation Coverage Statistics

Monitor and enforce minimum documentation coverage thresholds.

### Show Coverage Statistics

```bash
yard-lint lib/ --stats
```

Output:
```
Documentation Coverage: 85.5%
  Total objects:      120
  Documented:         102
  Undocumented:       18

120 files inspected, 18 offenses detected
```

### Enforce Minimum Coverage

```bash
# Fail if coverage is below 80%
yard-lint lib/ --min-coverage 80

# Combine with diff mode
yard-lint lib/ --diff main --min-coverage 90
```

**Exit behavior**:
- Exit code 0 if coverage ≥ threshold
- Exit code 1 if coverage < threshold

### Configuration File

```yaml
# .yard-lint.yml
AllValidators:
  MinCoverage: 80.0  # Minimum coverage percentage (0-100)
```

**Note**: CLI `--min-coverage` flag overrides config file setting.

### CI/CD Pipeline Example

```yaml
name: Documentation Quality
on: [pull_request]

jobs:
  coverage:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Check documentation coverage for new code
        run: |
          bundle exec yard-lint \
            lib/ \
            --diff origin/${{ github.base_ref }} \
            --min-coverage 90 \
            --quiet
```

### Coverage Calculation

**What's counted**:
- Classes
- Modules
- Methods (public, protected, private based on YARD options)
- Constants

**What's excluded**:
- Files matching global `Exclude` patterns
- Methods matching `ExcludedMethods` patterns
- Objects in files with syntax errors

### Quiet Mode with Coverage

Show only summary with coverage:

```bash
yard-lint lib/ --quiet --min-coverage 80
```

Output:
```
Documentation Coverage: 85.5%
  Total objects:      120
  Documented:         102
  Undocumented:       18

120 files inspected, 18 offenses detected
```

### Progressive Coverage Enforcement

Start low, increase over time:

```yaml
# Month 1
AllValidators:
  MinCoverage: 50.0

# Month 2
AllValidators:
  MinCoverage: 60.0

# Month 3
AllValidators:
  MinCoverage: 70.0
```

### Performance Notes

- Coverage calculation is optimized with auto-cleanup of temp directories
- Works efficiently even on large codebases (10,000+ files)
- Combine with `--diff` for faster checks on large projects

## Running Specific Validators

Run only specific validators using the `--only` option.

### Basic Usage

```bash
# Run only one validator
yard-lint lib/ --only Tags/TypeSyntax

# Run multiple validators (comma-separated)
yard-lint lib/ --only Tags/Order,Tags/TypeSyntax
```

### Use Cases

**1. Debugging specific violations**:
```bash
# Focus on one validator to understand violations
yard-lint lib/ --only Documentation/UndocumentedObjects
```

**2. Gradual adoption**:
```bash
# Week 1: Fix type syntax only
yard-lint lib/ --only Tags/TypeSyntax

# Week 2: Add tag order
yard-lint lib/ --only Tags/TypeSyntax,Tags/Order
```

**3. Focused CI checks**:
```bash
# Pre-commit: Only critical validators
yard-lint lib/ --staged --only Warnings/UnknownTag,Warnings/InvalidTagFormat

# CI: All validators
yard-lint lib/ --diff main
```

**4. Performance testing**:
```bash
# Test which validators are slow
time yard-lint lib/ --only Documentation/UndocumentedObjects
time yard-lint lib/ --only Tags/ExampleStyle
```

### Combine with Other Options

```bash
# Specific validators + diff mode
yard-lint lib/ --only Documentation/UndocumentedObjects --diff main

# Specific validators + JSON output
yard-lint lib/ --only Tags/TypeSyntax --format json

# Specific validators + coverage
yard-lint lib/ --only Documentation/UndocumentedObjects --stats
```

## Explaining a Validator

Not sure what a validator checks, or how to turn it off? Ask yard-lint directly with `--explain VALIDATOR` instead of opening the wiki. It prints the validator's default state, its configuration keys, a description, and Bad/Good examples - all sourced from the validator's own YARD documentation, so it never drifts from the code.

### Basic Usage

```bash
yard-lint --explain Tags/TypeSyntax
```

Output:

```
Tags/TypeSyntax
  Enabled by default: true
  Default severity:   warning
  Configuration keys: ValidatedTags

TypeSyntax validator

Validates YARD type syntax using YARD's TypesExplainer::Parser. This
validator ensures that type annotations can be properly parsed by YARD
and follow YARD's type specification format. This validator is enabled by default.

## Configuration

To disable this validator:

    Tags/TypeSyntax:
      Enabled: false

Examples:
  Bad - Invalid type syntax that YARD cannot parse
    # @param data [{String, Integer}] invalid hash syntax
    # @return [String]] extra closing bracket
    def process(data)
    end

  Good - Valid parseable YARD type syntax
    # @param data [Hash{String => Integer}] valid hash syntax
    # @return [String] correct bracket usage
    def process(data)
    end
```

`--explain` needs no config file or path - it exits immediately after printing. It takes a single validator name (the same `Category/Name` form used by `--only`).

### Discovering Validator Names

An unknown name produces "did you mean" suggestions and the full list of available validators - the same behaviour as `--only` - so the workflow is: list &rarr; explain &rarr; configure.

```bash
# Typo or unknown name lists every validator and suggests the closest match
yard-lint --explain Tags/TypeSyntx
# Error: Unknown validator(s):
#   Tags/TypeSyntx (did you mean: Tags/TypeSyntax?)
# ...
# Run `yard-lint --explain VALIDATOR` to see what a validator checks.
```

See the full catalog of validators on the [Validators](Validators) page.

## CLI Options Reference

Complete reference of all command-line options.

### Basic Options

```bash
yard-lint [options] PATH
```

| Option | Description |
|--------|-------------|
| `PATH` | Directory or file to lint (default: current directory) |

### Configuration Options

| Option | Description |
|--------|-------------|
| `-c`, `--config FILE` | Path to config file (default: `.yard-lint.yml`) |

Example:
```bash
yard-lint lib/ --config config/yard-lint.yml
```

### Output Options

| Option | Description |
|--------|-------------|
| `-f`, `--format FORMAT` | Output format: `text`, `json`, `quickfix`, or `sarif` (default: `text`) |
| `-q`, `--quiet` | Quiet mode (only show summary) |
| `--stats` | Show documentation coverage statistics |
| `--[no-]progress` | Show progress indicator (default: auto-detect TTY) |

Examples:
```bash
yard-lint lib/ --format json
yard-lint lib/ --format quickfix
yard-lint lib/ --format sarif
yard-lint lib/ --quiet
yard-lint lib/ --stats
yard-lint lib/ --no-progress  # Disable progress bar
```

An unrecognised `--format` value is rejected immediately, before any files are analyzed, so you get a fast error instead of waiting for a full run to finish.

### Input Options

| Option | Description |
|--------|-------------|
| `--stdin FILE` | Read file content from stdin; use FILE as the reported path |

Example:
```bash
cat lib/foo.rb | yard-lint --stdin lib/foo.rb
```

Useful for editor integrations and pre-commit hooks that pipe file content directly. The progress indicator is automatically disabled when reading from stdin.

### Coverage Options

| Option | Description |
|--------|-------------|
| `--min-coverage N` | Minimum documentation coverage required (0-100) |

Example:
```bash
yard-lint lib/ --min-coverage 80
```

### Diff Mode Options

| Option | Description |
|--------|-------------|
| `--diff [REF\|PATH]` | Lint only files changed since REF (default: `DiffMode/DefaultBaseRef`, else auto-detect main/master). A value that is not a resolvable ref but is an existing path (e.g. `--diff lib/`) is treated as the path to lint. |
| `--staged` | Lint only staged files |
| `--changed` | Lint only uncommitted files (staged, unstaged, and untracked) |

Examples:
```bash
yard-lint lib/ --diff
yard-lint lib/ --diff develop
yard-lint lib/ --staged
yard-lint lib/ --changed
```

### Validator Selection Options

| Option | Description |
|--------|-------------|
| `--only VALIDATORS` | Run only specified validators (comma-separated) |
| `--explain VALIDATOR` | Explain what a validator checks and how to configure it, then exit |

Examples:
```bash
yard-lint lib/ --only Tags/Order,Tags/TypeSyntax
yard-lint --explain Tags/TypeSyntax
```

See [Explaining a Validator](#explaining-a-validator) for sample output.

### Configuration Generation Options

| Option | Description |
|--------|-------------|
| `--init` | Generate `.yard-lint.yml` config file |
| `--update` | Update `.yard-lint.yml` with new validators |
| `--strict` | Generate strict config (use with `--init` or `--update`) |
| `--force` | Force overwrite when using `--init` |
| `--auto-gen-config` | Generate `.yard-lint-todo.yml` to silence existing violations |
| `--regenerate-todo` | Regenerate `.yard-lint-todo.yml` (overwrites existing) |
| `--check-todo` | Report `.yard-lint-todo.yml` entries that no longer match any offense (exits 1 when there are any) |
| `--exclude-limit N` | Min files before grouping into pattern (default: 15, use with `--auto-gen-config`) |

Examples:
```bash
yard-lint --init
yard-lint --init --strict
yard-lint --init --force
yard-lint --update
yard-lint --auto-gen-config
yard-lint --regenerate-todo
yard-lint --check-todo lib/
yard-lint --auto-gen-config --exclude-limit 10
```

See [Checking for Unused Entries](Incremental-Adoption#checking-for-unused-entries) for how `--check-todo` uses PATH and `--only`.

### Information Options

| Option | Description |
|--------|-------------|
| `-v`, `--version` | Show version |
| `-h`, `--help` | Show help message |

Examples:
```bash
yard-lint --version
yard-lint --help
```

## JSON Output Format

YARD-Lint can output results as JSON for integration with other tools.

### Enable JSON Output

```bash
yard-lint lib/ --format json
```

### JSON Schema

```json
{
  "offense_count": 45,
  "offenses": [
    {
      "severity": "warning",
      "name": "UndocumentedObjects",
      "validator": "Documentation/UndocumentedObjects",
      "message": "Missing documentation for method `save`",
      "location": "lib/user.rb",
      "location_line": 10
    }
  ]
}
```

**Fields**:

| Field | Type | Description |
|-------|------|-------------|
| `offense_count` | Integer | Total number of offenses |
| `offenses` | Array | Array of offense objects |
| `offenses[].severity` | String | `"error"`, `"warning"`, or `"convention"` |
| `offenses[].name` | String | Short offense name (e.g. `"UndocumentedObjects"`) |
| `offenses[].validator` | String | Full validator config key (e.g. `"Documentation/UndocumentedObjects"`) |
| `offenses[].message` | String | Human-readable offense description |
| `offenses[].location` | String | Absolute file path |
| `offenses[].location_line` | Integer | Line number within the file |

### Use Cases

**1. CI Integration**:
```bash
# Save report
yard-lint lib/ --format json > report.json

# Parse in CI script
jq '.summary.total_offenses' report.json
```

**2. Custom Reporting**:
```bash
# Extract errors only
yard-lint lib/ --format json | jq '.offenses[] | select(.severity == "error")'
```

**3. Metrics Tracking**:
```bash
# Track offense count over time
yard-lint lib/ --format json | jq '.offense_count' >> offense-history.txt
```

**4. Integration with Other Tools**:
```bash
# Convert to different format
yard-lint lib/ --format json | python convert-to-sonarqube.py
```

## SARIF Output Format

`--format sarif` emits [SARIF 2.1.0](https://sarifweb.azurewebsites.net/), the JSON format GitHub code scanning and most result aggregators ingest. Uploading it makes yard-lint offenses appear as annotations in the pull request "Files changed" view and in the repository Security tab, instead of being buried in CI logs.

```bash
yard-lint --format sarif lib/ > yard-lint.sarif
```

### What the SARIF contains

- **Rules** (`runs[].tool.driver.rules`): one entry per validator that produced an offense, with its `id` (e.g. `Documentation/UndocumentedObjects`), a `helpUri` to the [Validators](Validators) page, its default level, and short/full descriptions taken from the validator's own YARD documentation.
- **Results** (`runs[].results`): one per offense, with the message, a repository-relative artifact path, and the line.
- **Severity mapping**: `error` → error, `warning` → warning, `convention` → note. (`never`-severity, report-only offenses map to SARIF `none`.)
- **Stable fingerprints**: each result carries a line-independent `partialFingerprints` value, so GitHub tracks the same offense across commits instead of closing and reopening the alert when unrelated lines shift above it.

Artifact paths are emitted repository-relative, so run yard-lint from the repository root for GitHub to map offenses onto your files.

### GitHub Actions

Generate the file and upload it with `github/codeql-action/upload-sarif`:

```yaml
- name: Run yard-lint
  run: bundle exec yard-lint --format sarif lib/ > yard-lint.sarif
  continue-on-error: true   # let the upload run even when offenses are found

- name: Upload SARIF
  uses: github/codeql-action/upload-sarif@v3
  with:
    sarif_file: yard-lint.sarif
```

Offenses then show up under the repository's **Security → Code scanning** alerts and inline on pull requests.

## Output Formatting

### Text Output (Default)

```
lib/user.rb:10: [warning] Missing documentation for method 'save'
lib/user.rb:15: [error] Unknown tag @params (did you mean '@param'?)
lib/order.rb:5: [convention] Tags are not in the correct order

120 files inspected, 18 offenses detected
```

### Quickfix Format

Compatible with Vim's `:cfile` / `:compiler` and Emacs `compilation-mode`. Each offense is a single line in the format:

```
file:line: CHAR: Validator/Name: message
```

Where `CHAR` is `E` (error), `W` (warning), or `C` (convention).

```bash
yard-lint lib/ --format quickfix
```

Output:
```
lib/user.rb:10: W: Documentation/UndocumentedObjects: Missing documentation for `save`
lib/user.rb:15: E: Warnings/UnknownTag: Unknown tag @params (did you mean '@param'?)
lib/order.rb:5: C: Tags/Order: Tags are not in the correct order
```

**Vim integration**:
```vim
" In your vimrc or a project-local .vimrc:
set makeprg=bundle\ exec\ yard-lint\ --format\ quickfix\ %
set errorformat=%f:%l:\ %t:\ %m
```

**Emacs integration**:
```elisp
(setq compilation-error-regexp-alist-alist
  '((yard-lint "^\\(.*\\):\\([0-9]+\\): [EWC]: " 1 2)))
```

Progress indicator is automatically suppressed in quickfix mode so the output is machine-parseable.

### Quiet Mode

```bash
yard-lint lib/ --quiet
```

Output:
```
120 files inspected, 18 offenses detected
```

### With Statistics

```bash
yard-lint lib/ --stats
```

Output:
```
lib/user.rb:10: [warning] Missing documentation for method 'save'
...

Documentation Coverage: 85.5%
  Total objects:      120
  Documented:         102
  Undocumented:       18

120 files inspected, 18 offenses detected
```

### Progress Indicator

By default, shows progress bar on TTY:

```
Linting files: ████████████░░░░░░░░ 60% (72/120)
```

Disable with `--no-progress`:

```bash
yard-lint lib/ --no-progress
```

## Exit Codes

YARD-Lint uses exit codes to indicate success or failure.

### Exit Code Meanings

| Exit Code | Meaning |
|-----------|---------|
| `0` | Success (no offenses above threshold) |
| `1` | Failure (offenses found, coverage below minimum, or unused `.yard-lint-todo.yml` entries with `--check-todo`) |

**Note on unparseable files**: a Ruby file YARD cannot parse is reported by `Warnings/SyntaxError` (severity `error`), so it counts toward the exit code under every `FailOnSeverity` except `never`. A run no longer exits `0` over code that does not even parse. When a minimum coverage is required but coverage cannot be determined (e.g. the `yard` stats subprocess failed), the run also fails safe rather than reporting a misleading 100%.

### Controlling Exit Behavior

Use `FailOnSeverity` to control when YARD-Lint exits with error:

```yaml
# .yard-lint.yml
AllValidators:
  FailOnSeverity: warning  # error, warning, convention, or never
```

| Setting | Exits 1 on... |
|---------|---------------|
| `error` | Errors only |
| `warning` | Errors and warnings |
| `convention` | Errors, warnings, and conventions |
| `never` | Never (always exit 0, even with offenses) |

### Examples

```bash
# Exit 1 on warnings and above (default)
yard-lint lib/
echo $?  # 1 if any warnings or errors found

# Exit 1 only on errors
yard-lint lib/ --config config/errors-only.yml
echo $?  # 1 only if errors found
```

```yaml
# config/errors-only.yml
AllValidators:
  FailOnSeverity: error
```

### CI/CD Usage

```yaml
# GitHub Actions
- name: Run YARD-Lint
  run: bundle exec yard-lint lib/
  # Job fails if exit code is 1
```

```bash
# Shell script
if ! bundle exec yard-lint lib/; then
  echo "Documentation violations found"
  exit 1
fi
```

## See Also

- [Configuration](Configuration) - Configure validators and global settings
- [Validators](Validators) - Complete validator reference
- [Diff Mode](Diff-Mode) - Lint only changed files
- [CI/CD Integration](CI-CD-Integration) - Use in CI pipelines
