# iruff

A small wrapper CLI for [Ruff](https://github.com/astral-sh/ruff) that sorts imports and formats Python code in one command.


## What iruff does

Running:

```bash
iruff <PATH>
````

is equivalent to:

```bash
ruff check --select I --fix <PATH>
ruff format <PATH>
```

That’s it.


## Configuration

`iruff` uses Ruff’s configuration directly.

All settings are read from:

* `pyproject.toml`
* `ruff.toml`
* `.ruff.toml`

Configuration discovery behaves exactly the same as `ruff`.


## Installation (recommended)

`iruff` is designed to be used via `uvx`.

First, install `uv`:

- Linux/macOS:
    ```bash
    curl -LsSf https://astral.sh/uv/install.sh | sh
    ````

- Windows (PowerShell):
    ```powershell
    irm https://astral.sh/uv/install.ps1 | iex
    ```


Then run `iruff` directly:

```bash
uvx iruff .
```

No virtual environment or global installation required.

## Scope

`iruff` intentionally does only two things:

* Sort imports (`I` rules)
* Format code

No extra options. No new config. No behavior changes.


## License

MIT
