# Validators

YARD-Lint includes 40 validators organized into four categories: Documentation, Tags, Warnings, and Semantic validators.

> **Tip:** Run `yard-lint --explain Category/Name` (e.g. `yard-lint --explain Tags/TypeSyntax`) to print any validator's description, default severity, configuration keys, and Bad/Good examples right in your terminal. See [Explaining a Validator](Advanced-Usage#explaining-a-validator).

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
| `Documentation/UndocumentedObjects` | Checks for classes, modules, methods, and constants without documentation | Enabled (warning) | `Enabled`, `Severity`, `Exclude`, `ExcludedMethods`, `ExcludedObjects`, `AllowedParentClasses` |
| `Documentation/UndocumentedMethodArguments` | Checks for method parameters without `@param` tags (matched to each `@param` by name, so a misnamed tag is caught) | Enabled (warning) | `Enabled`, `Severity`, `Exclude`, `CheckParameterNames`, `SkipFullyUndocumented`, `AllowedMethods`, `AllowedParentClasses` |
| `Documentation/UndocumentedBooleanMethods` | Checks that question mark methods document their boolean return | Enabled (warning) | `Enabled`, `Severity`, `Exclude`, `AllowedParentClasses` |
| `Documentation/UndocumentedOptions` | Detects methods with options hash/kwargs parameters but no `@option` tags | Enabled (warning) | `Enabled`, `Severity`, `Exclude`, `AllowedParentClasses` |
| `Documentation/MissingReturn` | Requires `@return` tags on all methods (opt-in for strict documentation) | Disabled (opt-in) | `Enabled`, `Severity`, `Exclude`, `ExcludedMethods`, `AllowedParentClasses` |
| `Documentation/MarkdownSyntax` | Detects common markdown syntax errors in documentation (unclosed backticks, invalid list markers, etc.) | Enabled (warning) | `Enabled`, `Severity`, `Exclude` |
| `Documentation/EmptyCommentLine` | Detects empty `#` lines at the start or end of documentation blocks | Enabled (convention) | `Enabled`, `Severity`, `Exclude`, `EnabledPatterns` |
| `Documentation/BlankLineBeforeDefinition` | Detects blank lines between documentation and definitions (single blank = convention violation, 2+ blank = orphaned docs) | Enabled (convention) | `Enabled`, `Severity`, `OrphanedSeverity`, `Exclude`, `EnabledPatterns`, `IgnoredCommentPatterns` |
| `Documentation/OrphanedDocComment` | Detects YARD-tagged comment blocks not attached to any documentable construct (YARD silently drops them) | Enabled (warning) | `Enabled`, `Severity`, `Exclude` |
| `Documentation/LineLength` | Detects documentation comment lines exceeding a configured maximum length | Disabled (opt-in) | `Enabled`, `Severity`, `Exclude`, `MaxLength` |
| `Documentation/UnderfilledLines` | Detects documentation prose that wraps before using the available line width (the inverse of `LineLength`) | Disabled (opt-in) | `Enabled`, `Severity`, `Exclude`, `MaxLength`, `MinTrailingSpace`, `MinParagraphLines`, `SentenceEndChars`, `SkipNonAscii` |
| `Documentation/TextSubstitution` | Detects forbidden characters or strings in documentation and suggests replacements | Disabled (opt-in) | `Enabled`, `Severity`, `Exclude`, `Substitutions` |
| `Documentation/DuplicateNamespaceComment` | Detects namespaces (modules and classes) documented in more than one file (YARD keeps only one docstring and silently discards the rest) | Enabled (warning) | `Enabled`, `Severity`, `Exclude` |
| `Documentation/ReferenceTypo` | Detects probable typos in method and constant references (`{Foo#bar}` links and `@see` targets) and suggests the closest name | Enabled (warning) | `Enabled`, `Severity`, `Exclude` |
| **Tags Validators** |
| `Tags/MissingYield` | Detects methods that call `yield` without a `@yield`, `@yieldparam`, or `@yieldreturn` tag | Disabled (opt-in) | `Enabled`, `Severity`, `Exclude` |
| `Tags/Order` | Enforces consistent ordering of YARD tags | Enabled (convention) | `Enabled`, `Severity`, `Exclude`, `EnforcedOrder` |
| `Tags/InvalidTypes` | Validates type definitions in `@param`, `@return`, `@option` tags | Enabled (warning) | `Enabled`, `Severity`, `Exclude`, `ValidatedTags`, `ExtraTypes`, `StrictConstantNames` |
| `Tags/TypeSyntax` | Validates YARD type syntax (detects unclosed brackets, empty generics, etc.) | Enabled (warning) | `Enabled`, `Severity`, `Exclude`, `ValidatedTags` |
| `Tags/NonAsciiType` | Detects non-ASCII characters in type specifications (e.g., `…`, `→`, `—`) | Enabled (warning) | `Enabled`, `Severity`, `Exclude`, `ValidatedTags` |
| `Tags/MeaninglessTag` | Detects `@param`/`@option` tags on classes, modules, or constants (only valid on methods) | Enabled (warning) | `Enabled`, `Severity`, `Exclude`, `CheckedTags`, `InvalidObjectTypes` |
| `Tags/CollectionType` | Enforces the configured Hash and Array collection style (default `long`: `Hash{K => V}`, `Array<String>`) | Enabled (convention) | `Enabled`, `Severity`, `Exclude`, `ValidatedTags`, `EnforcedStyle` |
| `Tags/TagTypePosition` | Validates type annotation position (`@param name [Type]` vs `@param [Type] name`) | Enabled (convention) | `Enabled`, `Severity`, `Exclude`, `CheckedTags`, `EnforcedStyle` |
| `Tags/ApiTags` | Enforces `@api` tags on public objects | Disabled (opt-in) | `Enabled`, `Severity`, `Exclude`, `AllowedApis` |
| `Tags/OptionTags` | Requires `@option` tags for methods with options parameters | Enabled (warning) | `Enabled`, `Severity`, `Exclude`, `ParameterNames` |
| `Tags/ExampleSyntax` | Validates Ruby syntax in `@example` tags to catch broken code examples | Enabled (warning) | `Enabled`, `Severity`, `Exclude`, `SkipNonRuby` |
| `Tags/ExampleStyle` | Validates code style in `@example` tags using RuboCop or StandardRB | Disabled (opt-in) | `Enabled`, `Severity`, `Exclude`, `Linter`, `SkipPatterns`, `DisabledCops` |
| `Tags/RedundantParamDescription` | Detects meaningless parameter descriptions that add no value beyond the parameter name | Enabled (convention) | `Enabled`, `Severity`, `Exclude`, `CheckedTags`, `Articles`, `MaxRedundantWords`, `GenericTerms`, `LowValueConnectors`, `LowValueVerbs`, `EnabledPatterns` |
| `Tags/InformalNotation` | Detects informal notation patterns (`Note:`, `TODO:`, etc.) and suggests proper YARD tags | Enabled (warning) | `Enabled`, `Severity`, `Exclude`, `CaseSensitive`, `RequireStartOfLine`, `SkipIndentedCodeBlocks`, `Patterns` |
| `Tags/TagGroupSeparator` | Enforces blank line separators between different YARD tag groups (e.g., between `@param` and `@return` tags) | Disabled (opt-in) | `Enabled`, `Severity`, `Exclude`, `TagGroups`, `RequireAfterDescription` |
| `Tags/TagSeparator` | Enforces a blank line between *every* pair of consecutive YARD tags, including same-type tags such as sibling `@param` tags (a stricter sibling of `Tags/TagGroupSeparator`) | Disabled (opt-in) | `Enabled`, `Severity`, `Exclude`, `Exempt`, `RequireAfterDescription` |
| `Tags/ForbiddenTags` | Detects forbidden tag and type combinations (e.g., `@return [void]`, `@param [Object]`) | Disabled (opt-in) | `Enabled`, `Severity`, `Exclude`, `ForbiddenPatterns` |
| `Tags/OverloadConsistency` | Checks the tags of each `@overload` against that overload's own signature (`@param` names, missing `@param` and `@return` tags) | Enabled (warning) | `Enabled`, `Severity`, `Exclude` |
| **Warnings Validators** |
| `Warnings/SyntaxError` | Detects Ruby files YARD cannot parse (syntax errors) — reported as an offense instead of being silently skipped | Enabled (error) | `Enabled`, `Severity`, `Exclude` |
| `Warnings/UnknownTag` | Detects unknown YARD tags with "did you mean" suggestions | Enabled (error) | `Enabled`, `Severity`, `Exclude` |
| `Warnings/UnknownDirective` | Detects unknown YARD directives | Enabled (error) | `Enabled`, `Severity`, `Exclude` |
| `Warnings/InvalidTagFormat` | Detects malformed tag syntax | Enabled (error) | `Enabled`, `Severity`, `Exclude` |
| `Warnings/InvalidDirectiveFormat` | Detects malformed directive syntax | Enabled (error) | `Enabled`, `Severity`, `Exclude` |
| `Warnings/DuplicatedParameterName` | Detects duplicate `@param` tags | Enabled (error) | `Enabled`, `Severity`, `Exclude` |
| `Warnings/UnknownParameterName` | Detects `@param` tags for non-existent parameters with "did you mean" suggestions | Enabled (error) | `Enabled`, `Severity`, `Exclude` |
| **Semantic Validators** |
| `Semantic/AbstractMethods` | Ensures `@abstract` methods don't have real implementations | Enabled (warning) | `Enabled`, `Severity`, `Exclude`, `AllowedImplementations` |

