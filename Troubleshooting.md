# Troubleshooting

Common issues and solutions when using YARD-Lint.

## Table of Contents

- [Installation Issues](#installation-issues)
- [Configuration Errors](#configuration-errors)
- [Git and Diff Mode Issues](#git-and-diff-mode-issues)
- [Performance Problems](#performance-problems)
- [False Positives](#false-positives)
- [CI/CD Issues](#cicd-issues)
- [Common Error Messages](#common-error-messages)
- [FAQ](#faq)

## Installation Issues

### "Command not found: yard-lint"

**Problem**: Running `yard-lint` shows "command not found".

**Cause**: Gem executable not in `$PATH`.

**Solutions**:

1. Use `bundle exec`:
```bash
bundle exec yard-lint lib/
```

2. Install binstubs:
```bash
bundle binstubs yard-lint
./bin/yard-lint lib/
```

3. Add bundler bin to PATH:
```bash
export PATH="./bin:$PATH"
yard-lint lib/
```

### "Cannot load such file -- yard/lint"

**Problem**: Ruby can't find the YARD-Lint gem.

**Cause**: Gem not installed in current Ruby environment.

**Solutions**:

1. Install gem:
```bash
bundle install
```

2. Check which Ruby you're using:
```bash
which ruby
ruby --version
rbenv versions  # or rvm list
```

3. Install for correct Ruby:
```bash
gem install yard-lint
```

### Version Conflicts

**Problem**: Bundler reports conflicting gem versions.

**Cause**: YARD-Lint dependencies conflict with other gems.

**Solutions**:

1. Update bundle:
```bash
bundle update yard-lint
```

2. Check dependency constraints in Gemfile:
```ruby
gem 'yard-lint', '~> 1.0'  # Allow patch updates
```

3. Use dependency resolution:
```bash
bundle update --conservative yard-lint
```

## Configuration Errors

### "Unknown validator: 'ValidatorName'"

**Problem**: Configuration references validator that doesn't exist.

**Error Example**:
```
Configuration Error:
Invalid configuration detected:
  Unknown validator: 'UndocumentedMethod'
    See https://github.com/mensfeld/yard-lint/wiki/Validators for all available validators
```

**Cause**: Typo in validator name or missing category prefix.

**Solutions**:

1. Check validator name spelling:
```yaml
# Wrong:
UndocumentedMethod:
  Enabled: true

# Right:
Documentation/UndocumentedObjects:
  Enabled: true
```

2. See the [Validators](Validators) reference for the complete list of validator names (the same link YARD-Lint prints in the error message).

### "Invalid Severity: 'value'"

**Problem**: Invalid severity level in configuration.

**Error Example**:
```
Configuration Error:
Invalid configuration detected:
  Invalid Severity for Documentation/UndocumentedObjects: 'erro'
    Valid values: error, warning, convention, never
    Did you mean: error?
```

**Cause**: Typo in severity level.

**Solutions**:

Valid severity values:
```yaml
Documentation/UndocumentedObjects:
  Severity: error       # ✓
  Severity: warning     # ✓
  Severity: convention  # ✓
  Severity: never       # ✓
  Severity: erro        # ✗ Invalid
```

### "Invalid Enabled value: 'yes'"

**Problem**: Using string instead of boolean for `Enabled`.

**Error Example**:
```
Configuration Error:
Invalid configuration detected:
  Invalid Enabled value for Documentation/UndocumentedObjects: 'yes'
    Must be true or false
```

**Cause**: `Enabled` must be `true` or `false`, not a string such as `"yes"` or a number such as `1`.

**Solutions**:

```yaml
# Wrong:
Documentation/UndocumentedObjects:
  Enabled: "yes"  # ✗
  Enabled: "true" # ✗

# Right:
Documentation/UndocumentedObjects:
  Enabled: true  # ✓
  Enabled: false # ✓
```

### Configuration File Not Found

**Problem**: The file given with `--config` does not exist. YARD-Lint stops with exit code 1.

**Error Example**:
```
Configuration Error: Config file not found: config/yard-lint.yml
```

**Cause**: The `--config` path is wrong. A relative path is resolved from the current directory. This error comes only from `--config`: without it, YARD-Lint searches for `.yard-lint.yml` in the current directory and its parents and uses the first file found. If it finds none, it runs with the default configuration and shows no error (see [Configuration Discovery](Configuration#configuration-discovery)).

**Solutions**:

1. Check the path you pass to `--config`:
```bash
ls -la config/yard-lint.yml
```

2. Fix the path, or run from the directory that the relative path starts from:
```bash
yard-lint lib/ --config config/yard-lint.yml
```

3. Remove `--config` to use the `.yard-lint.yml` found by discovery, or generate one in the current directory:
```bash
yard-lint --init
```

### Invalid YAML Syntax

**Problem**: Configuration file has YAML syntax errors.

**Error Example**:
```
Configuration Error:
Invalid YAML in /path/to/project/.yard-lint.yml: (/path/to/project/.yard-lint.yml): mapping values are not allowed in this context at line 3 column 12
```

**Cause**: YAML formatting errors.

**Solutions**:

1. Validate YAML syntax online: [yamllint.com](https://www.yamllint.com/)

2. Common YAML mistakes:
```yaml
# Wrong: Inconsistent indentation
Documentation/UndocumentedObjects:
  Enabled: true
   Severity: warning

# Right: Consistent 2-space indentation
Documentation/UndocumentedObjects:
  Enabled: true
  Severity: warning

# Wrong: Unquoted pattern that starts with *
AllValidators:
  Exclude:
    - **/vendor/**

# Right: Quoted pattern
AllValidators:
  Exclude:
    - '**/vendor/**'
```

The inconsistent indentation gives the error shown above. The unquoted pattern gives:
```
Configuration Error:
Invalid YAML in /path/to/project/.yard-lint.yml: (/path/to/project/.yard-lint.yml): did not find expected alphabetic or numeric character while scanning an alias at line 3 column 7
```

3. A missing space after a colon is valid YAML, so it gives no YAML error. YAML reads `Enabled:true` as a string, and YARD-Lint reports a configuration error instead:
```yaml
# Wrong: Missing space after colon
Documentation/UndocumentedObjects:
  Enabled:true

# Right: Space after colon
Documentation/UndocumentedObjects:
  Enabled: true
```

```
Configuration Error:
Invalid configuration detected:
  Invalid configuration for validator 'Documentation/UndocumentedObjects': expected a Hash, got String
```

## Git and Diff Mode Issues

### "fatal: bad revision 'main'"

**Problem**: Git ref doesn't exist.

**Error Example**:
```bash
yard-lint lib/ --diff main
fatal: bad revision 'main'
```

**Cause**: Branch `main` doesn't exist locally.

**Solutions**:

1. Fetch the branch:
```bash
git fetch origin main
yard-lint lib/ --diff origin/main
```

2. Use existing branch:
```bash
git branch -a  # List all branches
yard-lint lib/ --diff master  # or develop, etc.
```

3. Let YARD-Lint auto-detect:
```bash
yard-lint lib/ --diff  # Auto-detects main/master
```

### "No files to lint" in Diff Mode

**Problem**: Diff mode finds no files.

**Cause**: No Ruby files changed since specified ref.

**Solutions**:

This is normal if you haven't changed any `.rb` files. To verify:

```bash
# Check what files changed
git diff --name-only main

# Check Ruby files specifically
git diff --name-only main | grep '\.rb$'
```

### GitHub Actions: "unknown revision"

**Problem**: CI fails with "unknown revision 'origin/main...HEAD'".

**Error in CI**:
```
fatal: bad revision 'origin/main...HEAD'
```

**Cause**: Shallow clone missing git history.

**Solutions**:

Add `fetch-depth: 0` to checkout action:

```yaml
# Wrong:
- uses: actions/checkout@v4

# Right:
- uses: actions/checkout@v4
  with:
    fetch-depth: 0  # Get full history for --diff
```

### Diff Mode Includes Deleted Files

**Problem**: `--diff` tries to lint files that were deleted.

**Behavior**: YARD-Lint automatically skips files that don't exist.

**No action needed**: This is handled automatically.

## Performance Problems

### Slow on Large Codebases

**Problem**: YARD-Lint is slow on large projects (10,000+ files).

**Solutions**:

1. **Use diff mode** to check only changed files:
```bash
yard-lint lib/ --diff main  # Much faster
```

2. **Exclude unnecessary directories**:
```yaml
# .yard-lint.yml
AllValidators:
  Exclude:
    - 'vendor/**/*'
    - 'node_modules/**/*'
    - 'spec/**/*'
    - 'test/**/*'
```

3. **Disable expensive validators**:
```yaml
# Disable opt-in validators
Tags/ExampleStyle:
  Enabled: false  # RuboCop on examples is slow

Tags/TagGroupSeparator:
  Enabled: false
```

4. **Use `--only` for specific checks**:
```bash
# Only run fast validators
yard-lint lib/ --only Tags/TypeSyntax,Tags/Order
```

5. **Disable progress indicator**:
```bash
yard-lint lib/ --no-progress
```

### High Memory Usage

**Problem**: YARD-Lint uses too much memory.

**Cause**: YARD parser keeps ASTs in memory.

**Solutions**:

1. Process directories separately:
```bash
yard-lint lib/models/
yard-lint lib/services/
yard-lint lib/controllers/
```

2. Use diff mode:
```bash
yard-lint lib/ --diff main
```

3. Increase system memory or use swap.

### Tags/ExampleStyle is Slow

**Problem**: `Tags/ExampleStyle` validator takes too long.

**Cause**: Running RuboCop on every example is expensive.

**Solutions**:

1. Disable for most files:
```yaml
Tags/ExampleStyle:
  Enabled: true
  Exclude:
    - 'lib/internal/**/*'
    - 'spec/**/*'
```

2. Only enable for public API:
```yaml
Tags/ExampleStyle:
  Enabled: false  # Disabled by default

# Then enable selectively
# @example (style checked)
```

3. Use faster linter:
```yaml
Tags/ExampleStyle:
  Linter: standard  # Often faster than rubocop
```

## False Positives

### "Unknown tag" for Valid YARD Tag

**Problem**: YARD-Lint reports unknown tag that's valid.

**Cause**: Tag might be from YARD plugin or custom tag.

**Solutions**:

1. Check if tag is actually valid:
   - See [YARD tag list](https://rubydoc.info/gems/yard/file/docs/Tags.md)

2. Disable validator for that file:
```yaml
Warnings/UnknownTag:
  Exclude:
    - 'lib/file_with_custom_tags.rb'
```

3. If it's a common false positive, report issue on GitHub.

### "Invalid type" for Valid Class

**Problem**: YARD-Lint reports type as invalid but class exists.

**Cause**: Class not loaded in YARD-Lint's runtime.

**Solutions**:

1. Add to `ExtraTypes`:
```yaml
Tags/InvalidTypes:
  ExtraTypes:
    - MyCustomClass
    - Company::NamespacedClass
```

2. Check class name spelling:
```ruby
# Make sure class name matches exactly
# @param user [MyClass] not [myClass] or [Myclass]
```

### `StrictConstantNames` Flags a Type Defined in a Dependency

**Problem**: After enabling `Tags/InvalidTypes: StrictConstantNames: true` (or using the strict template), a type that is real — but defined only in an un-analyzed gem — is reported.

**Cause**: `StrictConstantNames` flags CamelCase types that are neither loaded Ruby constants nor defined in *your* analyzed codebase. Types living only in dependencies you don't analyze can't be resolved.

**Solutions**:

1. Add the type(s) to `ExtraTypes`:
```yaml
Tags/InvalidTypes:
  StrictConstantNames: true
  ExtraTypes:
    - Faraday::Response
    - Dry::Monads::Result
```

2. Or leave `StrictConstantNames: false` (the default) if your project documents many dependency types.

### Method Excluded but Still Reported

**Problem**: Method in `ExcludedMethods` but still shows violations.

**Cause**: Pattern doesn't match method signature.

**Solutions**:

1. Check arity notation:
```yaml
# Excludes initialize with ANY parameters:
ExcludedMethods:
  - 'initialize'

# Excludes ONLY parameter-less initialize:
ExcludedMethods:
  - 'initialize/0'

# Excludes initialize with exactly 2 parameters:
ExcludedMethods:
  - 'initialize/2'
```

2. Use regex for flexible matching:
```yaml
ExcludedMethods:
  - '/^_/'       # All methods starting with _
  - '/^test_/'   # All test methods
```

## CI/CD Issues

### CI Passes Locally but Fails Remotely

**Problem**: YARD-Lint passes locally but fails in CI.

**Causes & Solutions**:

1. **Different Ruby versions**:
```yaml
# Lock Ruby version in CI
ruby-version: '3.4.0'  # Not '3.4' or 'latest'
```

2. **Different gem versions**:
```yaml
# Use Gemfile.lock
- run: bundle install --frozen
```

3. **Different config files**:
```bash
# Check which config is used
yard-lint lib/ --config .yard-lint.yml
```

4. **Git history differences**:
```yaml
# Ensure full history for --diff
- uses: actions/checkout@v4
  with:
    fetch-depth: 0
```

### CI Timeout

**Problem**: CI job times out running YARD-Lint.

**Solutions**:

1. Use diff mode:
```bash
yard-lint lib/ --diff origin/main
```

2. Exclude large directories:
```yaml
AllValidators:
  Exclude:
    - 'vendor/**/*'
```

3. Increase timeout:
```yaml
# GitHub Actions
timeout-minutes: 30
```

### Inconsistent Results

**Problem**: Different results on different runs.

**Cause**: Non-deterministic validator behavior (rare).

**Solutions**:

1. Report issue with reproduction steps.

2. Pin YARD-Lint version:
```ruby
gem 'yard-lint', '1.2.3'  # Not '~> 1.2'
```

## Common Error Messages

### "The `method_name` method has no @param for: parameter_name"

**Meaning**: Method parameter not documented. With [`CheckParameterNames: false`](Validators#documentationundocumentedmethodarguments), the message reads "The `method_name` method is missing documentation for some of the arguments." instead.

**Solution**:
```ruby
# Add @param tag
# @param parameter_name [Type] description
```

### "Unknown parameter name: 'param_name'"

**Meaning**: `@param` tag references non-existent parameter.

**Solution**:
```ruby
# Check parameter name spelling
def method(correct_name)
  # Not usr_name, user_name, etc.
end
```

### "Tags are not in the correct order"

**Meaning**: YARD tags don't match `EnforcedOrder`.

**Solution**:
```ruby
# Reorder tags to match config
# Typical order: @param, @option, @return, @raise, @example
```

### "Type syntax is invalid"

**Meaning**: Malformed YARD type syntax.

**Solutions**:
```ruby
# Fix common errors:
# @param items [Array<String>] not [Array<String]
# @param data [Hash{Symbol => String}] not [Hash<Symbol, String>]
# @return [String, Integer] not [String, Integer,]
```

## FAQ

### Q: How do I disable YARD-Lint for a specific file?

**A**: Add file to global exclusions:

```yaml
AllValidators:
  Exclude:
    - 'lib/legacy/old_file.rb'
```

### Q: Can I disable a validator for just one method?

**A**: No, exclusions are file-based. You can:

1. Exclude the method from the validator:
```yaml
Documentation/UndocumentedObjects:
  ExcludedMethods:
    - 'specific_method_name'
```

2. Or disable the validator for the whole file.

### Q: Why does YARD-Lint report issues YARD doesn't?

**A**: YARD-Lint is stricter than YARD. YARD generates documentation with warnings; YARD-Lint enforces quality standards.

### Q: A file that used to pass now fails with "File could not be parsed by YARD"

**A**: The `Warnings/SyntaxError` validator (enabled by default, severity `error`) reports Ruby files YARD cannot parse, instead of silently skipping them as earlier versions did. Fix the syntax error in the reported file. If you genuinely need the old skip-it-quietly behaviour, disable the validator:

```yaml
Warnings/SyntaxError:
  Enabled: false
```

### Q: `--changed` ignores my brand-new file

**A**: It no longer does — `--changed` includes untracked, non-ignored files, so a `.rb` file you just created is linted before you `git add` it. (Ignored files, e.g. those matched by `.gitignore`, are still skipped.)

### Q: How do I fix "meaningless parameter descriptions"?

**A**: Add value to descriptions:

```ruby
# Bad: Just repeats the name
# @param user [User] The user

# Good: Explains purpose
# @param user [User] The user to authenticate
```

### Q: Can YARD-Lint auto-fix violations?

**A**: Not yet. Auto-fixing is planned for future versions. Track progress: [GitHub Issue #XX](https://github.com/mensfeld/yard-lint/issues).

### Q: Does YARD-Lint work with YARD plugins?

**A**: Partially. Standard YARD plugins work, but custom tags may be reported as unknown. Add them to exclusions or `ExtraTypes`.

### Q: How do I report a bug or request a feature?

**A**: Open an issue on [GitHub](https://github.com/mensfeld/yard-lint/issues).

### Q: Does YARD-Lint support other languages?

**A**: No, only Ruby. YARD is a Ruby documentation tool.

### Q: Can I use YARD-Lint with RDoc?

**A**: No, YARD-Lint only works with YARD documentation format.

### Q: How do I exclude spec/test files?

**A**: Add to global exclusions:

```yaml
AllValidators:
  Exclude:
    - 'spec/**/*'
    - 'test/**/*'
```

### Q: Why is coverage reported as 0%?

**A**: Either nothing is documented, or there is nothing to count. With no objects to count, coverage is 0%, and a `--min-coverage` above 0 fails. Possible causes:

1. No documentable objects in checked files
2. All objects excluded by configuration (e.g. every method matches `Documentation/UndocumentedObjects` `ExcludedMethods`, or every object matches its `ExcludedObjects`)
3. YARD parsing errors (check for syntax errors)

Run with `--stats` to see breakdown. With nothing to count it shows:

```
Documentation Coverage: 0.0%
  Total objects:      0
  Documented:         0
  Undocumented:       0
```

## Getting Help

If you can't find a solution here:

1. **Check documentation**:
   - [Configuration](Configuration)
   - [Validators](Validators)
   - [Advanced Usage](Advanced-Usage)

2. **Search existing issues**:
   - [GitHub Issues](https://github.com/mensfeld/yard-lint/issues)

3. **Ask for help**:
   - Open a new issue with:
     - YARD-Lint version (`yard-lint --version`)
     - Ruby version (`ruby --version`)
     - Configuration file (`.yard-lint.yml`)
     - Example code that triggers the issue
     - Full error message

4. **Contributing**:
   - Found a bug? Open an issue
   - Want a feature? Open a feature request
   - Want to contribute? See CONTRIBUTING.md

## See Also

- [Configuration](Configuration) - Configuration reference
- [Validators](Validators) - Validator documentation
- [Installation](Installation) - Installation troubleshooting
- [CI/CD Integration](CI-CD-Integration) - CI-specific issues
