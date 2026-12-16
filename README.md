# rpc-lunar-node

![CI](https://img.shields.io/github/actions/workflow/status/fidehlg89636/rpc-lunar-node/ci.yml?branch=main&label=CI) ![Python](https://img.shields.io/badge/python-3.9+-blue) ![License](https://img.shields.io/github/license/fidehlg89636/rpc-lunar-node?color=blue) ![Version](https://img.shields.io/badge/version-3.3.9-green)

rpc-lunar-node is a command-line tool for processing and transforming text files with configurable pipelines. It reads input files, applies line-by-line transformations (trim, uppercase, line numbering), and writes results with colored, structured terminal output via Rich. Supports YAML configuration files and verbose logging mode.

## Features

- Rich terminal output with colored, structured formatting and progress indicators
- Line-by-line text processing with configurable trim, uppercase, and line numbering
- Click-based CLI with --input, --output, --config, and --verbose options
- YAML configuration file support for reusable processing pipelines
- Pytest test suite with coverage for core processing logic
- Full type annotations with mypy/pyright compatibility

## Prerequisites

- Python 3.9 or higher
- pip or pipx for installation

## Installation

```bash
pip install rpc-lunar-node
# or
pipx install rpc-lunar-node
# or from source
git clone https://github.com/fidehlg89636/rpc-lunar-node.git
cd rpc-lunar-node && pip install -e .
```

## Usage

```bash
# Process a file with default settings
rpc-lunar-node --input data.txt --output result.txt

# Use a YAML config file and verbose logging
rpc-lunar-node --config config.yaml --verbose

# Pipe from stdin
cat data.txt | rpc-lunar-node --output -

# Show help and version
rpc-lunar-node --help
rpc-lunar-node --version
```

The processing pipeline reads each line, trims whitespace, optionally uppercases, and adds line numbers:
```
0001 | Hello World
0002 | Foo Bar
```

## Project Structure

```
rpc-lunar-node/
├── src/rpc_lunar_node/
│   ├── __init__.py
│   └── cli.py
├── tests/
│   └── test_cli.py
├── pyproject.toml
├── README.md  LICENSE  CHANGELOG.md  CONTRIBUTING.md  CODE_OF_CONDUCT.md
├── .github/
│   ├── workflows/ci.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
└── .gitignore
```

## Running Tests

```bash
pytest
# with coverage report
pytest --cov=src --cov-report=term-missing
```

## FAQ

**Is this production-ready?**
Yes, rpc-lunar-node includes tests, CI/CD, and documentation. However, you should review the code and adapt it to your specific needs before deploying.

**Can I use this in my project?**
Yes, rpc-lunar-node is licensed under the GPL-3.0. See the [LICENSE](LICENSE) file for details.

**How do I report a bug?**
Please [open an issue](https://github.com/fidehlg89636/rpc-lunar-node/issues/new?template=bug_report.md) using the bug report template.

**How do I request a feature?**
Please [open an issue](https://github.com/fidehlg89636/rpc-lunar-node/issues/new?template=feature_request.md) using the feature request template.

**How can I contribute?**
See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

Quick start:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and run tests (see [Running Tests](#running-tests) above)
4. Commit with a clear message: `git commit -am 'Add: my feature'`
5. Push to your fork: `git push origin feature/my-feature`
6. Open a Pull Request

Please ensure all tests pass before submitting a pull request.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes and version history.

## License

This project is licensed under the GPL-3.0 -- see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 yuki kumar.
