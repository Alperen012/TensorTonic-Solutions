# CLAUDE.md

## Repository Overview

This is a personal solutions repository for [TensorTonic](https://tensortonic.com), a platform for implementing core machine learning algorithms from scratch. Solutions are automatically synchronized from the platform.

## Project Structure

```
TensorTonic-Solutions/
├── leaky-relu/
│   └── leaky-relu.py        # Leaky ReLU activation function
├── relu-activation/
│   └── relu-activation.py   # Standard ReLU activation function
├── sigmoid-numpy/
│   └── sigmoid-numpy.py     # Sigmoid activation function
└── README.md
```

Each solution lives in its own directory named after the problem. The main implementation file shares the same name as the directory.

## Conventions

**Directory and file naming:** `kebab-case` for both the folder and its Python file (e.g., `leaky-relu/leaky-relu.py`).

**Module structure:** Each file exports exactly one primary function that implements the algorithm. No classes, no CLI entry points, no `if __name__ == "__main__"` blocks.

**Imports:** NumPy (`numpy`) is the only external dependency. There is no `requirements.txt` — import it directly as `import numpy as np`.

**Function signatures:** Functions accept array-like inputs and return NumPy arrays. Use `np.asarray(x, dtype=float)` when the input needs to be coerced to a float array before computation.

**Docstrings:** Single-line docstrings describing what the function implements. No parameter/return type annotations.

## Adding a New Solution

1. Create a new directory with the problem's kebab-case name.
2. Create a single `.py` file inside it with the same name as the directory.
3. Import NumPy and implement the required function — nothing else in the file.

Example skeleton:
```python
import numpy as np

def function_name(x):
    """
    Implement <algorithm name>.
    """
    x = np.asarray(x, dtype=float)
    # implementation
    return result
```

## Current Implementations

| File | Function | Description |
|------|----------|-------------|
| `relu-activation/relu-activation.py` | `relu(x)` | ReLU via `np.maximum(0, x)` |
| `leaky-relu/leaky-relu.py` | `leaky_relu(x, alpha=0.01)` | Leaky ReLU via `np.where`; `alpha` controls the negative-slope coefficient |
| `sigmoid-numpy/sigmoid-numpy.py` | `sigmoid(x)` | Sigmoid `1 / (1 + exp(-x))` |

## Known Issues

- `sigmoid-numpy/sigmoid-numpy.py` contains a duplicate `import numpy as np` line (lines 1 and 3). Remove line 3 when editing that file.

## Development Notes

- **No build system** — run files directly with `python <file>.py`.
- **No test suite** — there are no test files or testing framework configured.
- **No CI/CD** — no GitHub Actions workflows exist.
- **Python version:** Python 3 (implicit from NumPy usage and syntax).
- **No virtual environment or dependency lockfile** — NumPy must be installed in the active environment (`pip install numpy`).
