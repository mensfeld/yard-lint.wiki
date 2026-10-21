# YARD-Lint Wiki

Welcome to the YARD-Lint documentation wiki! YARD-Lint is a comprehensive linter for YARD documentation that helps you maintain clean, consistent, and complete documentation in your Ruby and Ruby on Rails projects.

## Quick Navigation

### Getting Started
- **[Installation](Installation)** - Installation guide, platform notes, and troubleshooting
- **Quick Start** - See the [main README](https://github.com/mensfeld/yard-lint#usage) for quick start guide

### Core Documentation
- **[Configuration](Configuration)** - Complete configuration guide with YAML examples, inheritance, validation, and per-validator settings
- **[Validators](Validators)** - Complete reference for all 39 validators with options, defaults, and examples
- **[Features](Features)** - All features explained with examples and use cases

### Adoption & Workflows
- **[Incremental Adoption](Incremental-Adoption)** - Adopt YARD-Lint on existing projects using `--auto-gen-config` workflow
- **[Diff Mode](Diff-Mode)** - Lint only changed files for CI/CD, pre-commit hooks, and legacy codebases
- **[Advanced Usage](Advanced-Usage)** - CLI options, JSON output, coverage statistics, example style validation, and running specific validators

### Integration
- **[CI/CD Integration](CI-CD-Integration)** - GitHub Actions, GitLab CI, CircleCI, Jenkins, pre-commit hooks, and badge generation
- **[Troubleshooting](Troubleshooting)** - Common errors, FAQ, performance tips, and configuration problems

## Quick Links by Task

### I want to...
- **Install YARD-Lint** → [Installation](Installation)
- **Configure YARD-Lint** → [Configuration](Configuration)
- **Adopt on existing project** → [Incremental Adoption](Incremental-Adoption)
- **Only lint changed files** → [Diff Mode](Diff-Mode)
- **Add to CI/CD pipeline** → [CI/CD Integration](CI-CD-Integration)
- **Surface offenses in GitHub code scanning** → [SARIF output](Advanced-Usage#sarif-output-format)
- **Understand a specific validator** → [Validators](Validators) or run `yard-lint --explain VALIDATOR` ([docs](Advanced-Usage#explaining-a-validator))
- **Fix a configuration error** → [Troubleshooting](Troubleshooting)
- **Check documentation coverage** → [Advanced Usage](Advanced-Usage#documentation-coverage-statistics)
- **Validate code examples** → [Advanced Usage](Advanced-Usage#validating-code-example-style)

## Quick Links by Topic

### Configuration
- [Basic configuration](Configuration#configuration-file)
- [Configuration inheritance](Configuration#configuration-inheritance)
- [Per-validator exclusions](Configuration#per-validator-exclusions)
- [Global settings reference](Configuration#global-settings)
- [Configuration validation](Configuration#configuration-validation)

### Validators
- [Complete validator table](Validators#validator-reference-table)
- [Documentation validators](Validators#documentation-validators)
- [Tags validators](Validators#tags-validators)
- [Warnings validators](Validators#warnings-validators)
- [Semantic validators](Validators#semantic-validators)

### Workflows
- [Incremental adoption with --auto-gen-config](Incremental-Adoption)
- [Diff mode for changed files only](Diff-Mode)
- [Pre-commit hooks](CI-CD-Integration#pre-commit-hooks)
- [GitHub Actions examples](CI-CD-Integration#github-actions)

## Contributing

Found a bug or have a feature request? Please open an issue on the [main repository](https://github.com/mensfeld/yard-lint/issues).

## License

YARD-Lint is available as open source under the terms of the [MIT License](https://opensource.org/licenses/MIT).
