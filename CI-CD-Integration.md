# CI/CD Integration

Integrate YARD-Lint into your continuous integration and deployment pipelines.

## Table of Contents

- [GitHub Actions](#github-actions)
- [GitLab CI](#gitlab-ci)
- [CircleCI](#circleci)
- [Jenkins](#jenkins)
- [Pre-Commit Hooks](#pre-commit-hooks)
- [Pre-Push Hooks](#pre-push-hooks)
- [Badge Generation](#badge-generation)
- [Best Practices](#best-practices)

## GitHub Actions

### Basic Configuration

```yaml
# .github/workflows/yard-lint.yml
name: YARD-Lint
on: [push, pull_request]

jobs:
  lint:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Set up Ruby
        uses: ruby/setup-ruby@v1
        with:
          ruby-version: '3.4'
          bundler-cache: true

      - name: Run YARD-Lint
        run: bundle exec yard-lint lib/
```

### Pull Request Only (Recommended)

```yaml
# .github/workflows/yard-lint.yml
name: YARD-Lint
on: [pull_request]

jobs:
  lint:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # Important for --diff mode

      - name: Set up Ruby
        uses: ruby/setup-ruby@v1
        with:
          ruby-version: '3.4'
          bundler-cache: true

      - name: Run YARD-Lint on changed files
        run: |
          bundle exec yard-lint \
            lib/ \
            --diff origin/${{ github.base_ref }}
```

### With Coverage Enforcement

```yaml
# .github/workflows/yard-lint.yml
name: Documentation Quality
on: [pull_request]

jobs:
  lint:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Set up Ruby
        uses: ruby/setup-ruby@v1
        with:
          ruby-version: '3.4'
          bundler-cache: true

      - name: Check documentation coverage
        run: |
          bundle exec yard-lint \
            lib/ \
            --diff origin/${{ github.base_ref }} \
            --min-coverage 90 \
            --stats
```

### Matrix Testing (Multiple Ruby Versions)

```yaml
# .github/workflows/yard-lint.yml
name: YARD-Lint
on: [pull_request]

jobs:
  lint:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        ruby-version: ['3.3', '3.4', '4.0']

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Set up Ruby ${{ matrix.ruby-version }}
        uses: ruby/setup-ruby@v1
        with:
          ruby-version: ${{ matrix.ruby-version }}
          bundler-cache: true

      - name: Run YARD-Lint
        run: bundle exec yard-lint lib/ --diff origin/${{ github.base_ref }}
```

### Save Report as Artifact

```yaml
# .github/workflows/yard-lint.yml
name: YARD-Lint
on: [pull_request]

jobs:
  lint:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Set up Ruby
        uses: ruby/setup-ruby@v1
        with:
          ruby-version: '3.4'
          bundler-cache: true

      - name: Run YARD-Lint
        run: bundle exec yard-lint lib/ --format json > yard-lint-report.json
        continue-on-error: true

      - name: Upload report
        uses: actions/upload-artifact@v4
        with:
          name: yard-lint-report
          path: yard-lint-report.json
```

### Comment on PR with Results

```yaml
# .github/workflows/yard-lint.yml
name: YARD-Lint
on: [pull_request]

jobs:
  lint:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Set up Ruby
        uses: ruby/setup-ruby@v1
        with:
          ruby-version: '3.4'
          bundler-cache: true

      - name: Run YARD-Lint
        id: yard-lint
        run: |
          OUTPUT=$(bundle exec yard-lint lib/ --diff origin/${{ github.base_ref }} 2>&1 || true)
          echo "output<<EOF" >> $GITHUB_OUTPUT
          echo "$OUTPUT" >> $GITHUB_OUTPUT
          echo "EOF" >> $GITHUB_OUTPUT

      - name: Comment on PR
        uses: actions/github-script@v7
        with:
          script: |
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: '## YARD-Lint Results\n\n```\n${{ steps.yard-lint.outputs.output }}\n```'
            })
```

### GitHub Code Scanning (SARIF)

Emit [SARIF](Advanced-Usage#sarif-output-format) and upload it so offenses appear as inline PR annotations and under **Security → Code scanning**, with alerts tracked across commits:

```yaml
# .github/workflows/yard-lint.yml
name: YARD-Lint
on: [push, pull_request]

permissions:
  contents: read
  security-events: write   # required to upload SARIF

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: ruby/setup-ruby@v1
        with:
          ruby-version: '3.3'
          bundler-cache: true

      - name: Run YARD-Lint (SARIF)
        run: bundle exec yard-lint lib/ --format sarif > yard-lint.sarif
        continue-on-error: true   # still upload when offenses are found

      - name: Upload SARIF
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: yard-lint.sarif
```

Run yard-lint from the repository root so the SARIF paths resolve onto your files.

## GitLab CI

### Basic Configuration

```yaml
# .gitlab-ci.yml
yard-lint:
  stage: test
  image: ruby:3.4
  before_script:
    - bundle install
  script:
    - bundle exec yard-lint lib/
```

### Merge Request Only

```yaml
# .gitlab-ci.yml
yard-lint:
  stage: test
  image: ruby:3.4
  before_script:
    - bundle install
  script:
    - git fetch origin $CI_MERGE_REQUEST_TARGET_BRANCH_NAME
    - bundle exec yard-lint lib/ --diff origin/$CI_MERGE_REQUEST_TARGET_BRANCH_NAME
  only:
    - merge_requests
```

### With Coverage

```yaml
# .gitlab-ci.yml
yard-lint:
  stage: test
  image: ruby:3.4
  before_script:
    - bundle install
  script:
    - bundle exec yard-lint lib/ --min-coverage 80 --stats
  artifacts:
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage.xml
```

### Allow Failure for Warnings

```yaml
# .gitlab-ci.yml
yard-lint:
  stage: test
  image: ruby:3.4
  before_script:
    - bundle install
  script:
    - bundle exec yard-lint lib/
  allow_failure:
    exit_codes: 1  # Allow warnings but report them
```

## CircleCI

### Basic Configuration

```yaml
# .circleci/config.yml
version: 2.1

jobs:
  yard-lint:
    docker:
      - image: cimg/ruby:3.4
    steps:
      - checkout
      - restore_cache:
          keys:
            - v1-dependencies-{{ checksum "Gemfile.lock" }}
      - run:
          name: Install dependencies
          command: bundle install --path vendor/bundle
      - save_cache:
          paths:
            - vendor/bundle
          key: v1-dependencies-{{ checksum "Gemfile.lock" }}
      - run:
          name: Run YARD-Lint
          command: bundle exec yard-lint lib/

workflows:
  version: 2
  build:
    jobs:
      - yard-lint
```

### With Diff Mode

```yaml
# .circleci/config.yml
version: 2.1

jobs:
  yard-lint:
    docker:
      - image: cimg/ruby:3.4
    steps:
      - checkout
      - run:
          name: Fetch base branch
          command: |
            git fetch origin main
      - restore_cache:
          keys:
            - v1-dependencies-{{ checksum "Gemfile.lock" }}
      - run:
          name: Install dependencies
          command: bundle install --path vendor/bundle
      - save_cache:
          paths:
            - vendor/bundle
          key: v1-dependencies-{{ checksum "Gemfile.lock" }}
      - run:
          name: Run YARD-Lint on changed files
          command: bundle exec yard-lint lib/ --diff origin/main

workflows:
  version: 2
  pull-request:
    jobs:
      - yard-lint:
          filters:
            branches:
              ignore: main
```

## Jenkins

### Declarative Pipeline

```groovy
// Jenkinsfile
pipeline {
    agent any

    stages {
        stage('Setup') {
            steps {
                sh 'bundle install'
            }
        }

        stage('YARD-Lint') {
            steps {
                sh 'bundle exec yard-lint lib/'
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'yard-lint-report.json', allowEmptyArchive: true
        }
    }
}
```

### With Diff Mode

```groovy
// Jenkinsfile
pipeline {
    agent any

    stages {
        stage('Setup') {
            steps {
                sh 'bundle install'
            }
        }

        stage('YARD-Lint') {
            when {
                changeRequest()
            }
            steps {
                script {
                    def baseRef = env.CHANGE_TARGET ?: 'main'
                    sh "git fetch origin ${baseRef}"
                    sh "bundle exec yard-lint lib/ --diff origin/${baseRef}"
                }
            }
        }
    }
}
```

### With JSON Report

```groovy
// Jenkinsfile
pipeline {
    agent any

    stages {
        stage('YARD-Lint') {
            steps {
                sh 'bundle exec yard-lint lib/ --format json > yard-lint-report.json || true'
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'yard-lint-report.json'
            publishHTML([
                allowMissing: false,
                alwaysLinkToLastBuild: true,
                keepAll: true,
                reportDir: '.',
                reportFiles: 'yard-lint-report.json',
                reportName: 'YARD-Lint Report'
            ])
        }
    }
}
```

## Pre-Commit Hooks

### Using Git Hooks

Create `.git/hooks/pre-commit`:

```bash
#!/bin/bash
# .git/hooks/pre-commit

echo "Running YARD-Lint on staged files..."

# Run YARD-Lint on staged files
bundle exec yard-lint lib/ --staged

if [ $? -ne 0 ]; then
  echo "❌ YARD-Lint failed. Fix documentation violations before committing."
  exit 1
fi

echo "✅ YARD-Lint passed"
exit 0
```

Make it executable:

```bash
chmod +x .git/hooks/pre-commit
```

### Using pre-commit Framework

Install [pre-commit](https://pre-commit.com/):

```bash
pip install pre-commit
```

Create `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: local
    hooks:
      - id: yard-lint
        name: YARD-Lint
        entry: bundle exec yard-lint
        args: [lib/, --staged]
        language: system
        types: [ruby]
        pass_filenames: false
```

Install hooks:

```bash
pre-commit install
```

### Using Overcommit

Install [overcommit](https://github.com/sds/overcommit):

```bash
gem install overcommit
overcommit --install
```

Create `.overcommit.yml`:

```yaml
PreCommit:
  YardLint:
    enabled: true
    command: ['bundle', 'exec', 'yard-lint', 'lib/', '--staged']
    on_warn: fail
```

## Pre-Push Hooks

Catch violations before pushing to remote:

```bash
#!/bin/bash
# .git/hooks/pre-push

echo "Running YARD-Lint on changed files..."

# Get the remote branch being pushed to
remote="$1"
url="$2"

# Lint files changed since origin/main
bundle exec yard-lint lib/ --diff origin/main

if [ $? -ne 0 ]; then
  echo "❌ YARD-Lint failed. Fix documentation violations before pushing."
  exit 1
fi

echo "✅ YARD-Lint passed"
exit 0
```

Make it executable:

```bash
chmod +x .git/hooks/pre-push
```

## Badge Generation

### GitHub Actions Badge

Add to your README.md:

```markdown
[![YARD-Lint](https://github.com/USERNAME/REPO/actions/workflows/yard-lint.yml/badge.svg)](https://github.com/USERNAME/REPO/actions/workflows/yard-lint.yml)
```

### Custom Coverage Badge

Use [shields.io](https://shields.io/) with dynamic JSON:

1. Generate the coverage badge JSON in CI:
```yaml
- name: Generate coverage badge data
  run: |
    COVERAGE=$(bundle exec yard-lint lib/ --stats | sed -n 's/^Documentation Coverage: \(.*\)%$/\1/p')
    echo "{\"schemaVersion\":1,\"label\":\"docs coverage\",\"message\":\"${COVERAGE}%\",\"color\":\"green\"}" > coverage-badge.json

- name: Upload badge data
  uses: actions/upload-artifact@v4
  with:
    name: coverage-badge
    path: coverage-badge.json
```

2. Add badge to README:
```markdown
![Docs Coverage](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/USERNAME/REPO/badges/coverage-badge.json)
```

## Best Practices

### 1. Run Only on Pull Requests

Don't run on every push to save CI time:

```yaml
on: [pull_request]  # Not [push, pull_request]
```

### 2. Use Diff Mode in CI

Only check changed files:

```yaml
run: bundle exec yard-lint lib/ --diff origin/${{ github.base_ref }}
```

### 3. Different Severities for Different Contexts

Failure severity is set by `FailOnSeverity` in config (default `warning`), not via a CLI flag. Keep per-context configs and select them with `-c`:

```bash
# Pre-commit: block only errors (.yard-lint.pre-commit.yml -> FailOnSeverity: error)
yard-lint --staged -c .yard-lint.pre-commit.yml

# CI: errors and warnings (default FailOnSeverity: warning)
yard-lint --diff main

# Pre-release: all issues (.yard-lint.release.yml -> FailOnSeverity: convention)
yard-lint lib/ -c .yard-lint.release.yml
```

### 4. Cache Dependencies

Speed up CI by caching gems:

```yaml
# GitHub Actions
- uses: ruby/setup-ruby@v1
  with:
    bundler-cache: true

# GitLab CI
cache:
  paths:
    - vendor/bundle
```

### 5. Fail Fast for Errors

Set `FailOnSeverity: error` in a config for quick error-only feedback (there is no CLI flag for it):

```yaml
- name: Quick check for errors
  run: bundle exec yard-lint lib/ -c .yard-lint.errors-only.yml --no-progress
```

### 6. Save Reports as Artifacts

```yaml
- name: Upload YARD-Lint report
  uses: actions/upload-artifact@v4
  with:
    name: yard-lint-report
    path: yard-lint-report.json
  if: always()
```

### 7. Use Quiet Mode for Clean Logs

```yaml
run: bundle exec yard-lint lib/ --quiet --min-coverage 80
```

### 8. Set Explicit Ruby Version

```yaml
ruby-version: '3.4'  # Not 'latest' or '3'
```

### 9. Combine with Other Linters

```yaml
jobs:
  lint:
    steps:
      - run: bundle exec rubocop
      - run: bundle exec yard-lint lib/
      - run: bundle exec brakeman
```

### 10. Document in Contributing Guide

Tell contributors about your CI checks:

```markdown
# Contributing

Your PR must pass:
- RuboCop style checks
- YARD-Lint documentation checks
- RSpec test suite

Run locally before pushing:
\`\`\`bash
bundle exec yard-lint lib/ --diff main
\`\`\`
```

## See Also

- [Diff Mode](Diff-Mode) - Lint only changed files
- [Advanced Usage](Advanced-Usage) - CLI options and JSON output
- [Configuration](Configuration) - Configure validators
- [Incremental Adoption](Incremental-Adoption) - Use with `--auto-gen-config`
