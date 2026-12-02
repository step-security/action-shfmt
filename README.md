# action-shfmt
[![StepSecurity Maintained Action](https://raw.githubusercontent.com/step-security/maintained-actions-assets/main/assets/maintained-action-banner.png)](https://docs.stepsecurity.io/actions/stepsecurity-maintained-actions)

[![Test](https://github.com/step-security/action-shfmt/workflows/Test/badge.svg)](https://github.com/step-security/action-shfmt/actions?query=workflow%3ATest)
[![reviewdog](https://github.com/step-security/action-shfmt/workflows/reviewdog/badge.svg)](https://github.com/step-security/action-shfmt/actions?query=workflow%3Areviewdog)
[![GitHub release (latest SemVer)](https://img.shields.io/github/v/release/step-security/action-shfmt?logo=github&sort=semver)](https://github.com/step-security/action-shfmt/releases)

![demo](https://user-images.githubusercontent.com/3797062/134041779-b016a9cc-efba-4191-a254-656a495cfac8.png)

Run [shfmt](https://github.com/mvdan/sh) with [reviewdog](https://github.com/reviewdog/reviewdog) and post GitHub suggestion comments on Pull Requests.

## Input

```yaml
inputs:
  github_token:
    description: 'GITHUB_TOKEN'
    default: '${{ github.token }}'
  workdir:
    description: 'Working directory relative to the root directory.'
    default: '.'
  ### Flags for reviewdog ###
  level:
    description: 'Report level for reviewdog [info,warning,error]'
    default: 'error'
  filter_mode:
    description: |
      Filtering mode for the reviewdog command [added,diff_context,file,nofilter].
      Default is added.
    default: 'added'
  fail_on_error:
    description: |
      Exit code for reviewdog when errors are found [true,false]
      Default is `false`.
    default: 'false'
  reviewdog_flags:
    description: 'Additional reviewdog flags'
    default: ''
  ### Flags for shfmt ###
  shfmt_flags:
    description: 'flags for shfmt'
    default: ''
  path:
    description: |
      Whitespace-separated files or directories for shfmt to format, relative to workdir.
      Default is '.' (every shell script under workdir).
      An empty or whitespace-only value skips shfmt. Paths are not glob-expanded.
    default: '.'
```

## Usage

```yaml
name: reviewdog
on: [pull_request]
jobs:
  shfmt:
    name: runner / shfmt
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - uses: step-security/action-shfmt@v1
```

### Format only the files a pull request changed

shfmt parses every file passed in `path`, whatever its extension, so filter the
changed files to shell scripts. When none changed, `path` is empty and shfmt is skipped.

```yaml
      - uses: step-security/changed-files@v47
        id: changed
        with:
          files: |
            **/*.sh
            **/*.bash
      - uses: step-security/action-shfmt@v1
        with:
          path: ${{ steps.changed.outputs.all_changed_files }}
```
