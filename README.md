# FoldCheck GitHub Action

Automatically audit your built HTML or preview URL across **13 simulated foldable phone profiles (52 postures)** on every Pull Request, post a clean Markdown summary in PR comments, and fail the build on high-severity layout regressions.

Powered by the zero-dependency `foldcheck` CLI and **[foldcheck.com](https://foldcheck.com/)**.

## Quick Setup (5 Lines)

Add `.github/workflows/foldcheck.yml` to your repository:

```yaml
name: Foldable Layout Audit
on: [pull_request]

permissions:
  contents: read
  pull-requests: write

jobs:
  foldcheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: richduan999/foldcheck-action@v1
        with:
          target: ./dist/index.html
          device: iphone-duo
          all-states: 'true'
          fail-on: high
```

## Inputs

| Input | Default | Description |
|---|---|---|
| `target` | *(required)* | Local HTML file path (e.g. `./dist/index.html`) or live preview URL |
| `device` | `iphone-duo` | Target device ID (`iphone-duo`, `z-fold-7`, `z-trifold`, `mate-xt`, `pura-x`, etc.) |
| `all-states` | `'true'` | Audit all 4 postures (`cover`, `inner`, `split`, `landscape`) for `device` |
| `all-devices` | `'false'` | Audit all 13 devices × 4 states (52 simulated viewports) |
| `fail-on` | `'high'` | Exit non-zero on severity `>= high`, `medium`, or `low` (empty string disables failure) |
| `comment-pr` | `'true'` | Post Markdown report table to Pull Request comments |

## Note on Simulation Scope

This action runs static/CSS viewport checks against simulated foldable dimensions. It catches overflow, rigid widths, crease-straddling modals, and short-viewport sticky occlusion before merge, and complements (rather than replaces) physical device QA.

## Related Links

- Interactive 3D Simulator: https://foldcheck.com/
- CLI Source & Docs: https://github.com/richduan999/foldcheck-cli · https://foldcheck.com/cli
- 12-Point Foldable QA Checklist: https://foldcheck.com/iphone-duo-website-checklist
- Adaptive CSS SDK: https://github.com/richduan999/foldable-css-sdk · https://foldcheck.com/sdk

## License

MIT
