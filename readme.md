dts-linter mirror
=================

Mirror of dts-linter package for pre-commit.

For pre-commit: see https://github.com/pre-commit/pre-commit

For dts-linter: see https://github.com/kylebonnici/dts-linter

### Using dts-linter with pre-commit

Add this to your `.pre-commit-config.yaml`:

```yaml
- repo: https://github.com/lonkaars/mirrors-dts-linter
  rev: 0.6.0 # or later
  hooks:
  - id: dts-linter
```
