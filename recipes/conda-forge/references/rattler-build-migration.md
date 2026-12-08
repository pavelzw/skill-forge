# Rattler-Build Migration (v0 to v1 Recipe Format)

## Overview

conda-forge is migrating recipes from v0 format (`meta.yaml`) to v1 format (`recipe.yaml`) for use with rattler-build. The migration has two approaches: automated (preferred) and manual (fallback).

## Approach 1: Automated with feedrattler (preferred)

[feedrattler](https://github.com/hadim/feedrattler) automates the conversion and creates a draft PR.

### Run

```bash
pixi exec feedrattler <FEEDSTOCK_NAME>
```

For example:
```bash
pixi exec feedrattler numpy-feedstock
```

This will:
1. Fork the feedstock (if needed)
2. Clone it locally
3. Convert `meta.yaml` to `recipe.yaml` using Conda Recipe Manager
4. Rerender the feedstock
5. Push to your fork
6. Create a draft PR on the upstream feedstock

### Key options

| Flag | Default | Description |
|------|---------|-------------|
| `--rerender / --no-rerender` | enabled | Rerender after conversion |
| `--draft-pr / --no-draft-pr` | enabled | Create draft PR |
| `--branch-name TEXT` | `convert_feedstock_to_v1_recipe_format` | Custom branch name |
| `--local-clone-dir TEXT` | - | Use existing local clone |
| `--log-level TEXT` | INFO | DEBUG, INFO, WARNING, ERROR |

### Authentication

feedrattler uses credentials in this order:
1. `GITHUB_TOKEN` environment variable
2. GitHub CLI (`gh`) configured credentials
3. `--github-token` flag

### After feedrattler runs

1. Check the draft PR for CI status
2. If CI passes, mark the PR as ready for review
3. If CI fails, diagnose and fix the issues (see below)

## Approach 2: Manual migration (fallback)

Use this when feedrattler fails or produces an incorrect conversion.

### Steps

1. Clone the feedstock (from your fork)
2. Read the existing `meta.yaml`
3. Create a new `recipe.yaml` following v1 format
4. Add `conda_build_tool: rattler-build` and `conda_install_tool: pixi` to `conda-forge.yaml`
5. Delete the old `meta.yaml`
6. Commit those changes
7. Rerender: `pixi exec --force-reinstall conda-smithy rerender --commit=all`
8. Lint the recipe: `pixi exec conda-smithy lint --feedstock-dir . recipe/`
9. Test locally: `pixi exec rattler-build build --recipe recipe --variant-config .ci_support/<VARIANT>.yaml` (depends on your system)
10. Submit a draft PR from your fork and check the CI.
11. If CI passes, mark the PR as ready for review.
12. If CI fails, diagnose and fix the issues (see below).

### Key v0 to v1 differences

| Feature | v0 (`meta.yaml`) | v1 (`recipe.yaml`) |
|---------|-------------------|---------------------|
| Jinja syntax | `{{ version }}` | `${{ version }}` |
| Variables | `{% set version = "1.0" %}` | `context:` block |
| Selectors | `# [win]` comments | `if:` / `then:` / `else:` |
| Compiler | `{{ compiler('c') }}` | `${{ compiler('c') }}` |
| Pin compatible | `{{ pin_compatible('pkg') }}` | `${{ pin_compatible('pkg') }}` |
| Test python imports | `test.imports` | `tests[].python.imports` |
| Test commands | `test.commands` | `tests[].script` |
| Package contents tests | not available | `tests[].package_contents` |
| Build script | `build.script` | `build.script` (list of strings) |
| Constraint version of pkg without depending on them | `requirements.run_constrained` | `requirements.run_constraints` |
| Run exports | `build.run_exports` | `run.run_exports` |
| Ignore run exports by name | `build.ignore_run_exports` | `requirements.ignore_run_exports.by_name` |
| Ignore run exports from package | `build.ignore_run_exports_from` | `requirements.ignore_run_exports.from_package` |
| Homepage | `about.home` | `about.homepage` |
| Package hash | `{{ PKG_HASH }}` | `${{ hash }}` |
| Build number | `{{ PKG_BUILDNUM }}` | No direct equivalent, define `build` or `build_number` in context and use `${{ build }}` |

### Common conversion pitfalls

- Forgetting to convert Jinja `{{ }}` to `${{ }}`
- Selector syntax: `# [win]` becomes
```yaml
- if: win
  then:
    - ...
  # optional
  else:
    - ...
```
- Test section restructuring: v1 uses a list of test objects
- `pin_subpackage` and `pin_compatible` syntax changes
- skipping builds is done by listing skipping conditions under `build.skip`, not with selectors

### Best practices

Old `meta.yaml` recipes often contain something like `{% set name = "..." %}`. The `recipe.yaml` equivalent would be setting `context.name` appropriately.
This should not be done anymore for modern recipes. Instead, inline the name in all used places.
