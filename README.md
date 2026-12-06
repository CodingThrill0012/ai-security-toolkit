# AI Security Toolkit

A curated, community-maintained map of open-source AI security tools, organised by where they fit in the ML and LLM pipeline, with a practical guide to scanning model files for serialization exploits.

**Maintainer:** Divyendu Bhatt
**Status:** Reference material and a starting point. Not a standard, a certification scheme or an endorsement of any tool.

## What is here

| Path | What it is |
|---|---|
| `docs/tool-matrix.md` | 50 open-source tools in six pipeline stages: what each does, how it runs, and a suggested status |
| `docs/pipeline-gates.md` | Where to run which controls across the pipeline, and whether each gate should block or monitor |
| `docs/model-file-scanning.md` | A six-step workflow for scanning model files, and a risk comparison of seven model formats |
| `data/ai-security-tools.csv` | The tool matrix as data, for reuse |

## How to use it

Pick the stage of your pipeline you are working on, read the gate objective, and start with the tools marked *Recommended*. Evaluate the rest against your own context. Run offensive and testing tools only against systems you own or have written authorisation to test.

## Contributing

Corrections, new tools and shared lessons are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Open an issue to suggest or correct a tool, or send a pull request.

## Not covered

This repository lists third-party projects for reference. It does not include their code, and each project has its own licence, maintenance status and risks. It contains no client data, and none should be added.

## Licence

Documents and data are licensed under CC BY 4.0 (see `LICENSE-docs.md`). Any source code in this repository is licensed under Apache 2.0 (see `LICENSE`). See `NOTICE`.

Website: https://dmbhatt.com/open-source.html
