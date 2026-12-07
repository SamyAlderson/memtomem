# memtomem  

[![GitHub release (latest by date)](https://img.shields.io/github/v/release/samyalderson/memtomem)](https://github.com/samyalderson/memtomem/releases)  
[![Build Status](https://img.shields.io/github/actions/workflow/status/samyalderson/memtomem/ci.yml?branch=main&label=CI)](https://github.com/samyalderson/memtomem/actions)  
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)  
[![Documentation Status](https://readthedocs.org/projects/memtomem/badge/?version=latest)](https://memtomem.readthedocs.io/en/latest/)  

**memtomem** – a lightweight, extensible library for in‑memory data transformation and persistence.  
The repository is maintained by **Samy Alderson**.

---

## Table of Contents

- [Features](#features)  
- [Installation](#installation)  
- [Quick Start](#quick-start)  
- [Usage](#usage)  
- [Architecture Overview](#architecture-overview)  
- [Documentation](#documentation)  
- [Testing](#testing)  
- [Contributing](#contributing)  
- [Code of Conduct](#code-of-conduct)  
- [License](#license)  
- [Contact](#contact)  

---

## Features

- **Improved documentation** – comprehensive API reference, tutorials, and best‑practice guides.  
- **Better examples** – ready‑to‑run snippets covering common scenarios.  
- **Clear usage** – intuitive API with type hints and sensible defaults.  
- **Modular architecture** – plug‑in support for custom storage back‑ends.  
- **Zero‑dependency core** – only optional dependencies for optional features.  

---

## Installation

### From PyPI (recommended)

```bash
pip install memtomem
```

### From source

```bash
# Clone the repository
git clone https://github.com/samyalderson/memtomem.git
cd memtomem

# Install in editable mode with development dependencies
pip install -e .[dev,docs]
```

> **Tip:** Use a virtual environment (e.g., `python -m venv .venv`) to keep dependencies isolated.

---

## Quick Start

```python
from memtomem import MemoryStore, Transformer

# Create an in‑memory store
store = MemoryStore()

# Add some data
store.set('greeting', 'Hello, World!')

# Define a simple transformer
def shout(value: str) -> str:
    return value.upper() + "!!!"

# Apply transformation and store the result
transformer = Transformer(store)
transformer.apply('greeting', shout, target_key='shout_greeting')

print(store.get('shout_greeting'))  # -> "HELLO, WORLD!!!!"
```

Run the script:

```bash
python quick_start.py
```

---

## Usage

### Core Concepts

| Concept          | Description |
|------------------|-------------|
| **MemoryStore**  | In‑memory key/value container with optional TTL support. |
| **Transformer**  | Applies pure functions to stored values, optionally persisting the result under a new key. |
| **Backend**      | Pluggable persistence layers (e.g., Redis, SQLite) that implement the `Backend` protocol. |
| **Pipeline**     | Chain multiple transformers to build complex data flows. |

### Common Patterns

#### 1. Storing & Retrieving Data

```python
store.set('user:1', {'name': 'Alice', 'age': 30})
user = store.get('user:1')
```

#### 2. Using a TTL (time‑to‑live)

```python
store.set('temp', 'value', ttl=60)   # expires after 60 seconds
```

#### 3. Building a Pipeline

```python
pipeline = (
    Transformer(store)
    .pipe(lambda x: x['name'].title())
    .pipe(lambda name: f"User: {name}")
)

pipeline.apply('user:1', target_key='display_name')
print(store.get('display_name'))  # -> "User: Alice"
```

#### 4. Switching Back‑ends

```python
from memtomem.backends.redis import RedisBackend

redis_backend = RedisBackend(url="redis://localhost:6379/0")
store = MemoryStore(backend=redis_backend)
```

Full API reference can be found in the **[Documentation]** section.

---

## Architecture Overview

```
+-------------------+       +-------------------+       +-------------------+
|   Application     | <---> |   memtomem Core   | <---> |   Persistence     |
| (your code)       |       | (MemoryStore,     |       |   Back‑ends       |
|                   |       |  Transformer,     |       | (Redis, SQLite,   |
|                   |       |  Pipeline)        |       |  custom)          |
+-------------------+       +-------------------+       +-------------------+
```

* **Core Layer** – pure Python, no external dependencies. Implements the in‑memory data model and transformation engine.  
* **Backend Interface** – defined by the `Backend` protocol; any storage system that satisfies the protocol can be plugged in.  
* **Extensibility** – developers can create new back‑ends or transformers by subclassing the provided abstract base classes.  

The design follows **SOLID** principles and aims for high testability and low coupling.

---

## Documentation

The full documentation, including API reference, tutorials, and migration guides, is hosted on **Read the Docs**:

➡️ **[https://memtomem.readthedocs.io](https://memtomem.readthedocs.io)**  

You can also generate the docs locally:

```bash
# Install docs dependencies
pip install -e .[docs]

# Build HTML docs
make -C docs html
```

The generated files will be available under `docs/_build/html`.

---

## Testing

The project uses **pytest** for unit and integration tests.

```bash
# Install test dependencies
pip install -e .[dev]

# Run the test suite
pytest
```

Continuous integration runs on every push and pull request, reporting coverage and linting status via the GitHub Actions badge above.

---

## Contributing

Contributions are welcome! Please follow these steps:

1. **Fork** the repository and **clone** your fork.  
2. Create a **feature branch** (`git checkout -b feature/awesome-feature`).  
3. Make your changes, ensuring that:
   - Code follows the existing style (PEP 8, type‑annotated).  
   - New functionality is covered by tests.  
   - Documentation is updated accordingly.  
4. Run the full test suite (`pytest`) and ensure all checks pass.  
5. Open a **Pull Request** against the `main` branch with a clear description of your changes.

For detailed guidelines, see the [CONTRIBUTING.md](CONTRIBUTING.md) file.

---

## Code of Conduct

This project adheres to the Contributor Covenant Code of Conduct. By participating, you are expected to uphold this code. Please read the full text in the [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) file.

---

## License

`memtomem` is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for full details.

---

## Contact

**Samy Alderson** – [GitHub](https://github.com/samyalderson) • [Twitter](https://twitter.com/samyalderson) • samy@alderson.dev  

For bug reports, feature requests, or general questions, please open an **Issue** on GitHub.

--- 

*Happy coding with memtomem!*