# Features

YARD-Lint provides comprehensive validation for YARD documentation, backed by [40 validators](Validators), organized into the categories below.

## Table of Contents

- [Documentation Completeness](#documentation-completeness)
- [Type Validation](#type-validation)
- [Tag Validation](#tag-validation)
- [Code Example Validation](#code-example-validation)
- [Style and Formatting](#style-and-formatting)
- [Semantic Validation](#semantic-validation)
- [Developer Experience](#developer-experience)

## Documentation Completeness

### Undocumented Code Detection

**What it does**: Detects classes, modules, methods, and constants without documentation.

**Why it matters**: Undocumented code is harder for developers and AI assistants to understand and use correctly.

**Example Violation**:
```ruby
# Bad: No documentation
class UserService
  def create(name, email)
  end
end
```

**Example Fix**:
```ruby
# Good: Documented
# Service for managing user operations
class UserService
  # Creates a new user with the given name and email
  # @param name [String] the user's full name
  # @param email [String] the user's email address
  # @return [User] the created user
  def create(name, email)
  end
end
```

**Related Validators**: `Documentation/UndocumentedObjects`

### Missing Parameter Documentation

**What it does**: Detects method parameters without `@param` tags. By default each parameter is matched to a `@param` tag **by name**, so a misnamed tag (e.g. `@param wrong` for `def push(item)`) is caught too — not just a missing one. Set `CheckParameterNames: false` to fall back to a lenient count-only comparison. Block and splat parameters are excluded from the check.

**Why it matters**: Parameter documentation helps developers understand what arguments a method expects. A `@param` whose name has drifted from the code is worse than none — it trains both humans and AI assistants on the wrong signature.

**Example Violation**:
```ruby
# Bad: Missing @param tags
# Creates a user
def create_user(name, email, options = {})
end
```

**Example Fix**:
```ruby
# Good: All parameters documented
# Creates a user
# @param name [String] the user's full name
# @param email [String] the user's email address
# @param options [Hash] additional options
def create_user(name, email, options = {})
end
```

**Related Validators**: `Documentation/UndocumentedMethodArguments`

### Boolean Method Documentation

**What it does**: Ensures question mark methods document their boolean return type.

**Why it matters**: Makes it clear that the method returns true/false, not some other truthy/falsy value.

**Example Violation**:
```ruby
# Bad: Missing return type
# Checks if user is an admin
def admin?
  role == 'admin'
end
```

**Example Fix**:
```ruby
# Good: Return type documented
# Checks if user is an admin
# @return [Boolean] true if user has admin role
def admin?
  role == 'admin'
end
```

**Related Validators**: `Documentation/UndocumentedBooleanMethods`

### Required @return Documentation

**What it does**: Flags methods that are missing a `@return` tag. This is an opt-in validator for projects with strict documentation standards.

**Why it matters**: Without `@return` documentation, callers must read the implementation to understand what a method returns.

**Enable it**:
```yaml
Documentation/MissingReturn:
  Enabled: true
```

**Example Violation**:
```ruby
# Bad: No @return tag
# Finds a user by ID
# @param id [Integer] the user's ID
def find_user(id)
  User.find_by(id: id)
end
```

**Example Fix**:
```ruby
# Good: Return type documented
# Finds a user by ID
# @param id [Integer] the user's ID
# @return [User, nil] the user, or nil if not found
def find_user(id)
  User.find_by(id: id)
end
```

**Related Validators**: `Documentation/MissingReturn`

### Option Hash Documentation

**What it does**: Validates that methods with `options` parameters have `@option` tags.

**Why it matters**: Hash options are like invisible parameters - they need documentation.

**Example Violation**:
```ruby
# Bad: No @option tags
# @param name [String] the user's name
# @param options [Hash] additional options
def create_user(name, options = {})
end
```

**Example Fix**:
```ruby
# Good: Options documented
# @param name [String] the user's name
# @param options [Hash] additional options
# @option options [String] :email The user's email
# @option options [Integer] :age The user's age
# @option options [Boolean] :active Whether the user is active
def create_user(name, options = {})
end
```

**Related Validators**: `Documentation/UndocumentedOptions`, `Tags/OptionTags`

## Type Validation

### Invalid Tag Types

**What it does**: Validates type definitions in `@param`, `@return`, `@option` tags are valid Ruby classes.

**Why it matters**: Invalid types confuse developers and break tooling.

**Example Violation**:
```ruby
# Bad: InvalidType is not a real Ruby class
# @param user [InvalidType] the user
# @return [SomeUnknownClass] the result
def process(user)
end
```

**Example Fix**:
```ruby
# Good: Valid Ruby classes
# @param user [User] the user model
# @return [Hash] the processing result
def process(user)
end
```

**Catching misspelled class names (opt-in)**: By default any syntactically valid constant name is accepted, so a typo like `Strng` slips through. Enable `StrictConstantNames: true` to flag CamelCase types that are neither loaded Ruby constants nor defined in your analyzed codebase. Add legitimate types from un-analyzed dependencies to `ExtraTypes`. The strict template (`--init --strict`) turns this on.

```yaml
Tags/InvalidTypes:
  StrictConstantNames: true
```

**Related Validators**: `Tags/InvalidTypes`

### Invalid Type Syntax

**What it does**: Detects malformed YARD type syntax (unclosed brackets, empty generics, etc.). Also validates that type specifications use only valid Ruby identifiers — including YARD pseudo-types like `void`, `nil`, `self`, `undefined`, and literal types.

**Why it matters**: Broken syntax prevents YARD from parsing type information correctly.

**Example Violations**:
```ruby
# Bad: Unclosed bracket
# @param items [Array<String] the items

# Bad: Empty generic
# @param data [Hash<>] the data

# Bad: Invalid syntax
# @return [String, Integer,] the value
```

**Example Fix**:
```ruby
# Good: Correct syntax
# @param items [Array<String>] the items
# @param data [Hash{Symbol => String}] the data
# @return [String, Integer] the value
```

**Supported type forms**:
- Generic collections: `Array<String>`, `Hash{Symbol => String}`
- Tuple (fixed-length array): `(String, Integer)`
- Literal types: `:error`, `"read"`, `-1`, `2.5`
- YARD pseudo-types: `void`, `nil`, `self`, `true`, `false`, `Boolean`, `undefined`, `unspecified`, `unknown`

**Related Validators**: `Tags/TypeSyntax`, `Tags/InvalidTypes`

### Non-ASCII Type Characters

**What it does**: Detects Unicode characters in type specifications (e.g., `…`, `→`, `—`) that are invalid Ruby identifiers.

**Why it matters**: Non-ASCII characters break type parsing and are often copy-paste errors.

**Example Violation**:
```ruby
# Bad: Contains ellipsis character …
# @param user [User…] the user

# Bad: Contains em dash —
# @return [String—Integer] the value
```

**Example Fix**:
```ruby
# Good: Only ASCII characters
# @param user [User] the user
# @return [String, Integer] the value
```

**Related Validators**: `Tags/NonAsciiType`

### Collection Type Syntax

**What it does**: Enforces consistent YARD collection syntax for both Hash and Array types.

**Why it matters**: YARD's standard syntax for Hash types uses curly braces (`Hash{K => V}`), not angle brackets. Array types have both long (`Array<String>`) and short (`<String>`) forms — the validator enforces whichever style you configure.

**Example Violation**:
```ruby
# Bad: Using Hash<K, V> syntax (with EnforcedStyle: long)
# @param options [Hash<Symbol, String>] the options
# @return [Hash<Integer, Array<String>>] the mapping

# Bad: Using short Array syntax
# @param items [<String>] the items
```

**Example Fix**:
```ruby
# Good: Using Hash{K => V} and long Array syntax
# @param options [Hash{Symbol => String}] the options
# @return [Hash{Integer => Array<String>}] the mapping
# @param items [Array<String>] the items
```

**Configuration**:
```yaml
Tags/CollectionType:
  EnforcedStyle: long   # 'long': Array<String>, Hash{K => V} (default)
                        # 'short': <String>, {K => V}
```

**Related Validators**: `Tags/CollectionType`

## Tag Validation

### Invalid Tag Ordering

**What it does**: Enforces consistent ordering of YARD tags.

**Why it matters**: Consistent tag order improves readability and makes documentation predictable.

**Example Violation**:
```ruby
# Bad: Tags out of order
# @return [User] the created user
# @raise [ValidationError] if validation fails
# @param name [String] the user's name
# @param email [String] the user's email
def create_user(name, email)
end
```

**Example Fix**:
```ruby
# Good: Correct order (param, return, raise, example)
# @param name [String] the user's name
# @param email [String] the user's email
# @return [User] the created user
# @raise [ValidationError] if validation fails
def create_user(name, email)
end
```

**Related Validators**: `Tags/Order`

### Meaningless Tags

**What it does**: Detects `@param` or `@option` tags on classes, modules, or constants (only valid on methods).

**Why it matters**: These tags only make sense for methods with parameters.

**Example Violation**:
```ruby
# Bad: @param on a class
# Represents a user
# @param name [String] the name
class User
end
```

**Example Fix**:
```ruby
# Good: No @param on classes
# Represents a user in the system
class User
end
```

**Related Validators**: `Tags/MeaninglessTag`

### Type Annotation Position

**What it does**: Validates whether types appear before or after parameter names.

**Why it matters**: Consistency makes documentation easier to scan.

**Example**:
```ruby
# YARD standard (type_after_name):
# @param name [String] the user's name

# Alternative style (type_first):
# @param [String] name the user's name
```

**Related Validators**: `Tags/TagTypePosition`

### API Tag Validation

**What it does**: Enforces `@api` tags on public objects and validates API values.

**Why it matters**: Makes API stability guarantees explicit.

**Example**:
```ruby
# @api public
# Public-facing API method - stable interface
def public_method
end

# @api private
# Internal implementation - may change without notice
def internal_helper
end
```

**Related Validators**: `Tags/ApiTags`

### Forbidden Tag Patterns

**What it does**: Detects forbidden tag and type combinations (e.g., `@return [void]`, `@param [Object]`).

**Why it matters**: Enforces team conventions about type usage.

**Example Violations**:
```ruby
# Bad: @return [void] is redundant
# @return [void]
def save
end

# Bad: Object type is too generic
# @param data [Object] the data
```

**Configuration**:
```yaml
Tags/ForbiddenTags:
  Enabled: true
  ForbiddenPatterns:
    - tag: return
      type: void
    - tag: param
      type: Object
```

**Related Validators**: `Tags/ForbiddenTags`

### Overload Tag Consistency

**What it does**: Checks the tags of each `@overload` against that overload's own signature: `@param` names, missing `@param` and `@return` tags.

**Why it matters**: YARD checks `@param` names only against the method's own signature, never the tags inside an `@overload`, so a wrong name there gets no warning.

**Example Violation**:
```ruby
# Bad: reports Overload 'fetch(key)' documents @param 'name', which is not in its signature
#   and Overload 'fetch(key)' has no @param for 'key'
# @overload fetch(key)
#   @param name [String] the cache key to look up
#   @return [Object]
def fetch(*args); end
```

**Example Fix**:
```ruby
# Good: the overload documents its own parameter
# @overload fetch(key)
#   @param key [String] the cache key to look up
#   @return [Object]
def fetch(*args); end
```

**Configuration**: `Tags/OverloadConsistency` (enabled by default, severity `warning`)

**Related Validators**: `Tags/OverloadConsistency`

## Code Example Validation

### Example Code Syntax Validation

**What it does**: Validates Ruby syntax in `@example` tags to catch broken code examples. Every example body is compiled as Ruby; enable `SkipNonRuby: true` to skip `@example` blocks that are interactive console transcripts (irb/pry sessions, `=>` output, shell `$` prompts) rather than runnable code.

**Why it matters**: Broken examples frustrate users and reduce documentation quality.

**Example Violation**:
```ruby
# Bad: Invalid Ruby syntax in example
# @example Create a user
#   user = User.new(
#   user.save
def create_user
end
```

**Example Fix**:
```ruby
# Good: Valid Ruby syntax
# @example Create a user
#   user = User.new(name: 'John', email: 'john@example.com')
#   user.save
def create_user
end
```

**Related Validators**: `Tags/ExampleSyntax`

### Example Code Style Validation

**What it does**: Validates code style in `@example` tags using RuboCop or StandardRB.

**Why it matters**: Examples should follow your project's style guide.

**Example Violation**:
```ruby
# Bad: Style violations in example
# @example
#   user = User.new("John", "john@example.com")
#   if user.valid?
#     user.save
#   end
```

**Example Fix**:
```ruby
# Good: Follows style guide
# @example
#   user = User.new('John', 'john@example.com')
#   user.save if user.valid?
```

**Configuration**:
```yaml
Tags/ExampleStyle:
  Enabled: true
  Linter: auto  # auto-detects rubocop or standard
```

**Related Validators**: `Tags/ExampleStyle`

See [Advanced Usage](Advanced-Usage#validating-code-example-style) for details.

## Style and Formatting

### Redundant Parameter Descriptions

**What it does**: Detects meaningless parameter descriptions that add no value (e.g., `@param user [User] The user`).

**Why it matters**: Good descriptions explain *why* and *how*, not just repeat the parameter name.

**Example Violation**:
```ruby
# Bad: Description just repeats the name
# @param user [User] The user
# @param email [String] The email
# @param name [String] The name
def process(user, email, name)
end
```

**Example Fix**:
```ruby
# Good: Descriptions add value
# @param user [User] The user to update
# @param email [String] The new email address to assign
# @param name [String] The display name to show in the UI
def process(user, email, name)
end
```

**Related Validators**: `Tags/RedundantParamDescription`

### Empty Comment Lines

**What it does**: Detects unnecessary empty `#` lines at the start or end of documentation blocks.

**Why it matters**: Improves consistency and reduces visual clutter.

**Example Violation**:
```ruby
# Bad: Empty lines at start/end
#
# Creates a new user
# @param name [String] the name
#
def create_user(name)
end
```

**Example Fix**:
```ruby
# Good: No empty lines
# Creates a new user
# @param name [String] the name
def create_user(name)
end
```

**Related Validators**: `Documentation/EmptyCommentLine`

### Blank Lines Before Definitions

**What it does**: Detects blank lines between YARD documentation and method/class/module definitions.

**Why it matters**: Single blank line = convention violation. 2+ blank lines = YARD ignores the documentation!

**Example Violations**:
```ruby
# Bad: 1 blank line (convention violation)
# Creates a user

def create_user
end

# Very bad: 2+ blank lines (YARD ignores documentation!)
# Creates a user


def create_user
end
```

**Example Fix**:
```ruby
# Good: No blank line
# Creates a user
def create_user
end
```

**Related Validators**: `Documentation/BlankLineBeforeDefinition`

### Informal Notation Patterns

**What it does**: Detects `Note:`, `TODO:`, `See:` etc. and suggests proper YARD tags (`@note`, `@todo`, `@see`). Fenced code blocks are always skipped; enable `SkipIndentedCodeBlocks: true` to also skip 4-space/tab indented Markdown code blocks.

**Why it matters**: Proper tags enable tool integration and consistent formatting.

**Example Violation**:
```ruby
# Bad: Informal notation
# Note: This method is deprecated
# TODO: Refactor to use new API
# See: UserService for related functionality
def process
end
```

**Example Fix**:
```ruby
# Good: Proper YARD tags
# @note This method is deprecated
# @todo Refactor to use new API
# @see UserService for related functionality
def process
end
```

**Related Validators**: `Tags/InformalNotation`

### Tag Group Separation

**What it does**: Enforces blank lines between different YARD tag groups (e.g., between `@param` and `@return` tags).

**Why it matters**: Improves readability for long documentation blocks.

**Example**:
```ruby
# Without separator (default):
# @param name [String] the name
# @param email [String] the email
# @return [User] the created user

# With separator (opt-in):
# @param name [String] the name
# @param email [String] the email
#
# @return [User] the created user
```

**Configuration**:
```yaml
Tags/TagGroupSeparator:
  Enabled: true
```

**Related Validators**: `Tags/TagGroupSeparator`, `Tags/TagSeparator`

### Tag Separation (Every Tag)

**What it does**: A stricter sibling of Tag Group Separation — enforces a blank line between *every* pair of consecutive tags, including same-type tags such as sibling `@param` tags.

**Why it matters**: Some teams prefer maximum spacing so every tag stands on its own, rather than only separating tag groups.

**Example**:
```ruby
# Without separator (default):
# @param name [String] the name
# @param email [String] the email

# With separator (opt-in):
# @param name [String] the name
#
# @param email [String] the email
```

**Configuration**:
```yaml
Tags/TagSeparator:
  Enabled: true
  # Exempt lets @option tags cluster directly under their @param:
  Exempt:
    - option
```

**Related Validators**: `Tags/TagSeparator`, `Tags/TagGroupSeparator`

### Markdown Syntax Errors

**What it does**: Detects common markdown syntax errors in documentation.

**Why it matters**: Broken markdown breaks rendered documentation.

**Example Violations**:
- Unclosed backticks: `` `code ``
- Invalid list markers
- Malformed links: `[text](url`

**Related Validators**: `Documentation/MarkdownSyntax`

### Orphaned Doc Comment Detection

**What it does**: Detects YARD-tagged comment blocks that are not attached to any documentable Ruby construct and will be silently dropped by YARD.

**Why it matters**: Documentation attached to variable assignments, `require` calls, or sitting at end-of-file is permanently lost — it never appears in generated docs and there is no YARD warning.

**Example Violations**:
```ruby
# Bad: YARD tags before a variable assignment (silently dropped)
# @param name [String] the name
# @return [void]
MY_CONSTANT = "value"

# Bad: YARD tags before a require
# @param name [String] the name
require "some_gem"
```

**Related Validators**: `Documentation/OrphanedDocComment`

### Duplicate Namespace Documentation

**What it does**: Detects namespaces (modules and classes) that carry a documentation comment in more than one file. Methods and constants are not checked.

**Why it matters**: When a namespace is reopened in several files and documented in more than one of them, YARD keeps only one docstring and silently discards the rest.

**Example Violation**:
```ruby
# a.rb
# Handles user operations
module Users
  class Create; end
end

# b.rb
# Bad: Users is documented again; YARD keeps only one of the two docstrings
# User-related helpers
module Users
  class Update; end
end
```

**Example Fix**:
```ruby
# Good: document Users in a.rb only and reopen it bare in b.rb

# b.rb

module Users
  class Update; end
end
```

**Configuration**: `Documentation/DuplicateNamespaceComment` (enabled by default, severity `warning`)

**Related Validators**: `Documentation/DuplicateNamespaceComment`

### Documentation Line Length

**What it does**: Detects documentation comment lines that exceed a configured maximum length.

**Why it matters**: Long documentation lines reduce readability in editors and generated HTML. Opt-in — enable when your project enforces consistent line length across code and docs.

**Example Violation**:
```ruby
# Bad: line exceeds MaxLength (120 by default)
# This documentation line is extremely long and exceeds the configured maximum line length limit for documentation comments.
def process(value)
end
```

**Configuration**: `Documentation/LineLength` (disabled by default, `MaxLength: 120`)

**Related Validators**: `Documentation/LineLength`

### Under-Filled Documentation Lines

**What it does**: The inverse of Line Length — flags documentation prose that wraps *before* using the available width, so it spills onto more lines than necessary.

**Why it matters**: AI-generated and draft docs often fill only 40–60 of an available 120 columns, then wrap, wasting vertical space. Opt-in and deliberately conservative (biased toward no false positives); semantic line breaks (one sentence/clause per line) are never flagged.

**Example Violation**:
```ruby
# Bad: prose wraps at ~55 columns when 120 are available
# Processes the incoming payload and returns a normalized
# hash that downstream consumers can rely on for routing.
def process(payload)
end
```

**Configuration**: `Documentation/UnderfilledLines` (disabled by default, `MaxLength: 120`)

**Related Validators**: `Documentation/LineLength`

### Text Substitution

**What it does**: Detects forbidden characters or strings in YARD documentation and suggests user-defined replacements. Ships with em-dash (—) and en-dash (–) → hyphen defaults to catch AI-generated punctuation.

**Why it matters**: AI writing tools commonly insert typographic characters (em-dash, ellipsis, smart quotes) that clash with a project's plain-ASCII style guide. This validator makes the substitution rule explicit and enforced.

**Example Violation**:
```ruby
# Bad: em-dash in documentation
# Connects the start — and end of the range.
def connect(start, finish)
end
```

**Configuration** (opt-in, fully customizable):
```yaml
Documentation/TextSubstitution:
  Enabled: true
  Substitutions:
    "—": "-"    # em-dash
    "–": "-"    # en-dash
    "…": "..."  # ellipsis
```

**Related Validators**: `Documentation/TextSubstitution`

### Reference Typo Detection

**What it does**: Detects probable typos in `{Foo#bar}` links and `@see` targets, and suggests the closest existing name. A reference is reported when it does not resolve and a close match exists for its misspelled part.

**Why it matters**: A misspelled method or constant name in a link or `@see` target does not point to the object the author meant.

**Example Violation**:
```ruby
# Bad: reports Reference 'Parser#prase' does not resolve (did you mean 'Parser#parse'?)
# Delegates to {Parser#prase}
def call
end
```

**Configuration**: `Documentation/ReferenceTypo` (enabled by default, severity `warning`)

**Related Validators**: `Documentation/ReferenceTypo`

### Yield Block Documentation

**What it does**: Detects methods that call `yield` in their body without documenting the block with `@yield`, `@yieldparam`, or `@yieldreturn` tags.

**Why it matters**: Callers must know a method yields in order to pass a block. Without documentation, the block contract is invisible.

**Example Violation**:
```ruby
# Bad: yields but no @yield documentation
# Processes each item.
def each_item
  items.each { |item| yield item }
end
```

**Related Validators**: `Tags/MissingYield` (disabled by default)

## Semantic Validation

### Abstract Method Validation

**What it does**: Ensures `@abstract` methods don't have real implementations.

**Why it matters**: Abstract methods should raise NotImplementedError, not have working code.

**Example Violation**:
```ruby
# Bad: @abstract but has implementation
# @abstract
def process
  puts "Processing..."
  perform_work
end
```

**Example Fix**:
```ruby
# Good: @abstract with no implementation
# @abstract Subclasses must implement this method
def process
  raise NotImplementedError
end

# Also good: @abstract with just raise
# @abstract
def process
  raise NotImplementedError, "Subclasses must implement #{__method__}"
end
```

**Related Validators**: `Semantic/AbstractMethods`

## Developer Experience

### Parse Error Detection

**What it does**: Reports Ruby files that YARD cannot parse (syntax errors) as an offense instead of silently skipping them.

**Why it matters**: A file with a syntax error used to register no objects and produce no offense, so a run could exit `0` over code that does not even parse. The error is now surfaced (with file and line) and the run exits non-zero — you never pass a green check over unparseable code.

**Example**:
```ruby
# Bad: file does not parse — reported, not skipped
def broken(
  # missing closing paren and body
```

Enabled by default at `error` severity. Disable with `Warnings/SyntaxError: { Enabled: false }` to restore the old silent-skip behaviour.

**Related Validators**: `Warnings/SyntaxError`

### YARD Warnings Detection

**What it does**: Catches YARD parser warnings including:
- Unknown tags (with "did you mean" suggestions, including directive forms like `@!parse`)
- Unknown directives
- Invalid tag / directive formats
- Duplicated parameter names
- `@param` tags for non-existent parameters
- Files that fail to parse (see [Parse Error Detection](#parse-error-detection))

**Why it matters**: YARD warnings indicate parsing failures that break tooling.

**Example Violations**:
```ruby
# Unknown tag
# @params name [String]  # Should be @param

# Duplicate parameter
# @param name [String]
# @param name [Integer]

# Invalid directive
# @!method invalid_syntax
```

**Related Validators**: `Warnings/SyntaxError`, `Warnings/UnknownTag`, `Warnings/UnknownDirective`, `Warnings/InvalidTagFormat`, `Warnings/InvalidDirectiveFormat`, `Warnings/DuplicatedParameterName`, `Warnings/UnknownParameterName`

### Smart Suggestions

**What it does**: Provides "did you mean" suggestions for typos in parameter names using Ruby's `did_you_mean` gem with Levenshtein distance fallback.

**Why it matters**: Helps fix typos quickly without manually comparing parameter lists.

**Example**:
```ruby
# Code:
def create_user(user_name, user_email)
end

# Documentation with typo:
# @param usr_name [String] the username

# YARD-Lint output:
# error: @param tag has unknown parameter name: usr_name (did you mean 'user_name'?)
```

**Related Validators**: `Warnings/UnknownParameterName`, `Warnings/UnknownTag`

### Configuration Validation

**What it does**: Validates `.yard-lint.yml` for typos and invalid settings before processing files.

**Why it matters**: Catches configuration errors early with helpful "did you mean" suggestions.

**Example**:
```yaml
# Config with typo:
UndocumentedMethod:  # Missing category prefix
  Enabled: true

# YARD-Lint output:
# Configuration Error:
# Invalid configuration detected:
#   Unknown validator: 'UndocumentedMethod'
#     See https://github.com/mensfeld/yard-lint/wiki/Validators for all available validators
```

See [Configuration](Configuration#configuration-validation) for details.

## Summary

YARD-Lint's features work together to ensure:

1. **Completeness**: All code objects are documented
2. **Accuracy**: Types and parameters match actual code
3. **Consistency**: Tags follow consistent patterns and ordering
4. **Quality**: Examples work and descriptions add value
5. **Correctness**: No YARD parser errors or syntax issues

Each feature is backed by a dedicated validator that can be:
- Enabled/disabled independently
- Configured with custom severity levels
- Applied to specific directories with per-validator exclusions

See [Validators](Validators) for the complete validator reference.
