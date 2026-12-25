# stackphilipgzy-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m stackphilipgzy_kit.cli --help
```

```python
from stackphilipgzy_kit.core import StackphilipgzyTool

tool = StackphilipgzyTool()
print(tool)
```

## Layout

```
stackphilipgzy_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 stackphilipgzy
