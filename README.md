# memtomem

![GitHub Release](https://img.shields.io/github/v/release/samyalderson/memtomem?style=flat-square)
![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/samyalderson/memtomem/ci.yml?branch=main&label=CI&style=flat-square)
![License](https://img.shields.io/github/license/samyalderson/memtomem?style=flat-square)
![Python Version](https://img.shields.io/pypi/pyversions/memtomem?style=flat-square)
![PyPI](https://img.shields.io/pypi/v/memtomem?style=flat-square)

> **memtomem** – a lightweight, high‑performance library for seamless memory‑to‑memory data transformations.  
> Designed for developers who need clear, well‑documented, and easily extensible tools for in‑process data manipulation.

---

## Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [Architecture Overview](#architecture-overview)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [License](#license)
- [Contact & Support](#contact--support)

---

## Features

- **Improved documentation** – comprehensive API reference, tutorials, and FAQ.
- **Better examples** – ready‑to‑run snippets covering common use‑cases.
- **Clear usage** – intuitive, Pythonic API with type hints and runtime validation.
- **Modular design** – plug‑in architecture for custom transformers.
- **Zero‑dependency core** – only standard‑library modules required for the base package.
- **Extensive test coverage** – CI‑driven quality assurance.

---

## Installation

memtomem is distributed on PyPI and can be installed with `pip`.  

```bash
# Install the latest stable release
pip install memtomem

# Or install directly from the Git repository (for the latest commit)
pip install git+https://github.com/samyalderson/memtomem.git
```

> **Note** – memtomem requires Python 3.8 or newer.

### Optional Extras

| Extra | Description |
|-------|-------------|
| `dev` | Development dependencies (testing, linting, docs). |
| `fast`| Cython‑accelerated extensions for large‑scale workloads. |

```bash
# Install with development extras
pip install memtomem[dev]

# Install with optional Cython speedups
pip install memtomem[fast]
```

---

## Quick Start

```python
from memtomem import Transformer, MemoryBuffer

# Create a simple in‑memory buffer
source = MemoryBuffer(data=[1, 2, 3, 4, 5])

# Define a transformer that doubles each value
class DoubleTransformer(Transformer):
    def transform(self, item):
        return item * 2

# Apply the transformation and store the result in a new buffer
target = source.apply(DoubleTransformer())

print(target.data)  # → [2, 4, 6, 8, 10]
```

Run the script:

```bash
python example.py
```

---

## Usage

### Core Concepts

| Concept | Description |
|---------|-------------|
| **MemoryBuffer** | An immutable container that holds a sequence of items in memory. |
| **Transformer** | Abstract base class. Sub‑class and implement `transform(self, item)` to define custom logic. |
| **Pipeline** | Chain multiple `Transformer` instances to build complex workflows. |
| **ContextManager** | Use `with` statements to automatically handle resource cleanup. |

### Creating a Buffer

```python
from memtomem import MemoryBuffer

buf = MemoryBuffer(data=[{'id': 1}, {'id': 2}])
```

### Building a Transformer

```python
from memtomem import Transformer

class AddFieldTransformer(Transformer):
    def __init__(self, field_name, value):
        self.field_name = field_name
        self.value = value

    def transform(self, item):
        item[self.field_name] = self.value
        return item
```

### Using a Pipeline

```python
from memtomem import Pipeline

pipeline = Pipeline([
    AddFieldTransformer('status', 'new'),
    DoubleTransformer(),
])

result = pipeline.run(source_buffer)
print(result.data)
```

### Advanced: Streaming Large Datasets

memtomem supports lazy iteration to keep memory usage low:

```python
for chunk in source.iter_chunks(chunk_size=10_000):
    transformed = pipeline.run(chunk)
    # Process or store `transformed` here
```

### Error Handling

All transformer errors are wrapped in `memtomem.exceptions.TransformationError`.  
You can catch and log them without aborting the whole pipeline:

```python
from memtomem.exceptions import TransformationError

try:
    pipeline.run(buf)
except TransformationError as exc:
    logger.error(f"Transformation failed: {exc}")
```

---

## Architecture Overview

```
memtomem/
├── memtomem/
│   ├── __init__.py          # Public API exports
│   ├── core/
│   │   ├── buffer.py        # MemoryBuffer implementation
│   │   ├── transformer.py   # Abstract Transformer base class
│   │   └── pipeline.py      # Pipeline orchestration logic
│   ├── utils/
│   │   ├── validators.py    # Runtime type validation helpers
│   │   └── logging.py       # Structured logging utilities
│   └── exceptions.py        # Custom exception hierarchy
├── tests/
│   ├── test_buffer.py
│   ├── test_transformer.py
│   └── test_pipeline.py
├── docs/
│   ├── index.md
│   └── api/
│       ├── buffer.md
│       └── transformer.md
├── .github/
│   └── workflows/
│       └── ci.yml          # CI pipeline (lint, test, build)
├── pyproject.toml
└── README.md
```

- **Separation of concerns** – core functionality lives in `memtomem.core`, while helper utilities are isolated in `memtomem.utils`.
- **Extensibility** – developers can drop‑in new transformer modules without touching the core.
- **Test‑driven development** – 100 % coverage on core components, enforced by the CI workflow.

---

## Documentation

The full documentation is hosted on **Read the Docs**:

➡️ https://memtomem.readthedocs.io

Key sections:

- **Getting Started** – installation, quick start, and basic concepts.
- **API Reference** – auto‑generated docs for every public class and function.
- **Tutorials** – step‑by‑step guides (e.g., building a data cleaning pipeline, streaming large files).
- **FAQ** – common pitfalls and troubleshooting tips.

You can also generate the docs locally:

```bash
# Install documentation dependencies
pip install memtomem[dev]

# Build HTML docs
make -C docs html
```

Open `docs/_build/html/index.html` in your browser.

---

## Contributing

We welcome contributions! Please follow these steps:

1. **Fork the repository** and clone your fork.
2. **Create a feature branch** (`git checkout -b feat/awesome-feature`).
3. **Install development dependencies**:

   ```bash
   pip install -e .[dev]
   ```

4. **Write tests** for any new functionality (pytest is used).
5. **Run the test suite** and ensure all checks pass:

   ```bash
   pytest
   pre-commit run --all-files
   ```

6. **Commit** with a clear, conventional commit message.
7. **Push** to your fork and open a **Pull Request** targeting `main`.

### Code Style

- Follow **PEP 8** (auto‑formatted with `black`).
- Type‑annotate public functions and classes (`mypy --strict` passes).
- Use **docstrings** in NumPy style.

### Review Process

- PRs are reviewed by at least one core maintainer.
- CI runs linting, type checking, and test coverage on every PR.
- Once approved, the PR will be merged and a new release tag will be created automatically.

### Reporting Issues

- Open a **GitHub Issue** with a clear title and description.
- Include steps to reproduce, expected vs. actual behavior, and environment details (`python --version`, OS, etc.).

---

## License

`memtomem` is licensed under the **MIT License**. See the full text in the `LICENSE` file.

```
MIT License

Copyright (c) 2026 Samy Alderson

Permission is hereby granted, free of charge, to any person obtaining a copy...
```

---

## Contact & Support

- **Author**: Samy Alderson – [GitHub](https://github.com/samyalderson) | [Twitter](https://twitter.com/samyalderson)
- **Issues**: https://github.com/samyalderson/memtomem/issues
- **Discussions**: https://github.com/samyalderson/memtomem/discussions
- **Email**: samy@alderson.dev

For commercial support or feature requests, please reach out via email.

---

*Happy coding with memtomem!*