## Documentation Validators

These validators ensure code objects have proper documentation.

### Documentation/UndocumentedObjects

**Description**: Checks for classes, modules, methods, and constants without documentation.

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

`ExcludedMethods` matches only the method name (the part after the final `#` or `.`) and never applies to classes, modules, or constants.

**ExcludedObjects** (default `[]`): Excludes any object - class, module, method, or constant - by its fully-qualified name. Use it to skip constants, or to exclude one object without matching same-named objects elsewhere. It accepts exact names, arity notation (methods only), and regex patterns matched against the full path:

```yaml
Documentation/UndocumentedObjects:
  ExcludedObjects:
    - 'MyApp::Config::DEFAULTS'   # exact fully-qualified constant
    - '/^MyApp::Keys::KEY_/'      # every KEY_* constant under MyApp::Keys
    - '/^MyApp::Internal#/'       # every method on MyApp::Internal
    - 'MyApp::Api#call/1'         # only MyApp::Api#call with exactly 1 param
```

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

**Description**: Checks for method parameters without `@param` tags. By default each parameter is matched to a `@param` tag **by name**, so a misnamed tag (e.g. `@param wrong` for `def push(item)`) is caught — not just a missing one. Block (`&block`) and splat (`*args`, `**opts`) parameters are excluded from the check (blocks are documented with `@yield`).

