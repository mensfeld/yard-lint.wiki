# Configuration

YARD-Lint is configured via a `.yard-lint.yml` file (similar to `.rubocop.yml`). This guide covers all configuration options and patterns.

## Table of Contents

- [Configuration File](#configuration-file)
- [Configuration Discovery](#configuration-discovery)
- [Configuration Inheritance](#configuration-inheritance)
- [Configuration Validation](#configuration-validation)
- [Global Settings](#global-settings)
- [Per-Validator Configuration](#per-validator-configuration)
- [Per-Validator Exclusions](#per-validator-exclusions)
- [Per-Validator YARD Options](#per-validator-yard-options)
- [Quick Configuration Examples](#quick-configuration-examples)

## Configuration File

Create a `.yard-lint.yml` file in your project root:

```yaml
# .yard-lint.yml
# Global settings for all validators
AllValidators:
  # YARD command-line options (applied to all validators by default)
  YardOptions:
    - --private
    - --protected

  # Global file exclusion patterns
  Exclude:
    - '\.git'
    - 'vendor/**/*'
    - 'node_modules/**/*'
    - 'spec/**/*'

  # Exit code behavior (error, warning, convention, never)
  FailOnSeverity: warning

  # Minimum documentation coverage percentage (0-100)
  MinCoverage: 80.0

  # Diff mode settings
  DiffMode:
    # Default base ref for --diff (auto-detects main/master if not specified)
    DefaultBaseRef: ~

# Individual validator configuration
Documentation/UndocumentedObjects:
  Description: 'Checks for classes, modules, and methods without documentation.'
  Enabled: true
  Severity: warning
  # List of methods to exclude from validation
  # Supports three patterns:
  #   - Exact names: 'method_name' (excludes all methods with this name)
  #   - Arity notation: 'method_name/N' (excludes only if method has N parameters)
  #   - Regex patterns: '/pattern/' (excludes methods matching the regex)
  ExcludedMethods:
    - 'initialize/0'  # Exclude only parameter-less initialize (default)
    - '/^_/'          # Exclude private methods (by convention)

Documentation/UndocumentedMethodArguments:
  Description: 'Checks for method parameters without @param tags.'
  Enabled: true
  Severity: warning
  # Match each parameter to a @param tag by name (default). false = count-only.
  CheckParameterNames: true
  # Opt-in: skip methods with no documentation at all (left to UndocumentedObjects).
  SkipFullyUndocumented: false

Documentation/UndocumentedBooleanMethods:
  Description: 'Checks that question mark methods document their boolean return.'
  Enabled: true
  Severity: warning

Tags/Order:
  Description: 'Enforces consistent ordering of YARD tags.'
  Enabled: true
  Severity: convention
  EnforcedOrder:
    - param
    - option
    - yield
    - yieldparam
    - yieldreturn
    - return
    - raise
    - see
    - example
    - note
    - todo

Tags/InvalidTypes:
  Description: 'Validates type definitions in @param, @return, @option tags.'
  Enabled: true
  Severity: warning
  ValidatedTags:
    - param
    - option
    - return
  ExtraTypes:
    - CustomType
    - MyType
  # Opt-in: flag CamelCase types that are not loaded constants nor defined in the
  # analyzed codebase (catches typos like `Strng`). Strict template enables this.
  StrictConstantNames: false

Tags/TypeSyntax:
  Description: 'Validates YARD type syntax using YARD parser.'
  Enabled: true
  Severity: warning
  ValidatedTags:
    - param
    - option
    - return
    - yieldreturn

Tags/MeaninglessTag:
  Description: 'Detects @param/@option tags on classes, modules, or constants.'
  Enabled: true
  Severity: warning
  CheckedTags:
    - param
    - option
  InvalidObjectTypes:
    - class
    - module
    - constant

Tags/CollectionType:
  Description: 'Validates Hash and Array collection syntax consistency.'
  Enabled: true
  Severity: convention
  ValidatedTags:
    - param
    - option
    - return
    - yieldreturn
    - yieldparam
    - raise
  # EnforcedStyle: 'long' (Hash{K => V}, Array<String>)
  #                or 'short' ({K => V}, <String>)
  EnforcedStyle: long

Tags/TagTypePosition:
  Description: 'Validates type annotation position in tags.'
  Enabled: true
  Severity: convention
  CheckedTags:
    - param
    - option
  # EnforcedStyle: 'type_after_name' (YARD standard: @param name [Type])
  #                or 'type_first' (@param [Type] name)
  EnforcedStyle: type_after_name

Tags/ApiTags:
  Description: 'Enforces @api tags on public objects.'
  Enabled: false  # Opt-in validator
  Severity: warning
  AllowedApis:
    - public
    - private
    - internal

Tags/OptionTags:
  Description: 'Requires @option tags for methods with options parameters.'
  Enabled: true
  Severity: warning

# Warnings validators - catches YARD parser errors
Warnings/SyntaxError:
  Description: 'Detects Ruby files YARD cannot parse (syntax errors).'
  Enabled: true
  Severity: error

Warnings/UnknownTag:
  Description: 'Detects unknown YARD tags.'
  Enabled: true
  Severity: error

Warnings/UnknownDirective:
  Description: 'Detects unknown YARD directives.'
  Enabled: true
  Severity: error

Warnings/InvalidTagFormat:
  Description: 'Detects malformed tag syntax.'
  Enabled: true
  Severity: error

Warnings/InvalidDirectiveFormat:
  Description: 'Detects malformed directive syntax.'
  Enabled: true
  Severity: error

Warnings/DuplicatedParameterName:
  Description: 'Detects duplicate @param tags.'
  Enabled: true
  Severity: error

Warnings/UnknownParameterName:
  Description: 'Detects @param tags for non-existent parameters.'
  Enabled: true
  Severity: error

Semantic/AbstractMethods:
  Description: 'Ensures @abstract methods do not have real implementations.'
  Enabled: true
  Severity: warning
```

## Configuration Discovery

YARD-Lint automatically searches for `.yard-lint.yml` in:
1. Current directory
2. Parent directories, up to the filesystem root (the search does not stop at the git root)

The first file found is used.

You can specify a different config file:

```bash
yard-lint lib/ --config path/to/config.yml
```

## Configuration Inheritance

Share configurations across projects using inheritance (like RuboCop):

### Inherit from Local Files

```yaml
# Inherit from local files
inherit_from:
  - .yard-lint-todo.yml  # Generated by --auto-gen-config
  - ../.yard-lint.yml    # Parent directory config

# Your project-specific overrides
Documentation/UndocumentedObjects:
  Exclude:
    - 'lib/legacy/**/*'
```

### Inherit from Gems

```yaml
# Inherit from gems (company style guide)
inherit_gem:
  my-company-style: .yard-lint.yml

# Your project-specific overrides
AllValidators:
  Exclude:
    - 'vendor/**/*'
```

### Inheritance Behavior

- Settings from inherited files are merged
- Local settings override inherited settings
- Array values are replaced (not merged)
- Hash values are deep-merged

## Configuration Validation

YARD-Lint automatically validates your configuration file **before** processing any files. This catches typos and invalid settings early with helpful error messages.

### What Gets Validated

- **Validator names exist**: Prevents typos like `UndocumentedMethod` instead of `Documentation/UndocumentedObjects`
- **Severity levels are valid**: Must be `error`, `warning`, `convention`, or `never`
- **Boolean values**: `Enabled` must be `true` or `false` (not a string such as `"yes"` or a number such as `1`)
- **Category settings**: A category accepts only `Enabled` (`true` or `false`), `Severity` and `Exclude` (an array); any other key is rejected
- **Global settings**: Validates `AllValidators` section options
- **Validator-specific options**: Checks that configuration keys match validator's supported options
- **Numeric ranges**: Settings like `MinCoverage` must be 0-100

### Validation Error Examples

#### Invalid Validator Name

```bash
$ cat .yard-lint.yml
UndocumentedMethod:  # Missing category prefix
  Enabled: true

$ yard-lint lib/
Configuration Error:
Invalid configuration detected:
  Unknown validator: 'UndocumentedMethod'
    See https://github.com/mensfeld/yard-lint/wiki/Validators for all available validators
```

#### Typo in Severity Level

```bash
$ cat .yard-lint.yml
Documentation/UndocumentedObjects:
  Severity: erro  # Typo

$ yard-lint lib/
Configuration Error:
Invalid configuration detected:
  Invalid Severity for Documentation/UndocumentedObjects: 'erro'
    Valid values: error, warning, convention, never
    Did you mean: error?
```

#### Invalid Boolean Value

```bash
$ cat .yard-lint.yml
Documentation/UndocumentedObjects:
  Enabled: "yes"  # Should be true/false

$ yard-lint lib/
Configuration Error:
Invalid configuration detected:
  Invalid Enabled value for Documentation/UndocumentedObjects: 'yes'
    Must be true or false
```

#### Invalid MinCoverage Range

```bash
$ cat .yard-lint.yml
AllValidators:
  MinCoverage: 150  # Out of range

$ yard-lint lib/
Configuration Error:
Invalid configuration detected:
  Invalid MinCoverage: '150'
    Must be a number between 0 and 100
```

#### Unknown Category Key

```bash
$ cat .yard-lint.yml
Documentation:
  Enabeld: false  # Typo

$ yard-lint lib/
Configuration Error:
Invalid configuration detected:
  Unknown configuration key for category Documentation: 'Enabeld'
    Valid keys: Enabled, Exclude, Severity
    Did you mean: Enabled?
```

### Smart Suggestions

Configuration validation uses the `did_you_mean` gem to provide intelligent suggestions:

- Unknown validator names suggest similar validators
- Misspelled severity levels suggest correct values
- Misspelled category keys suggest correct keys
- Invalid option names suggest correct option names

This prevents silent failures and saves debugging time.

## Global Settings

Configure behavior for all validators using the `AllValidators` section:

### Available Global Options

| Option | Description | Default | Type |
|--------|-------------|---------|------|
| `YardOptions` | YARD command-line options applied to all validators (e.g., `--private`, `--protected`). Can be overridden per-validator. | `[]` | Array of strings |
| `Exclude` | File patterns to exclude from all validators. Setting it replaces the default patterns; it does not add to them. Per-validator exclusions are additive. Patterns are relative to the config file's directory (see [Pattern Base Directory](#pattern-base-directory)). | `['\.git', 'vendor/**/*', 'node_modules/**/*', 'spec/**/*', 'test/**/*', 'features/**/*', 'tmp/**/*', 'log/**/*', 'coverage/**/*', '.bundle/**/*', 'db/schema.rb', 'db/migrate/**/*', 'public/assets/**/*', 'public/packs/**/*', 'public/system/**/*', 'pkg/**/*', 'doc/**/*', '.yardoc/**/*', 'config/initializers/**/*', 'config/environments/**/*']` | Array of glob patterns |
| `FailOnSeverity` | Exit with error code for this severity level and above | `warning` | `error`, `warning`, `convention`, or `never` |
| `MinCoverage` | Minimum documentation coverage percentage required | `0.0` | Float (0-100) |
| `DiffMode/DefaultBaseRef` | Default base ref for `--diff` (used before auto-detecting main/master; also lets `--diff` work on repos that have neither) | `nil` | String or nil |

### Example: Global Configuration

```yaml
AllValidators:
  # Check private and protected methods
  YardOptions:
    - --private
    - --protected

  # Exclude test files and vendor code
  Exclude:
    - 'spec/**/*'
    - 'test/**/*'
    - 'vendor/**/*'
    - 'node_modules/**/*'

  # Fail CI on warnings (not just errors)
  FailOnSeverity: warning

  # Require 80% documentation coverage
  MinCoverage: 80.0

  # Use 'develop' as default branch for --diff
  DiffMode:
    DefaultBaseRef: develop
```

## Per-Validator Configuration

Each validator can be configured independently:

```yaml
ValidatorName:
  Enabled: true                # Enable/disable this validator
  Severity: warning            # Override severity level
  Description: 'What it does'  # Self-documenting (optional)
  Exclude: []                  # Validator-specific exclusions
  YardOptions: []              # Validator-specific YARD options
  # ... validator-specific options
```

### Common Validator Options

- `Enabled`: `true` or `false`
- `Severity`: `error`, `warning`, `convention`, or `never`
- `Exclude`: Array of glob patterns (additive with global exclusions)
- `YardOptions`: Array of YARD CLI options (overrides global YardOptions)

### Validator-Specific Options

Each validator may have additional options. See [Validators](Validators) for details on each validator's options.

### Category-Level Configuration

You can set `Enabled`, `Severity` or `Exclude` for an entire category (department) of validators with a single key. A category key is the prefix before the `/` in a validator name — `Documentation`, `Tags`, `Warnings`, or `Semantic`. `Enabled`, `Severity` and `Exclude` are the only settings a category accepts: `Enabled` must be `true` or `false` (a string such as `"false"` or an empty value is rejected), and any other setting fails [configuration validation](#configuration-validation):

```yaml
# Turn off every Documentation/* validator at once
Documentation:
  Enabled: false
```

An explicit per-validator setting always takes precedence over the category-level one, so you can disable a whole category and re-enable a single member:

```yaml
Tags:
  Enabled: false      # disable all Tags/* validators

Tags/InvalidTypes:
  Enabled: true       # ...except this one
```

#### Category-Level Severity

The same cascade applies to `Severity`: a category-level `Severity` sets the severity for every validator in that department. The resolution order (highest priority first) is:

1. an explicit per-validator `Severity`
2. a category-level `Severity`
3. the validator's built-in default `Severity`
4. the global `warning` default

```yaml
# Make every Tags/* offense an error...
Tags:
  Severity: error

# ...except Tags/Order, which stays a convention
Tags/Order:
  Severity: convention
```

Valid severities are `error`, `warning`, `convention`, and `never`; an invalid category `Severity` is rejected with the same error as a per-validator one. Combine this with the global [`FailOnSeverity`](#global-settings) to control which departments can fail the build. Note that `Severity: never` on a category makes its offenses report-only: they are still listed (as `[C]`), but they never fail the build.

#### Category-Level Exclude

A category-level `Exclude` skips the matching files for every validator in that department. It is combined with each validator's own `Exclude` (it is not replaced by it), so a validator that sets its own `Exclude` still skips its category's files:

```yaml
# Skip generated code for every Documentation/* validator...
Documentation:
  Exclude:
    - 'lib/generated/**/*'

# ...and skip legacy code for this validator only
Documentation/UndocumentedObjects:
  Exclude:
    - 'lib/legacy/**/*'
```

Here `Documentation/UndocumentedObjects` skips both `lib/generated/` and `lib/legacy/`, while the other `Documentation/*` validators skip only `lib/generated/`. A category `Exclude` must be an array; any other value is rejected by [configuration validation](#configuration-validation). Its patterns use the same base as every other `Exclude` (see [Pattern Base Directory](#pattern-base-directory)).

## Per-Validator Exclusions

Exclude specific files from individual validators while still checking them with other validators.

### Use Case: Skip Type Checking in Legacy Code

```yaml
# .yard-lint.yml
AllValidators:
  Exclude:
    - 'vendor/**/*'

# Exclude legacy files from type validation only
Tags/InvalidTypes:
  Exclude:
    - 'lib/legacy/**/*'
    - 'lib/deprecated/*.rb'

# But still check for undocumented methods in those files
Documentation/UndocumentedObjects:
  Enabled: true
```

### Use Case: Different Rules for Different Directories

```yaml
# Strict documentation for public API
Documentation/UndocumentedMethodArguments:
  Enabled: true
  Exclude:
    - 'lib/internal/**/*'
    - 'spec/**/*'

# But enforce @api tags everywhere
Tags/ApiTags:
  Enabled: true
  Exclude:
    - 'spec/**/*'  # Only exclude specs
```

### How It Works

1. **Global exclusions** (in `AllValidators/Exclude`) apply to ALL validators
2. **Category exclusions** (in a category's `Exclude`, e.g. `Documentation`) apply to every validator in that category - see [Category-Level Exclude](#category-level-exclude)
3. **Per-validator exclusions** (in each validator's `Exclude`) apply ONLY to that validator
4. All types of exclusions work together - a file must pass every filter to be checked

### Supported Glob Patterns

- `**/*` - Recursive match (all files in subdirectories)
- `*.rb` - Simple wildcard
- `lib/foo/*.rb` - Directory with wildcard
- `**/test_*.rb` - Recursive with prefix match

### Pattern Base Directory

`Exclude` patterns at every level (global, category, per-validator and `.yard-lint-todo.yml`) are relative to the directory of the loaded config file (`.yard-lint.yml` or the file given with `--config`; the current directory without one), whatever PATH or directory you run yard-lint from. So `yard-lint lib/` and `cd lib && yard-lint .` skip the same files. A file outside that directory is matched as `../...` (with `--config config/yard-lint.yml`, write `../lib/generated/**/*`); absolute patterns also work.

## Per-Validator YARD Options

Override YARD command-line options for specific validators:

### Use Case: Check All Methods for Formatting, Only Public for Documentation

```yaml
AllValidators:
  # Default: only parse public methods
  YardOptions: []

# Check all methods (including private) for tag order
Tags/Order:
  YardOptions:
    - --private
    - --protected

# But only require documentation for public methods
Documentation/UndocumentedObjects:
  YardOptions: []  # Only public methods (default)
```

This allows you to:
- Enforce correct tag formatting on **all** methods
- Only require documentation on **public** methods

### Available YARD Options

Common YARD options you can use:

- `--private` - Parse private methods
- `--protected` - Parse protected methods
- `--no-public` - Don't parse public methods (rarely used)

## Quick Configuration Examples

### Minimal Configuration

```yaml
# Only enable essential validators
Documentation/UndocumentedObjects:
  Enabled: true
  Severity: warning

Tags/TypeSyntax:
  Enabled: true
  Severity: warning
```

### Strict Configuration

```yaml
# All errors, 100% coverage
AllValidators:
  FailOnSeverity: error
  MinCoverage: 100.0

# Enable all validators at error level
Documentation/UndocumentedObjects:
  Severity: error

Documentation/UndocumentedMethodArguments:
  Severity: error

Tags/InvalidTypes:
  Severity: error
```

### Legacy Codebase Configuration

```yaml
# Inherit from todo file
inherit_from:
  - .yard-lint-todo.yml

# Only enforce on new code
AllValidators:
  DiffMode:
    DefaultBaseRef: main
```

### Exclude Specific Methods

```yaml
Documentation/UndocumentedObjects:
  ExcludedMethods:
    - 'initialize/0'       # Parameter-less constructors
    - '/^_/'               # Private methods (convention)
    - 'to_s'               # String conversion
    - 'inspect'            # Object inspection
```

### Custom Type Definitions

```yaml
Tags/InvalidTypes:
  ExtraTypes:
    - MyCustomType
    - CompanyNamespace::CustomType
    - ThirdPartyGem::Type
```

### Custom Tag Order

```yaml
Tags/Order:
  EnforcedOrder:
    - deprecated
    - api
    - param
    - option
    - yield
    - yieldparam
    - return
    - raise
    - see
    - example
    - note
```

## See Also

- [Validators](Validators) - Complete validator reference
- [Incremental Adoption](Incremental-Adoption) - Using `--auto-gen-config`
- [Troubleshooting](Troubleshooting) - Configuration errors and solutions
