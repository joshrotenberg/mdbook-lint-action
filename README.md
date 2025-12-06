# mdbook-lint Action

[![GitHub Marketplace](https://img.shields.io/badge/GitHub%20Marketplace-mdbook--lint-blue.svg)](https://github.com/marketplace/actions/mdbook-lint-action)
[![Test Action](https://github.com/joshrotenberg/mdbook-lint-action/actions/workflows/test.yml/badge.svg)](https://github.com/joshrotenberg/mdbook-lint-action/actions/workflows/test.yml)

A GitHub Action for fast markdown linting in mdBook projects using [mdbook-lint](https://github.com/joshrotenberg/mdbook-lint).

## Features

- **Fast Performance**: Built in Rust for high-speed markdown processing
- **80+ Linting Rules**: 55 standard markdown rules, 18 mdBook-specific rules, and 10 content quality rules
- **Auto-fix Support**: Many rules support automatic fixes with `--fix`
- **Security Integration**: SARIF output support for GitHub Security tab
- **Cross-Platform**: Supports Linux, Windows, and macOS runners
- **Zero Dependencies**: Uses prebuilt binaries, no need to install Rust or other tools

## Quick Start

```yaml
name: Lint Documentation

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: joshrotenberg/mdbook-lint-action@v1
        with:
          files: 'docs/**/*.md README.md'
```

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `files` | Files or glob patterns to lint (space-separated) | No | `**/*.md` |
| `config-file` | Path to mdbook-lint configuration file | No | `.mdbook-lint.toml` |
| `fail-on-warnings` | Fail the action on warnings (true/false) | No | `true` |
| `rules` | Comma-separated list of rules to enable/disable | No | - |
| `format` | Output format (human, json, sarif) | No | `human` |
| `output-file` | File to write output to (optional) | No | - |
| `version` | mdbook-lint version to use | No | `latest` |

## Outputs

| Output | Description |
|--------|-------------|
| `violations` | Number of violations found |
| `warnings` | Number of warnings found |
| `errors` | Number of errors found |
| `sarif-file` | Path to generated SARIF file (if format=sarif) |

## Usage Examples

### With Custom File Patterns

```yaml
- uses: joshrotenberg/mdbook-lint-action@v1
  with:
    files: 'src/**/*.md docs/**/*.md *.md'
    fail-on-warnings: 'false'
```

### With Configuration File

```yaml
- uses: joshrotenberg/mdbook-lint-action@v1
  with:
    config-file: '.mdbook-lint.toml'
    fail-on-warnings: 'true'
```

### JSON Output for Processing

```yaml
- uses: joshrotenberg/mdbook-lint-action@v1
  id: lint
  with:
    format: 'json'
    output-file: 'lint-results.json'

- name: Process Results
  run: |
    echo "Found ${{ steps.lint.outputs.violations }} violations"
    cat lint-results.json | jq '.total_violations'
```

### SARIF Output for Security Integration

```yaml
- uses: joshrotenberg/mdbook-lint-action@v1
  with:
    format: 'sarif'
    fail-on-warnings: 'false'  # Don't fail, just report
```

This automatically uploads results to GitHub's Security tab.

### Custom Rules

```yaml
- uses: joshrotenberg/mdbook-lint-action@v1
  with:
    rules: 'MD013,MD040,MDBOOK001'  # Only check these rules
```

### Continue on Error

```yaml
- uses: joshrotenberg/mdbook-lint-action@v1
  id: lint
  continue-on-error: true
  with:
    fail-on-warnings: 'true'

- name: Comment on PR
  if: failure()
  uses: actions/github-script@v7
  with:
    script: |
      github.rest.issues.createComment({
        issue_number: context.issue.number,
        owner: context.repo.owner,
        repo: context.repo.repo,
        body: `Documentation linting failed with ${{ steps.lint.outputs.violations }} violations.`
      })
```

## Configuration

### Configuration File

Create a `.mdbook-lint.toml` file in your repository root:

```toml
fail-on-warnings = true
disabled-rules = ["MD013"]  # Disable line length rule

[rules.MD013]
line-length = 100
ignore-code-blocks = true

[rules.MD040]
allowed-languages = ["bash", "rust", "yaml"]
```

### Supported Formats

- **TOML** (recommended): `.mdbook-lint.toml`
- **YAML**: `.mdbook-lint.yaml` or `.mdbook-lint.yml`  
- **JSON**: `.mdbook-lint.json`

## Rules Reference

The action supports 80+ rules across three categories:

### Standard Markdown Rules (MD001-MD059)

55 markdownlint-compatible rules for general markdown quality:

- **MD001**: Heading levels should only increment by one level at a time
- **MD013**: Line length should not exceed configured maximum  
- **MD040**: Fenced code blocks should have a language specified
- **MD047**: Files should end with a single newline character
- And many more...

### mdBook-Specific Rules (MDBOOK001-025)

18 rules specific to mdBook projects:

- **MDBOOK001**: Fenced code blocks should have language tags
- **MDBOOK002**: Relative links should point to existing files
- **MDBOOK003**: SUMMARY.md structure validation
- **MDBOOK004**: Heading title uniqueness across documents
- **MDBOOK005**: Orphaned files detection
- **MDBOOK006**: Cross-reference link validation
- **MDBOOK007**: Include file validation
- And more for Rust code blocks, templates, and mdBook directives...

### Content Quality Rules (CONTENT001-011)

10 rules for documentation quality:

- **CONTENT001**: No TODO/FIXME comments
- **CONTENT002**: No placeholder text
- **CONTENT003**: Minimum chapter content
- **CONTENT006**: No broken internal links
- **CONTENT007**: Consistent terminology
- **CONTENT010**: Link text quality (no "click here")
- **CONTENT011**: Use present tense in documentation

Run `mdbook-lint rules --detailed` locally to see all available rules.

## Platform Support

The action supports all GitHub-hosted runners:

- **Linux**: `ubuntu-latest`, `ubuntu-20.04`, `ubuntu-22.04`
- **Windows**: `windows-latest`, `windows-2019`, `windows-2022`  
- **macOS**: `macos-latest`, `macos-11`, `macos-12`, `macos-13` (Intel), `macos-14` (Apple Silicon)

## Advanced Usage

### Matrix Strategy

```yaml
strategy:
  matrix:
    docs-path: ['docs/', 'guides/', 'tutorials/']
steps:
  - uses: actions/checkout@v4
  - uses: joshrotenberg/mdbook-lint-action@v1
    with:
      files: '${{ matrix.docs-path }}**/*.md'
```

### Conditional Execution

```yaml
- name: Get changed files  
  id: changes
  run: |
    echo "files=$(git diff --name-only ${{ github.event.before }} ${{ github.sha }} | grep '\.md$' | tr '\n' ' ')" >> $GITHUB_OUTPUT

- uses: joshrotenberg/mdbook-lint-action@v1
  if: steps.changes.outputs.files != ''
  with:
    files: ${{ steps.changes.outputs.files }}
```

### Save Artifacts

```yaml
- uses: joshrotenberg/mdbook-lint-action@v1
  with:
    format: 'json'
    output-file: 'lint-report.json'
    fail-on-warnings: 'false'

- uses: actions/upload-artifact@v4
  with:
    name: lint-report
    path: lint-report.json
```

## Troubleshooting

### Common Issues

**Action fails with "command not found"**
- The installation script may have failed. Check the installation step logs.
- Try specifying a specific version instead of 'latest'.

**No files found to lint**
- Check your file patterns. Use quotes around glob patterns.
- Verify files exist with: `files: '**/*.md'`

**Configuration file not found**
- Ensure the config file exists in your repository root.
- Check the file path and name are correct.

### Debug Mode

Enable debug logging by setting:

```yaml
- uses: joshrotenberg/mdbook-lint-action@v1
  env:
    RUNNER_DEBUG: 1
```

## Contributing

Contributions are welcome! Please see the [mdbook-lint Contributing Guide](https://github.com/joshrotenberg/mdbook-lint/blob/main/CONTRIBUTING.md) for details.

## License

MIT OR Apache-2.0

## Related Projects

- **[mdbook-lint](https://github.com/joshrotenberg/mdbook-lint)**: The core linting library
- **[mdBook](https://github.com/rust-lang/mdBook)**: The static site generator for Rust documentation