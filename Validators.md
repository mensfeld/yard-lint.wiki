# Validators

YARD-Lint includes 34 validators organized into four categories: Documentation, Tags, Warnings, and Semantic validators.

## Table of Contents

- [Validator Reference Table](#validator-reference-table)
- [Documentation Validators](#documentation-validators)
- [Tags Validators](#tags-validators)
- [Warnings Validators](#warnings-validators)
- [Semantic Validators](#semantic-validators)
- [Severity Levels](#severity-levels)
- [Common Configuration Options](#common-configuration-options)

## Validator Reference Table

| Validator | Description | Default | Configuration Options |
|-----------|-------------|---------|----------------------|
| **Documentation Validators** |
| `Documentation/UndocumentedObjects` | Checks for classes, modules, and methods without documentation | Enabled (warning) | `Enabled`, `Severity`, `Exclude`, `ExcludedMethods`, `AllowedParentClasses` |
| `Documentation/UndocumentedMethodArguments` | Checks for method parameters without `@param` tags | Enabled (warning) | `Enabled`, `Severity`, `Exclude`, `AllowedMethods`, `AllowedParentClasses` |
| `Documentation/UndocumentedBooleanMethods` | Checks that question mark methods document their boolean return | Enabled (warning) | `Enabled`, `Severity`, `Exclude`, `AllowedParentClasses` |
| `Documentation/UndocumentedOptions` | Detects methods with options hash/kwargs parameters but no `@option` tags | Enabled (warning) | `Enabled`, `Severity`, `Exclude`, `AllowedParentClasses` |
| `Documentation/MissingReturn` | Requires `@return` tags on all methods (opt-in for strict documentation) | Disabled (opt-in) | `Enabled`, `Severity`, `Exclude`, `ExcludedMethods`, `AllowedParentClasses` |
| `Documentation/MarkdownSyntax` | Detects common markdown syntax errors in documentation (unclosed backticks, invalid list markers, etc.) | Enabled (warning) | `Enabled`, `Severity`, `Exclude` |
| `Documentation/EmptyCommentLine` | Detects empty `#` lines at the start or end of documentation blocks | Enabled (convention) | `Enabled`, `Severity`, `Exclude`, `EnabledPatterns` |
| `Documentation/BlankLineBeforeDefinition` | Detects blank lines between documentation and definitions (single blank = convention violation, 2+ blank = orphaned docs) | Enabled (convention) | `Enabled`, `Severity`, `OrphanedSeverity`, `Exclude`, `EnabledPatterns` |
| `Documentation/OrphanedDocComment` | Detects YARD-tagged comment blocks not attached to any documentable construct (YARD silently drops them) | Enabled (warning) | `Enabled`, `Severity`, `Exclude` |
| `Documentation/LineLength` | Detects documentation comment lines exceeding a configured maximum length | Disabled (opt-in) | `Enabled`, `Severity`, `Exclude`, `MaxLength` |
| `Documentation/TextSubstitution` | Detects forbidden characters or strings in documentation and suggests replacements | Disabled (opt-in) | `Enabled`, `Severity`, `Exclude`, `Substitutions` |
| **Tags Validators** |
| `Tags/MissingYield` | Detects methods that call `yield` without a `@yield`, `@yieldparam`, or `@yieldreturn` tag | Disabled (opt-in) | `Enabled`, `Severity`, `Exclude` |
| `Tags/Order` | Enforces consistent ordering of YARD tags | Enabled (convention) | `Enabled`, `Severity`, `Exclude`, `EnforcedOrder` |
| `Tags/InvalidTypes` | Validates type definitions in `@param`, `@return`, `@option` tags | Enabled (warning) | `Enabled`, `Severity`, `Exclude`, `ValidatedTags`, `ExtraTypes` |
| `Tags/TypeSyntax` | Validates YARD type syntax (detects unclosed brackets, empty generics, etc.) | Enabled (warning) | `Enabled`, `Severity`, `Exclude`, `ValidatedTags` |
| `Tags/NonAsciiType` | Detects non-ASCII characters in type specifications (e.g., `…`, `→`, `—`) | Enabled (warning) | `Enabled`, `Severity`, `Exclude`, `ValidatedTags` |
| `Tags/MeaninglessTag` | Detects `@param`/`@option` tags on classes, modules, or constants (only valid on methods) | Enabled (warning) | `Enabled`, `Severity`, `Exclude`, `CheckedTags`, `InvalidObjectTypes` |
| `Tags/CollectionType` | Enforces `Hash{K => V}` over `Hash<K, V>` (YARD standard collection syntax) | Enabled (convention) | `Enabled`, `Severity`, `Exclude`, `ValidatedTags` |
| `Tags/TagTypePosition` | Validates type annotation position (`@param name [Type]` vs `@param [Type] name`) | Enabled (convention) | `Enabled`, `Severity`, `Exclude`, `CheckedTags`, `EnforcedStyle` |
| `Tags/ApiTags` | Enforces `@api` tags on public objects | Disabled (opt-in) | `Enabled`, `Severity`, `Exclude`, `AllowedApis` |
| `Tags/OptionTags` | Requires `@option` tags for methods with options parameters | Enabled (warning) | `Enabled`, `Severity`, `Exclude` |
| `Tags/ExampleSyntax` | Validates Ruby syntax in `@example` tags to catch broken code examples | Enabled (warning) | `Enabled`, `Severity`, `Exclude` |
| `Tags/ExampleStyle` | Validates code style in `@example` tags using RuboCop or StandardRB | Disabled (opt-in) | `Enabled`, `Severity`, `Exclude`, `Linter`, `SkipPatterns`, `DisabledCops` |
| `Tags/RedundantParamDescription` | Detects meaningless parameter descriptions that add no value beyond the parameter name | Enabled (convention) | `Enabled`, `Severity`, `Exclude`, `CheckedTags`, `Articles`, `MaxRedundantWords`, `GenericTerms`, `LowValueConnectors`, `LowValueVerbs`, `EnabledPatterns` |
| `Tags/InformalNotation` | Detects informal notation patterns (`Note:`, `TODO:`, etc.) and suggests proper YARD tags | Enabled (warning) | `Enabled`, `Severity`, `Exclude`, `CaseSensitive`, `RequireStartOfLine`, `Patterns` |
| `Tags/TagGroupSeparator` | Enforces blank line separators between different YARD tag groups (e.g., between `@param` and `@return` tags) | Disabled (opt-in) | `Enabled`, `Severity`, `Exclude`, `TagGroups`, `RequireAfterDescription` |
| `Tags/ForbiddenTags` | Detects forbidden tag and type combinations (e.g., `@return [void]`, `@param [Object]`) | Disabled (opt-in) | `Enabled`, `Severity`, `Exclude`, `ForbiddenPatterns` |
| **Warnings Validators** |
| `Warnings/UnknownTag` | Detects unknown YARD tags with "did you mean" suggestions | Enabled (error) | `Enabled`, `Severity`, `Exclude` |
| `Warnings/UnknownDirective` | Detects unknown YARD directives | Enabled (error) | `Enabled`, `Severity`, `Exclude` |
| `Warnings/InvalidTagFormat` | Detects malformed tag syntax | Enabled (error) | `Enabled`, `Severity`, `Exclude` |
| `Warnings/InvalidDirectiveFormat` | Detects malformed directive syntax | Enabled (error) | `Enabled`, `Severity`, `Exclude` |
| `Warnings/DuplicatedParameterName` | Detects duplicate `@param` tags | Enabled (error) | `Enabled`, `Severity`, `Exclude` |
| `Warnings/UnknownParameterName` | Detects `@param` tags for non-existent parameters with "did you mean" suggestions | Enabled (error) | `Enabled`, `Severity`, `Exclude` |
| **Semantic Validators** |
| `Semantic/AbstractMethods` | Ensures `@abstract` methods don't have real implementations | Enabled (warning) | `Enabled`, `Severity`, `Exclude` |

## Documentation Validators

These validators ensure code objects have proper documentation.

### Documentation/UndocumentedObjects

**Description**: Checks for classes, modules, and methods without documentation.

**Default**: Enabled (warning)

**Configuration Options**:
```yaml
Documentation/UndocumentedObjects:
  Enabled: true
  Severity: warning
  ExcludedMethods:
    - 'initialize/0'  # Exclude parameter-less initialize
    - '/^_/'          # Exclude private methods (by convention)
    - 'to_s'          # Exclude specific method names
```

**ExcludedMethods Patterns**:
- **Exact names**: `'method_name'` - Excludes all methods with this name
- **Arity notation**: `'method_name/N'` - Excludes only if method has N parameters
- **Regex patterns**: `'/pattern/'` - Excludes methods matching the regex

**AllowedParentClasses**: Skip the check for all objects whose class (or enclosing class) inherits from one of the listed classes. Useful for skipping Rails models, error subclasses, etc.

```yaml
Documentation/UndocumentedObjects:
  Enabled: true
  AllowedParentClasses:
    - StandardError        # Skip error subclasses (message is the doc)
    - ApplicationRecord    # Skip Rails model subclasses
```

**Example Violation**:
```ruby
# Bad: No documentation
class User
  def save
  end
end

# Good: Has documentation
# Represents a user in the system
class User
  # Saves the user to the database
  def save
  end
end
```

### Documentation/UndocumentedMethodArguments

**Description**: Checks for method parameters without `@param` tags.

**Default**: Enabled (warning)

**Configuration Options**:
```yaml
Documentation/UndocumentedMethodArguments:
  Enabled: true
  Severity: warning
  AllowedParentClasses:
    - StandardError      # Skip @param checks for error subclass methods
  AllowedMethods:
    - call               # Skip @param check for specific method names
    - perform
    - initialize/1       # Skip only if method has exactly 1 parameter
    - '/^on_/'           # Skip methods matching a regex
```

**AllowedMethods**: Skip the `@param` check for methods that match any of the listed patterns. Accepts the same pattern syntax as `ExcludedMethods` in `UndocumentedObjects`: exact names, arity notation (`name/N`), and regex patterns (`/pattern/`).

**AllowedParentClasses**: Same semantics as `UndocumentedObjects` — skip the check for objects whose enclosing class inherits from any listed class.

**Example Violation**:
```ruby
# Bad: Missing @param tags
# Creates a new user
def create_user(name, email)
end

# Good: All parameters documented
# Creates a new user
# @param name [String] the user's name
# @param email [String] the user's email address
def create_user(name, email)
end
```

### Documentation/UndocumentedBooleanMethods

**Description**: Checks that question mark methods document their boolean return value.

**Default**: Enabled (warning)

**Configuration Options**:
```yaml
Documentation/UndocumentedBooleanMethods:
  Enabled: true
  Severity: warning
  AllowedParentClasses:
    - StandardError   # Skip for error subclasses
```

**Example Violation**:
```ruby
# Bad: Missing @return tag for boolean method
# Checks if user is active
def active?
  status == 'active'
end

# Good: Return type documented
# Checks if user is active
# @return [Boolean] true if user is active
def active?
  status == 'active'
end
```

### Documentation/UndocumentedOptions

**Description**: Detects methods with `options` hash or keyword arguments but no `@option` tags.

**Default**: Enabled (warning)

**Configuration Options**:
```yaml
Documentation/UndocumentedOptions:
  Enabled: true
  Severity: warning
  AllowedParentClasses:
    - ApplicationJob   # Skip job classes
```

**Example Violation**:
```ruby
# Bad: options parameter but no @option tags
def create_user(name, options = {})
end

# Good: Options documented
# @param name [String] the user's name
# @param options [Hash] additional options
# @option options [String] :email The user's email
# @option options [Integer] :age The user's age
def create_user(name, options = {})
end
```

### Documentation/MarkdownSyntax

**Description**: Detects common markdown syntax errors in documentation.

**Default**: Enabled (warning)

**Example Violations**:
- Unclosed backticks
- Invalid list markers
- Malformed links

### Documentation/EmptyCommentLine

**Description**: Detects unnecessary empty `#` lines at start or end of documentation blocks.

**Default**: Enabled (convention)

**Example Violation**:
```ruby
# Bad: Empty line at start
#
# Creates a user
def create_user
end

# Good: No empty lines
# Creates a user
def create_user
end
```

### Documentation/BlankLineBeforeDefinition

**Description**: Detects blank lines between documentation and definitions.

**Default**: Enabled (convention)

**Severity Levels**:
- Single blank line = convention violation
- 2+ blank lines = orphaned documentation (YARD ignores it) - higher severity

**Example Violation**:
```ruby
# Bad: Blank line between doc and method
# Creates a user

def create_user
end

# Good: No blank line
# Creates a user
def create_user
end
```

### Documentation/MissingReturn

**Description**: Requires `@return` tags on all methods. Opt-in validator for projects with strict documentation standards.

**Default**: Disabled (opt-in)

**Configuration Options**:
```yaml
Documentation/MissingReturn:
  Enabled: true
  Severity: warning
  ExcludedMethods:
    - 'initialize'    # Exclude all initialize methods
    - '/^_/'          # Exclude private methods (by convention)
```

**ExcludedMethods Patterns**: Same syntax as `Documentation/UndocumentedObjects` — exact names, arity notation (`name/N`), or regex patterns (`/pattern/`).

**AllowedParentClasses**: Skip the check for objects whose class inherits from any listed class.

```yaml
Documentation/MissingReturn:
  Enabled: true
  AllowedParentClasses:
    - StandardError
```

**Example Violation**:
```ruby
# Bad: No @return tag
# Finds a user by ID
def find_user(id)
  User.find(id)
end

# Good: Return type documented
# Finds a user by ID
# @param id [Integer] the user's database ID
# @return [User, nil] the user, or nil if not found
def find_user(id)
  User.find_by(id: id)
end
```

**Note**: `initialize` methods are excluded by default since they always return the new instance and this is implied by convention. Other methods — including those that conceptually return `void` — benefit from an explicit `@return [void]` to make the intent clear.

### Documentation/OrphanedDocComment

**Description**: Detects YARD-tagged comment blocks that are not attached to any documentable Ruby construct. YARD silently drops these comments — they never appear in generated documentation and the documentation is permanently lost.

This is complementary to `Documentation/BlankLineBeforeDefinition`: that validator catches doc blocks separated from a `def` by blank lines, while `OrphanedDocComment` catches doc blocks that lead to non-definition code (variable assignments, `require` calls, `include`, etc.) or sit at the end of a file.

**Default**: Enabled (warning)

**Example Violations**:
```ruby
# Bad: YARD tags before a variable assignment (YARD ignores this entirely)
# @param name [String] the name
# @return [void]
MY_CONSTANT = "value"

# Bad: YARD tags before a require (not documentable)
# @param name [String] the name
require "some_gem"

# Bad: YARD tags at end of file with no following definition
# @param name [String] the name
```

```ruby
# Good: YARD tags directly before a method definition
# @param name [String] the name
# @return [void]
def greet(name)
end
```

### Documentation/LineLength

**Description**: Detects documentation comment lines that exceed a configured maximum length. Only checks lines belonging to YARD docstring blocks (comment lines directly above a documentable Ruby construct). Disabled by default — enable it and set `MaxLength` to taste.

**Default**: Disabled (opt-in, convention)

**Configuration Options**:
```yaml
Documentation/LineLength:
  Enabled: true
  Severity: convention
  MaxLength: 120
```

**Example Violation**:
```ruby
# Bad: Line exceeds MaxLength
# This documentation line is extremely long and exceeds the configured maximum line length limit for documentation.
def process(value)
end

# Good: Line within MaxLength
# Process the given value.
def process(value)
end
```

### Documentation/TextSubstitution

**Description**: Detects forbidden characters or strings in YARD documentation and suggests user-defined replacements. Ships with em-dash (—, U+2014) and en-dash (–, U+2013) → hyphen as built-in defaults to catch AI-generated punctuation that projects prefer as plain ASCII hyphens. Fully generic — configure any string-to-string rules. Fenced code blocks are skipped. Disabled by default.

**Default**: Disabled (opt-in, warning)

**Configuration Options**:
```yaml
Documentation/TextSubstitution:
  Enabled: true
  Severity: warning
  Substitutions:
    "—": "-"    # em-dash (U+2014)
    "–": "-"    # en-dash (U+2013)
    "…": "..."  # ellipsis (U+2026) — add any string→string rule
```

**Example Violation**:
```ruby
# Bad: em-dash in documentation
# Connects the start — and end of the range.
def connect(start, finish)
end

# Good: plain hyphen
# Connects the start - and end of the range.
def connect(start, finish)
end
```

**Notes**:
- Multiple violations on the same line are reported independently (one per matching rule).
- Content inside fenced code blocks (` ``` `) is never flagged.
- Setting `Enabled: true` with no `Substitutions` key uses the built-in em-dash and en-dash defaults.

## Tags Validators

These validators ensure YARD tags are used correctly and consistently.

### Tags/Order

**Description**: Enforces consistent ordering of YARD tags.

**Default**: Enabled (convention)

**Configuration Options**:
```yaml
Tags/Order:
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
```

**Example Violation**:
```ruby
# Bad: Tags out of order
# @return [User] the created user
# @param name [String] the user's name
def create_user(name)
end

# Good: Correct order
# @param name [String] the user's name
# @return [User] the created user
def create_user(name)
end
```

### Tags/InvalidTypes

**Description**: Validates type definitions in `@param`, `@return`, `@option` tags against valid Ruby classes.

**Default**: Enabled (warning)

**Configuration Options**:
```yaml
Tags/InvalidTypes:
  Enabled: true
  Severity: warning
  ValidatedTags:
    - param
    - option
    - return
  ExtraTypes:
    - CustomType
    - MyNamespace::CustomType
```

**Example Violation**:
```ruby
# Bad: InvalidClassName is not a valid Ruby class
# @param user [InvalidClassName] the user
def process(user)
end

# Good: String is a valid Ruby class
# @param user [String] the user's name
def process(user)
end
```

### Tags/TypeSyntax

**Description**: Validates YARD type syntax (unclosed brackets, empty generics, etc.).

**Default**: Enabled (warning)

**Example Violations**:
```ruby
# Bad: Unclosed bracket
# @param items [Array<String] the items

# Bad: Empty generic
# @param items [Array<>] the items

# Good: Correct syntax
# @param items [Array<String>] the items
```

### Tags/NonAsciiType

**Description**: Detects non-ASCII characters in type specifications.

**Default**: Enabled (warning)

**Example Violation**:
```ruby
# Bad: Contains non-ASCII character …
# @param user [User…] the user

# Good: Only ASCII characters
# @param user [User] the user
```

### Tags/MeaninglessTag

**Description**: Detects `@param`/`@option` tags on classes, modules, or constants (only valid on methods).

**Default**: Enabled (warning)

**Example Violation**:
```ruby
# Bad: @param on a class
# @param name [String] the name
class User
end

# Good: No @param on classes
# Represents a user
class User
end
```

### Tags/CollectionType

**Description**: Enforces `Hash{K => V}` over `Hash<K, V>` (YARD standard).

**Default**: Enabled (convention)

**Example Violation**:
```ruby
# Bad: Using Hash<K, V> syntax
# @param options [Hash<Symbol, String>] the options

# Good: Using Hash{K => V} syntax
# @param options [Hash{Symbol => String}] the options
```

### Tags/TagTypePosition

**Description**: Validates type annotation position in tags.

**Default**: Enabled (convention)

**Configuration Options**:
```yaml
Tags/TagTypePosition:
  Enabled: true
  Severity: convention
  EnforcedStyle: type_after_name  # or 'type_first'
```

**Example**:
```ruby
# type_after_name style (YARD standard):
# @param name [String] the name

# type_first style:
# @param [String] name the name
```

### Tags/ApiTags

**Description**: Enforces `@api` tags on public objects.

**Default**: Disabled (opt-in)

**Configuration Options**:
```yaml
Tags/ApiTags:
  Enabled: true
  Severity: warning
  AllowedApis:
    - public
    - private
    - internal
```

**Example**:
```ruby
# @api public
# Public-facing API method
def public_method
end

# @api private
# Internal implementation method
def internal_method
end
```

### Tags/OptionTags

**Description**: Requires `@option` tags for methods with options parameters.

**Default**: Enabled (warning)

### Tags/ExampleSyntax

**Description**: Validates Ruby syntax in `@example` tags.

**Default**: Enabled (warning)

**Example Violation**:
```ruby
# Bad: Invalid Ruby syntax in example
# @example
#   user = User.new(
def create_user
end

# Good: Valid Ruby syntax
# @example
#   user = User.new(name: 'John')
def create_user
end
```

### Tags/ExampleStyle

**Description**: Validates code style in `@example` tags using RuboCop or StandardRB.

**Default**: Disabled (opt-in)

**Configuration Options**:
```yaml
Tags/ExampleStyle:
  Enabled: true
  Linter: auto  # 'auto', 'rubocop', 'standard', 'none'
  SkipPatterns:
    - '/skip-lint/i'
    - '/bad code/i'
  DisabledCops:
    - 'Style/FrozenStringLiteralComment'
```

See [Advanced Usage](Advanced-Usage#validating-code-example-style) for details.

### Tags/RedundantParamDescription

**Description**: Detects meaningless parameter descriptions.

**Default**: Enabled (convention)

**Example Violation**:
```ruby
# Bad: Description just repeats the parameter name
# @param user [User] The user

# Good: Description adds value
# @param user [User] The user to authenticate
```

### Tags/InformalNotation

**Description**: Detects informal notation patterns and suggests proper YARD tags.

**Default**: Enabled (warning)

**Example Violation**:
```ruby
# Bad: Informal notation
# Note: This method is deprecated
# TODO: Refactor this

# Good: Proper YARD tags
# @note This method is deprecated
# @todo Refactor this
```

### Tags/TagGroupSeparator

**Description**: Enforces blank lines between different tag groups.

**Default**: Disabled (opt-in)

**Example**:
```ruby
# With separator (enabled):
# @param name [String] the name
#
# @return [User] the user

# Without separator (default):
# @param name [String] the name
# @return [User] the user
```

### Tags/ForbiddenTags

**Description**: Detects forbidden tag and type combinations.

**Default**: Disabled (opt-in)

**Configuration Options**:
```yaml
Tags/ForbiddenTags:
  Enabled: true
  ForbiddenPatterns:
    - tag: return
      type: void
    - tag: param
      type: Object
```

### Tags/MissingYield

**Description**: Detects methods that call `yield` in their body without documenting it via `@yield`, `@yieldparam`, or `@yieldreturn` tags. Helps callers know the method expects a block and what the block receives.

**Default**: Disabled (opt-in, warning)

**Configuration Options**:
```yaml
Tags/MissingYield:
  Enabled: true
  Severity: warning
```

**Example Violation**:
```ruby
# Bad: yields to a block but no @yield documentation
# Processes each item in the collection.
def each_item
  items.each { |item| yield item }
end

# Good: block contract documented
# Processes each item in the collection.
# @yield [item] called for each item
# @yieldparam item [Object] the current item
# @return [void]
def each_item
  items.each { |item| yield item }
end
```

**Notes**:
- All visibility levels (public, protected, private) are checked.
- `yield` inside heredocs may produce false positives in rare edge cases.
- Enable this validator when you want every block-accepting method in your public API to be self-documenting.

## Warnings Validators

These validators catch YARD parser errors and documentation issues.

### Warnings/UnknownTag

**Description**: Detects unknown YARD tags with "did you mean" suggestions.

**Default**: Enabled (error)

**Example**:
```ruby
# Bad: Unknown tag @params
# @params name [String] the name

# Suggestion: Did you mean '@param'?
```

### Warnings/UnknownDirective

**Description**: Detects unknown YARD directives.

**Default**: Enabled (error)

### Warnings/InvalidTagFormat

**Description**: Detects malformed tag syntax.

**Default**: Enabled (error)

### Warnings/InvalidDirectiveFormat

**Description**: Detects malformed directive syntax.

**Default**: Enabled (error)

### Warnings/DuplicatedParameterName

**Description**: Detects duplicate `@param` tags.

**Default**: Enabled (error)

**Example**:
```ruby
# Bad: Duplicate @param
# @param name [String] first name
# @param name [String] last name
```

### Warnings/UnknownParameterName

**Description**: Detects `@param` tags for non-existent parameters with suggestions.

**Default**: Enabled (error)

**Example**:
```ruby
# Bad: usr_name doesn't exist
# @param usr_name [String] the username
def create_user(user_name)
end

# Suggestion: Did you mean 'user_name'?
```

## Semantic Validators

These validators check semantic correctness of documentation.

### Semantic/AbstractMethods

**Description**: Ensures `@abstract` methods don't have real implementations.

**Default**: Enabled (warning)

**Example Violation**:
```ruby
# Bad: @abstract but has implementation
# @abstract
def process
  puts "Processing..."
end

# Good: @abstract with no implementation or just raise
# @abstract
def process
  raise NotImplementedError
end
```

## Severity Levels

| Severity | Description | Examples |
|----------|-------------|----------|
| **error** | Critical issues that prevent proper documentation parsing | Unknown tags, invalid formats, malformed syntax, duplicate parameters |
| **warning** | Missing or incorrect documentation | Undocumented methods, missing `@param` tags, invalid type definitions, semantic issues |
| **convention** | Style and consistency issues | Tag ordering, formatting preferences |

## Common Configuration Options

All validators support these common options:

- `Enabled`: `true` or `false` - Enable/disable the validator
- `Severity`: `error`, `warning`, `convention`, or `never` - Override severity level
- `Exclude`: Array of glob patterns - Files to exclude from this validator
- `YardOptions`: Array of YARD CLI options - Override global YARD options

## See Also

- [Configuration](Configuration) - Configure validators
- [Features](Features) - Feature examples
- [Advanced Usage](Advanced-Usage) - Running specific validators with `--only`