**Default**: Enabled (warning)

**Configuration Options**:
```yaml
Documentation/UndocumentedMethodArguments:
  Enabled: true
  Severity: warning
  # Match each parameter to a @param tag by name (default). Set to false to fall
  # back to a lenient count-only comparison (any N tags satisfy N parameters).
  CheckParameterNames: true
  # Opt-in: skip methods that have no documentation at all, leaving them to
  # Documentation/UndocumentedObjects instead of reporting the same method twice.
  SkipFullyUndocumented: false
  AllowedParentClasses:
    - StandardError      # Skip @param checks for error subclass methods
  AllowedMethods:
    - call               # Skip @param check for specific method names
    - perform
    - initialize/1       # Skip only if method has exactly 1 parameter
    - '/^on_/'           # Skip methods matching a regex
```

**CheckParameterNames** (default `true`): Match each parameter to a `@param` tag by name. When `true`, a `@param` whose name does not correspond to any real parameter no longer silently satisfies the check — a misnamed tag is reported. Set to `false` to restore the older lenient behaviour, where the validator only compares the *count* of `@param` tags against the parameter count.

**SkipFullyUndocumented** (default `false`): When `true`, methods with no documentation at all are skipped here and left to `Documentation/UndocumentedObjects`, avoiding a double report for the same method. When `false`, a fully undocumented method with parameters is flagged by both validators.

**AllowedMethods**: Skip the `@param` check for methods that match any of the listed patterns. Accepts the same pattern syntax as `ExcludedMethods` in `UndocumentedObjects`: exact names, arity notation (`name/N`), and regex patterns (`/pattern/`).

**AllowedParentClasses**: Same semantics as `UndocumentedObjects` — skip the check for objects whose enclosing class inherits from any listed class.

