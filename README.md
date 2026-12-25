# liang-pinguww-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m liang_pinguww_kit.cli --help
```

```python
from liang_pinguww_kit.core import LiangPinguwwTool

tool = LiangPinguwwTool()
print(tool)
```

## Layout

```
liang_pinguww_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 liang-pinguww
