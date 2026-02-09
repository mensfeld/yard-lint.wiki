# Installation

This guide covers installing YARD-Lint in your Ruby or Ruby on Rails project.

## Table of Contents

- [Basic Installation](#basic-installation)
- [Installation Methods](#installation-methods)
- [Platform-Specific Notes](#platform-specific-notes)
- [Verifying Installation](#verifying-installation)
- [Upgrading](#upgrading)
- [Troubleshooting](#troubleshooting)

## Basic Installation

### Using Bundler (Recommended)

Add YARD-Lint to your application's Gemfile:

```ruby
# Gemfile
group :development do
  gem 'yard-lint'
end
```

Then execute:

```bash
bundle install
```

### Standalone Installation

Install the gem directly:

```bash
gem install yard-lint
```

## Installation Methods

### For Ruby Projects

```ruby
# Gemfile
group :development do
  gem 'yard-lint'
end
```

### For Rails Projects

```ruby
# Gemfile
group :development do
  gem 'yard-lint'
  gem 'yard'  # If not already included
end
```

### System-Wide Installation

```bash
gem install yard-lint
```

Note: System-wide installation may require `sudo` on some systems.

## Platform-Specific Notes

### macOS

No special configuration required. Works with both system Ruby and rbenv/RVM installations.

### Linux

Works with all major distributions. For system-wide installation:

```bash
# Debian/Ubuntu
sudo gem install yard-lint

# Fedora/RHEL
sudo gem install yard-lint
```

### Windows

YARD-Lint works on Windows with Ruby installed via:
- RubyInstaller
- WSL (Windows Subsystem for Linux)

## Verifying Installation

After installation, verify YARD-Lint is working:

```bash
# Check version
yard-lint --version

# Generate config file
yard-lint --init

# Run on a directory
yard-lint lib/
```

You should see output similar to:

```
YARD-Lint v1.x.x
```

## Upgrading

### Upgrading via Bundler

Update your Gemfile to the new version (or use `~>` for automatic patch updates):

```ruby
gem 'yard-lint', '~> 1.0'
```

Then run:

```bash
bundle update yard-lint
```

### Upgrading Configuration

After upgrading YARD-Lint, update your configuration file to include new validators:

```bash
yard-lint --update
```

This command will:
- Add any new validators introduced in the latest version (with default settings)
- Remove obsolete validators that no longer exist
- Preserve all your existing configuration settings

### Upgrading from Pre-1.0 Versions

If upgrading from a pre-1.0 version, you may need to regenerate your configuration:

```bash
# Backup your old config
cp .yard-lint.yml .yard-lint.yml.backup

# Generate new config
yard-lint --init --force

# Manually merge your custom settings from the backup
```

## Troubleshooting

### "Command not found: yard-lint"

**Cause**: The gem's executable path is not in your `$PATH`.

**Solution**:
```bash
# Find where bundler installs executables
bundle show yard-lint

# Run with bundle exec
bundle exec yard-lint --version

# Or add to your shell profile
export PATH="$PATH:$(bundle show --paths | head -1)/bin"
```

### "Cannot find gem 'yard-lint'"

**Cause**: Gem not installed in current Ruby environment.

**Solution**:
```bash
# Check which Ruby you're using
which ruby
ruby --version

# Install for current Ruby
gem install yard-lint

# Or use bundler
bundle install
```

### Version Conflicts

**Cause**: Conflicting gem versions in your bundle.

**Solution**:
```bash
# Update bundle
bundle update yard-lint

# Or specify version in Gemfile
gem 'yard-lint', '~> 1.0'
```

### Permission Errors

**Cause**: Insufficient permissions for system-wide installation.

**Solution**:
```bash
# Use bundler instead of system install
bundle install

# Or use sudo (not recommended)
sudo gem install yard-lint
```

## Next Steps

After installation:

1. **Generate Configuration**: Run `yard-lint --init` to create `.yard-lint.yml`
2. **Configure Validators**: See [Configuration](Configuration) guide
3. **Run First Lint**: Try `yard-lint lib/` on your codebase
4. **Adopt Incrementally**: See [Incremental Adoption](Incremental-Adoption) for existing projects

## See Also

- [Configuration](Configuration) - Configure YARD-Lint for your project
- [Quick Start Guide](https://github.com/mensfeld/yard-lint#usage) - Get started quickly
- [Troubleshooting](Troubleshooting) - Common issues and solutions
