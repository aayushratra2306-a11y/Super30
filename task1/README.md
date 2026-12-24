# Task 1: Python setup and first notebook

Notebook: [task1.ipynb](task1.ipynb)

## Setup (uv, .venv and kernel)

I ran these commands in the VS Code terminal, inside my project folder:

```bash
uv init
uv add pandas
uv add ipykernel
```

- `uv init` created the project and its [pyproject.toml](pyproject.toml).
- The first `uv add` created the `.venv` virtual environment. `.venv` is not on GitHub because it is listed in `.gitignore`.
- `uv add ipykernel` lets the notebook run on that environment.

To use the environment in a new terminal on Windows:

```bash
.venv\Scripts\activate
```

To check that Python is running from `.venv`:

```bash
uv run python -c "import sys, ipykernel; print(sys.prefix); print(sys.version.split()[0], ipykernel.__version__)"
```

The path it prints ends in `.venv`, followed by `3.14.3 7.4.0`.

**Notebook kernel:** in VS Code I clicked **Select Kernel** at the top right and chose `super30hw`, which is the `.venv` of this project (Python 3.14.3). The kernel name is saved inside `task1.ipynb`:

```json
"kernelspec": {
  "display_name": "super30hw",
  "language": "python",
  "name": "python3"
}
```

## What each cell does

1. **Printing:** printed text using single quotes, double quotes and a triple-quoted multi-line string.
2. **Arithmetic:** stored `a = 10` and `b = 20`, then printed their sum (30), difference (-10) and product (200).
3. **Variables and memory:** `y = x` does not create a copy. Both names point to the same object, so their ids match. After `y = 2`, `y` points to a different object and `x` is still 3.
4. **Naming rules:** used snake_case for variables and ALL_CAPS for a constant. `1_amit` is invalid because it starts with a digit, and `customer-name` is invalid because Python reads `-` as minus.
