<p align="center"><img src="docs/assets/banner.png" alt="rel-import-lambda: Shows how to use relative imports in Python AWS Lambda functions" width="880"></p>
<p align="center"><strong>Shows how to use relative imports in Python AWS Lambda functions</strong></p>
<p align="center"><a href="https://github.com/conao3/python-rel-import-lambda/actions/workflows/ci.yml"><img src="https://github.com/conao3/python-rel-import-lambda/actions/workflows/ci.yml/badge.svg?branch=master" alt="CI"></a> <a href="LICENSE"><img src="https://img.shields.io/github/license/conao3/python-rel-import-lambda" alt="License"></a> <a href="https://github.com/conao3/python-rel-import-lambda/stargazers"><img src="https://img.shields.io/github/stars/conao3/python-rel-import-lambda?style=flat" alt="GitHub stars"></a></p>
<p align="center"><a href="#getting-started">Getting Started</a> | <a href="#usage">Usage</a> | <a href="#license">License</a></p>

Python AWS Lambda handlers often fail with `ImportError: attempted relative import with no known parent package` when tests and deployment packages resolve module paths differently. `rel-import-lambda` is a minimal reference layout demonstrating how to structure Lambda packages so relative imports such as `from . import util` work consistently under both Lambda invocation and `pytest`.

## Getting Started

Clone the repository and install dependencies with Poetry:

```bash
git clone https://github.com/conao3/python-rel-import-lambda.git
cd python-rel-import-lambda
poetry install
```

## Usage

Run the test suite to verify the relative import layout:

```bash
poetry run pytest
```

### Package Layout

```text
app/
└── function/
    └── sample_function/
        ├── __init__.py
        ├── index.py      # Lambda handler using `from . import util`
        └── util.py       # Shared helper module
```

Configure the AWS Lambda handler path as `app.function.sample_function.index.handler` so Python loads `sample_function` as a package and resolves relative imports cleanly.

## License

Licensed under the Apache License 2.0. See [LICENSE](LICENSE) for details.