**Example Violation**:
```ruby
# Bad: Missing @param tags
# Creates a new user
def create_user(name, email)
end

# Bad: @param name does not match the parameter (caught when CheckParameterNames is true)
# @param wrong [String] the item to add
def push(item)
end

# Good: All parameters documented, names match
# Creates a new user
# @param name [String] the user's name
# @param email [String] the user's email address
def create_user(name, email)
end
```

### Documentation/UndocumentedBooleanMethods

**Description**: Checks that documented question mark methods (`?` methods) have a `@return` tag written in their comment. YARD adds `@return [Boolean]` to every `?` method on its own, so this validator reads the tags written in the comment: a `@return` at the top level or inside an `@overload` counts. A `@return` or `@macro` line inside an `@example` body does not count. A `@macro` counts only when the macro text carries a `@return`; a macro that is not found in the linted files counts, because yard-lint cannot read it. A `module_function` `?` method (`module_function` alone, `module_function :name?` or `module_function def name?`) is reported once, on the public `Mod.name?`, at the line where it is defined; the private `#name?` copy is not reported, also when `YardOptions` includes `--private`. A `?` method with no documentation at all is reported by `Documentation/UndocumentedObjects`, not here. Offenses are reported together with `Documentation/UndocumentedObjects` and appear under that name and its severity, e.g. ``The `User#active?` method has no @return tag``.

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
# Bad: Documented ? method without a @return tag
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

# Good: Return type documented inside @overload
# Checks if user is active
# @overload active?(strict)
#   @param strict [Boolean] whether to require a confirmed account
#   @return [Boolean] true if user is active
def active?(strict)
  status == 'active'
end

# Bad: module_function ? method without a @return tag, reported once as `Helpers.enabled?`
module Helpers
  module_function

  # Checks if the feature is enabled
  def enabled?
    true
  end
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

**Configuration Options**:
```yaml
Documentation/BlankLineBeforeDefinition:
  Enabled: true
  Severity: convention           # Single blank line
  OrphanedSeverity: convention   # 2+ blank lines (orphaned docs)
  EnabledPatterns:
    SingleBlankLine: true
    OrphanedDocs: true
  IgnoredCommentPatterns:
    - '/\A#\s*\w[\w:]*\s*=/'   # commented-out assignments, e.g. "# KEY = 1"
    - 'FIXME'                  # a comment with the word FIXME
```

**Severity Levels**:
- Single blank line: reported with `Severity`
- 2+ blank lines: orphaned documentation (YARD ignores it), reported with `OrphanedSeverity`. Both default to `convention`; the strict template (`yard-lint --init --strict`) sets both to `error`.

**IgnoredCommentPatterns** (default `[]`): Comment lines matching any listed pattern are not treated as documentation, so a blank line below them is not reported. Use it for commented-out code, `# FIXME` notes, or section separators. Each entry is a `/regex/` or a literal matched as a whole word (`api` does not match inside `rapid`).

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

### Documentation/UnderfilledLines

**Description**: The inverse of `Documentation/LineLength`. Detects documentation prose that wraps *too early* — text that uses only a fraction of the available width and spills onto extra lines (common in AI-generated docs). Reports one offense per paragraph, and only when re-wrapping its words at `MaxLength` would use fewer lines, the widest line wastes at least `MinTrailingSpace` columns, and the paragraph is not deliberately broken one sentence/clause per line. Only the free-text description body is checked — YARD tags, fenced/indented code, lists, tables, headings, blockquotes and non-ASCII text are skipped. Disabled by default.

**Default**: Disabled (opt-in, convention)

**Configuration Options**:
```yaml
Documentation/UnderfilledLines:
  Enabled: true
  Severity: convention
  MaxLength: 120           # target width (match your Documentation/LineLength)
  MinTrailingSpace: 20     # only flag when the widest line wastes >= this many columns
  MinParagraphLines: 2     # never flag a single-line description
  SentenceEndChars: ['.', '?', '!', ':', ';']  # lines ending here are intentional breaks
  SkipNonAscii: true       # skip CJK/emoji paragraphs (String#length != display width)
```

**Example Violation**:
```ruby
# Bad: prose wraps at ~55 columns when 120 are available
# Processes the incoming payload and returns a normalized
# hash that downstream consumers can rely on for routing.
def process(payload)
end

# Good: prose fills the available width before wrapping
# Processes the incoming payload and returns a normalized hash that downstream
# consumers can rely on for routing.
def process(payload)
end
```

