[![Rhizomatics Open Source](https://img.shields.io/badge/rhizomatics%20open%20source-lightseagreen)](https://github.com/rhizomatics) [![managed by hq](https://raw.githubusercontent.com/rhizomatics/hq/main/assets/badge-managed-by-hq.svg)](https://hq.rhizomatics.org.uk/)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/rhizomatics/hq-seed/blob/main/LICENSE)

# HQ Seed

The repo to start your own HQ from: a central, product-oriented management repo for running many open source
projects with agents and scripts. Your HQ records which seed release it came from, so it can keep taking later
releases without losing your own changes.

> **Experimental, no release yet.** The seed is being extracted from [Rhizomatics HQ](https://hq.rhizomatics.org.uk/),
> and isn't ready to start an HQ from. Progress is tracked in the
> [HQ Seed project](https://github.com/rhizomatics/hq/blob/main/projects/active/hq-seed.md).

## What's here so far

- `hq.toml`: your org, product lines, platforms and distributions, with every setting documented in the header
- `products.toml`: your products, empty apart from a commented example
- `design/design_principles.md`: the principles HQ is built on

## Development

Tools are managed by [mise](https://mise.jdx.dev/) and commit hooks run through [prek](https://prek.j178.dev/):

```sh
mise install
prek install
```

## Licence

[Apache 2.0](LICENSE)
