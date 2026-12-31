# hu-zhehcf-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m hu_zhehcf_kit.cli --help
```

```python
from hu_zhehcf_kit.core import HuZhehcfTool

tool = HuZhehcfTool()
print(tool)
```

## Layout

```
hu_zhehcf_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 hu-zhehcf