**Note**: Projects that use semantic line breaks (one sentence/clause per line, see [sembr.org](https://sembr.org)) are never flagged.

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

### Documentation/DuplicateNamespaceComment

**Description**: Detects namespaces (modules and classes) that carry a YARD documentation comment in more than one file. When a namespace is reopened across files and documented in several of them, YARD merges the reopenings into a single object and keeps only one docstring — the last documented reopening wins, silently, with no warning — so competing descriptions are lost. This is a common accident for shared namespaces (e.g. `Users` or `Users::Operations`) spread across many files; a leaf object such as `Users::Operations::Create` defined in a single file is never affected. Because YARD does not record which reopening carried a comment, the validator re-reads each definition site to detect the documented ones (ignoring blank-line-detached comments and directive/magic comments such as `frozen_string_literal`, `rubocop:`, and `:nodoc:`), and reports one offense per namespace documented in two or more files — noting when the docstrings differ, meaning content is actually lost. Enabled by default.

**Default**: Enabled (warning)

**Configuration Options**:
```yaml
Documentation/DuplicateNamespaceComment:
  Enabled: true
  Severity: warning
```

**Example Violation**:
```ruby
# a.rb
# Handles user operations
module Users
  class Create; end
end

# b.rb
# Bad: the Users namespace is documented again here; YARD keeps only one
#      docstring and silently discards the other
# User-related helpers
module Users
  class Update; end
end

# Good: document the namespace in exactly one file, and reopen it bare elsewhere
# b.rb
module Users
  class Update; end
end
```

**Notes**:
- Only modules and classes are checked; methods and constants are ignored.
- A comment separated from the definition by a blank line, or one consisting solely of directives/magic comments, does not count as documentation.
- The message lists every documented location and flags when the discarded docstrings differ from the one YARD keeps.

### Documentation/ReferenceTypo

**Description**: Detects probable typos in method and constant names referenced from documentation: `{Foo#bar}` links in docstring and tag text (including `@overload` docstrings), and `@see` targets. A reference is reported when it does not resolve in the YARD registry and a close match exists for its misspelled part: the method or constant name, or the namespace of a method reference. The offense names the reference and suggests the closest name (found with Ruby's `DidYouMean`). Enabled by default.

**Default**: Enabled (warning)

**Configuration Options**:
```yaml
Documentation/ReferenceTypo:
  Enabled: true
  Severity: warning
```

The strict template (`yard-lint --init --strict`) sets `Severity: error`.

**Example Violation**:
```ruby
# Bad: reports Reference 'Parser#prase' does not resolve (did you mean 'Parser#parse'?)
# Delegates to {Parser#prase}
def call
end

# Good: link to an existing method
# Delegates to {Parser#parse}
def call
end
```

**Checked reference forms**:
- Methods: `{Foo::Bar#baz}`, `{Foo.baz}`, or a namespace-relative `{#baz}`
- Constants: `{Foo}`, `{Foo::Bar}`, `{::Foo::BAR}` (a misspelled namespace in a method reference, such as `{App::Wroker#run}`, is reported too)

**Notes** (to keep false positives low):
- References into namespaces YARD does not know (stdlib, other gems) are skipped.
- Methods that a loaded Ruby ancestor may define (e.g. `{#to_s}`) are skipped.
- Names with no close match are not reported.
- Code spans, fenced and indented code blocks, and `@example` tags are skipped.
- A bare constant such as `{Kafka}` is only compared with constants of the enclosing namespaces, never with top-level ones, so a constant of a gem YARD did not parse is not reported as a typo of a similar project name.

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

**Description**: Validates type definitions in `@param`, `@return`, `@option` tags against valid Ruby classes. Accepts all built-in Ruby classes, constants, and a set of YARD pseudo-types (`nil`, `true`, `false`, `self`, `void`, `undefined`, `unspecified`, `unknown`, and `Boolean`).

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
  # Opt-in: flag CamelCase type names that are neither loaded Ruby constants nor
  # defined in the analyzed codebase's YARD registry (catches typos like `Strng`).
  StrictConstantNames: false
```

**StrictConstantNames** (default `false`): By default the type check is lenient — any syntactically valid constant name is accepted, so a misspelled class name like `Strng` is not flagged. With `StrictConstantNames: true`, a CamelCase type that is neither a loaded Ruby constant nor resolvable in the analyzed codebase's YARD registry is reported. It is **off by default** because a type defined only in an un-analyzed dependency would otherwise be flagged — add such types to `ExtraTypes` to silence them. The strict template (`yard-lint --init --strict`) enables this option.

**Example Violation**:
```ruby
# Bad: InvalidClassName is not a valid Ruby class
# @param user [InvalidClassName] the user
def process(user)
end

# Caught only with StrictConstantNames: true (a typo, not a real constant)
# @return [Strng] the rendered output
def render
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

**Description**: Enforces the Hash and Array collection style set by `EnforcedStyle`: `long` (`Hash{K => V}`, `Array<String>`; default, YARD standard) or `short` (`{K => V}`, `<String>`).

**Default**: Enabled (convention)

**Configuration Options**:
```yaml
Tags/CollectionType:
  Enabled: true
  Severity: convention
  ValidatedTags: [param, option, return, yieldreturn, yieldparam, raise]
  EnforcedStyle: long  # 'long' for Hash{K => V} (YARD standard), 'short' for {K => V}
```

**Example Violation**:
```ruby
# Bad: Using Hash<K, V> syntax (with EnforcedStyle: long)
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

**Configuration Options**:
```yaml
Tags/OptionTags:
  Enabled: true
  Severity: warning
  ParameterNames:  # Parameters treated as options hashes
    - options
    - opts
    - kwargs
```

### Tags/ExampleSyntax

**Description**: Validates Ruby syntax in `@example` tags. Every `@example` body is compiled as Ruby, so by default an irb/pry session, its `=>` output, or a shell `$` transcript is reported as a syntax error.

**Default**: Enabled (warning)

**Configuration Options**:
```yaml
Tags/ExampleSyntax:
  Enabled: true
  Severity: warning
  # Opt-in: skip @example blocks that are interactive console transcripts
  # (irb/pry sessions, their `=>` output, or shell `$` prompts) rather than
  # runnable Ruby. Off by default so a genuine syntax error is not hidden.
  SkipNonRuby: false
```

**SkipNonRuby** (default `false`): When `true`, `@example` blocks that look like interactive console transcripts (irb/pry sessions, lines showing `=>` output, or shell `$` prompts) are skipped instead of being compiled as Ruby. It is **off by default** so that a real syntax error in an ordinary example is not silently hidden.

**Example Violation**:
```ruby
# Bad: Invalid Ruby syntax in example
# @example
#   user = User.new(
def create_user
end

# Skipped only with SkipNonRuby: true (an irb transcript, not runnable Ruby)
# @example
#   irb> User.new(name: 'John')
#   => #<User name="John">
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

**DisabledCops**: Applies to RuboCop only. With StandardRB it has no effect: configure exclusions in `.standard.yml`.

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

**Description**: Detects informal notation patterns and suggests proper YARD tags. Fenced (` ``` `) code blocks are always skipped.

**Default**: Enabled (warning)

**Configuration Options**:
```yaml
Tags/InformalNotation:
  Enabled: true
  Severity: warning
  CaseSensitive: false
  RequireStartOfLine: true
  # Opt-in: also skip 4-space/tab indented Markdown code blocks (not just
  # fenced ``` blocks). Off by default — indented text is also used for list
  # continuations and wrapped prose, which would then be skipped too.
  SkipIndentedCodeBlocks: false
```

**SkipIndentedCodeBlocks** (default `false`): The validator always skips fenced (` ``` `) code blocks. With `SkipIndentedCodeBlocks: true`, 4-space/tab indented Markdown code blocks are skipped too, so informal-looking text inside an indented code sample (e.g. `Note:`) is not flagged. It is **off by default** because indented text is also used for list continuations and wrapped prose.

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

### Tags/TagSeparator

**Description**: Enforces a blank line between *every* pair of consecutive YARD tags. This is a stricter sibling of `Tags/TagGroupSeparator`: where `TagGroupSeparator` only separates different tag *groups* (and therefore can never separate two tags of the same type, such as sibling `@param` tags), `TagSeparator` requires a blank line between all consecutive tags.

**Default**: Disabled (opt-in, convention)

**Configuration Options**:
```yaml
Tags/TagSeparator:
  Enabled: true
  Severity: convention
  # Tags that may immediately follow the previous tag without a blank line.
  # Useful for @option tags, which document keys of a preceding @param hash
  # and read best when clustered directly beneath it.
  Exempt: []
  # Also require a blank line between the description and the first tag.
  RequireAfterDescription: false
```

**Example**:
```ruby
# Bad: no blank line between consecutive tags
# @param organization_id [String] the organization ID
# @param id [String] the pet ID
# @return [Pet] the pet object
def call(organization_id, id)
end

# Good: a blank line separates every tag
# @param organization_id [String] the organization ID
#
# @param id [String] the pet ID
#
# @return [Pet] the pet object
def call(organization_id, id)
end
```

**Exempt option** — allow `@option` tags to cluster directly under their `@param`:
```yaml
Tags/TagSeparator:
  Enabled: true
  Exempt:
    - option
```
```ruby
# Valid with the configuration above:
# @param opts [Hash] the options
# @option opts [String] :name the name
# @option opts [Integer] :age the age
#
# @return [void]
def configure(opts)
end
```

**Notes**:
- All visibility levels (public, protected, private) are checked.
- The free-form description may sit directly above the first tag unless `RequireAfterDescription: true` is set. `Exempt` never applies to the description → first-tag transition.
- Indented `@`-leading lines inside an `@example` body (e.g. an instance variable like `@result`) are treated as tag content, not as new tags.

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

### Tags/OverloadConsistency

**Description**: Checks the tags of each `@overload` against that overload's own signature. YARD checks `@param` names only against the method's own signature, never the tags inside an `@overload`. This validator reports:
- a `@param` that names no parameter of that overload
- a parameter with no `@param`, when the overload documents at least one other parameter (splat and block parameters are not required)
- an overload with no `@return`, when another overload of the method has one and the method docstring has none

**Default**: Enabled (warning)

**Configuration Options**:
```yaml
Tags/OverloadConsistency:
  Enabled: true
  Severity: warning
```

The strict template (`yard-lint --init --strict`) sets `Severity: error`.

**Example Violation**:
```ruby
# Bad: reports Overload 'fetch(key)' documents @param 'name', which is not in its signature
#   and Overload 'fetch(key)' has no @param for 'key'
# @overload fetch(key)
#   @param name [String] the key
#   @return [Object]
def fetch(*args); end

# Good: each overload documents its own parameters
# @overload fetch(key)
#   @param key [String] the key
#   @return [Object]
def fetch(*args); end
```

**Notes**:
- A `@param` on the method docstring counts for every overload.
- An overload that documents no parameter is not checked for missing `@param` tags.
- Overloads that forward arguments (`...`) or take anonymous `*`, `**` or `&` parameters are not checked for unknown names.
- All visibility levels (public, protected, private) are checked.

## Warnings Validators

These validators catch YARD parser errors and documentation issues.

### Warnings/SyntaxError

**Description**: Detects Ruby files that YARD cannot parse. A file with a syntax error used to be silently skipped — it registered no objects, produced no offense, and a run could exit `0` over code that does not even parse. The parser error is now surfaced as an offense (with file and line), so the run exits non-zero.

**Default**: Enabled (error)

**Message**: `File could not be parsed by YARD and was skipped: <details>`

**Example**:
```ruby
# Bad: this file does not parse — reported instead of skipped
def broken(
  # missing closing paren and body
```

**Disable** (to restore the old silent-skip behaviour):
```yaml
Warnings/SyntaxError:
  Enabled: false
```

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

**Configuration Options**:
```yaml
Semantic/AbstractMethods:
  Enabled: true
  Severity: warning
  # Body lines matching any of these patterns (compiled as regexps) do not count
  # as a real implementation. Defaults cover the common raise-NotImplementedError forms.
  AllowedImplementations:
    - 'raise NotImplementedError'
    - 'raise NotImplementedError, ".+"'
```

**AllowedImplementations**: A list of patterns (compiled as regular expressions) describing body lines that are allowed in an `@abstract` method without counting as a real implementation. Defaults to the two `raise NotImplementedError` forms shown above; override it to allow other placeholder bodies (for example a custom `raise AbstractMethodError`). A multi-line `raise NotImplementedError, "message"` is matched even when the message spills onto a continuation line.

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
