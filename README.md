<!---
SPDX-FileCopyrightText: Copyright 2026, Arm Limited and/or its affiliates.
SPDX-License-Identifier: Apache-2.0
--->

# MLIA LiteRT Converter Plugin

This repository contains the MLIA converter plugin that translates LiteRT /
TensorFlow Lite `.tflite` models into TOSA so they can be consumed by MLIA
backends and target flows that operate on TOSA artifacts.

The package is distributed as `mlia-converters-litert`. When installed, it
registers the transformer name `tflite_to_tosa` with MLIA through the plugin
entry-point system.

[Read the documentation on Arm Developer](https://developer.arm.com/dev-docs/mlia-converters-litert/).

## Table of Contents

- [Overview](#overview)
- [Installation](#installation)
- [How MLIA uses this plugin](#how-mlia-uses-this-plugin)
- [Repository contents](#repository-contents)
- [Reporting bugs](#reporting-bugs)
- [Development (uv)](#development-uv)
- [Documentation](#documentation)
- [Releases](#releases)
- [License](#license)
- [Wheel SBOM](#wheel-sbom)
- [Trademarks and copyrights](#trademarks-and-copyrights)

## Overview

This plugin provides the conversion bridge between LiteRT / TensorFlow Lite
`.tflite` model files and TOSA-based MLIA backends. It gives the wider MLIA
ecosystem a dedicated package for `.tflite`-to-TOSA conversion and keeps
converter logic separate from the core MLIA framework.

The implementation package lives under
`src/mlia/backend/tosa_converter_for_tflite/` and includes:

- Conversion logic.
- Transformer registration.
- Backend installation metadata used by MLIA.

## Installation

Install a [target plugin](https://developer.arm.com/dev-docs/mlia/documentation/#targets-converters-and-visualization)
for your hardware first; it installs MLIA as a dependency. Add this converter
in the same environment only when your workflow needs LiteRT conversion. The
converter alone does not provide target-specific analysis.

```bash
pip install mlia-converters-litert
```

For source-based development with `uv`:

```bash
uv sync --group dev
```

The first check that needs TFLite-to-TOSA conversion installs the converter and
its dependencies in a separate Python environment. They are not installed into
your MLIA environment. To install the converter ahead of a check:

```bash
mlia backend install tosa-converter-for-tflite
```

Use `mlia backend list --runtimes` to inspect available converter versions and
`--show-plan` on a check to see which one it will use. A target's default
profile selects the appropriate converter; `--execution-profile` selects a
different supplied combination.

## How MLIA uses this plugin

MLIA discovers this repository through the `mlia.plugin.transformer` entry
point. When installed, the plugin registers the transformer name
`tflite_to_tosa`.

The package and transformer use different names:

- `tflite_to_tosa` is the transformer name used in MLIA workflows.
- `tosa_converter_for_tflite` is the Python implementation package.

That means downstream MLIA components can:

- Discover the converter without hard-coded import paths.
- Request a LiteRT / TensorFlow Lite `.tflite`-to-TOSA conversion through the
  transformer registry.
- Treat the converter as a separately versioned plugin package.

For more implementation detail, see [docs/README.md](docs/README.md).

## Repository contents

- `src/mlia/backend/tosa_converter_for_tflite/`: implementation package and
  plugin registration.
- `tests/`: unit tests for converter registration and conversion behaviour.
- `pre_commit_hooks/`: local repository hooks shared with CI quality checks.
- `pyproject.toml`: plugin package metadata.
- `runtime/litert/pyproject.toml`: converter dependency versions.

## Reporting bugs

Report bugs by creating GitHub issues. Use the
[`arm/mlia` issue tracker](https://github.com/arm/mlia/issues) by default.

Only open an issue in
[`arm/mlia-converters-litert`](https://github.com/arm/mlia-converters-litert/issues)
when the bug is clearly and specifically in this LiteRT converter plugin.

## Development (uv)

This repository uses `uv` for environment management and test execution. Ensure
the Python version in `.python-version` is available, then install dependencies:

```bash
uv sync --group dev
```

Run unit tests (uses dependencies installed from the package index, including `mlia`):

```bash
uv run pytest --no-success-flaky-report tests/
```

Run a quick test subset:

```bash
uv run pytest --no-success-flaky-report -m "not slow" tests/
```

Lint checks:

```bash
uv run pre-commit run --all-files
```

Build a wheel:

```bash
uv build --wheel
```

## Documentation

Additional repository documentation lives in [docs/README.md](docs/README.md).

## Releases

Latest changes and release history can be found in
[MLIA LiteRT Converter releases](https://github.com/arm/mlia-converters-litert/releases).

## License

This project is licensed under the Apache License 2.0. See
[`LICENSES/Apache-2.0.txt`](LICENSES/Apache-2.0.txt) for the full license text.

## Wheel SBOM

Each wheel includes a software bill of materials (SBOM) listing bundled software
and third-party components. Open the `.whl` file as a ZIP archive to find the
CycloneDX JSON document at
`<distribution>.dist-info/sboms/mlia-converters-litert.cdx.json`.

## Trademarks and copyrights

- Arm is a registered trademark or trademark of Arm Limited (or its subsidiaries) in the U.S. and/or elsewhere.
- TensorFlow is a trademark of Google LLC.
- Linux is the registered trademark of Linus Torvalds in the U.S. and elsewhere.
- Python is a registered trademark of the PSF.
