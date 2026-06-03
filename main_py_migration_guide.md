# main.py — Migration Guide for FastAPI 0.95.2 / Pydantic 1.9.1 / Python 3.12

Follow these steps in order. All changes are in `app/main.py`.

---

## Step 1 — Remove `from __future__ import annotations`

Delete this line at the top of the file:

```python
from __future__ import annotations
```

Pydantic v1 evaluates type annotations eagerly at class-definition time. This directive defers them as strings and breaks Pydantic's introspection.

---

## Step 2 — Add compatibility imports

Add `inspect`, `typing`, and the legacy generic aliases from `typing` to the import block:

```python
import inspect
import typing
from typing import Any, Dict, List, Optional
```

---

## Step 3 — Add the runtime compatibility patches

Insert the following block **after** the standard-library imports and `import oracledb`, but **before** the `from fastapi import ...` lines:

```python
# --- Python 3.11+ / 3.12 compatibility shims for Pydantic 1.9.x + FastAPI 0.95.x ---
#
# 1. inspect.Parameter rejects Python keywords as parameter names (3.11+).
#    Pydantic 1.x builds a model signature for FastAPI's JSON Schema `Schema`
#    model, which has a field named "not" (valid JSON Schema). Fix: neutralise
#    the iskeyword check inside inspect for the duration of the FastAPI import.
#
# 2. typing.ForwardRef._evaluate() grew a new required keyword arg `recursive_guard`
#    in Python 3.12 (previously positional). Pydantic 1.9 calls it as
#    `_evaluate(globalns, localns, set())` which worked in 3.11 but fails in 3.12.
#    Fix: wrap _evaluate to supply recursive_guard when the caller omits it.

_orig_iskeyword = inspect.iskeyword
inspect.iskeyword = lambda name: False

_orig_evaluate = typing.ForwardRef._evaluate

def _compat_evaluate(self, globalns, localns, type_params=None, *, recursive_guard=frozenset()):
    return _orig_evaluate(self, globalns, localns, type_params, recursive_guard=recursive_guard)

typing.ForwardRef._evaluate = _compat_evaluate
```

Then keep the existing FastAPI imports immediately after:

```python
from fastapi import FastAPI, HTTPException, Query
from fastapi.responses import FileResponse
from fastapi.staticfiles import StaticFiles
```

Then restore `iskeyword` on the line right after those imports:

```python
inspect.iskeyword = _orig_iskeyword
# ForwardRef._evaluate patch stays in place — pydantic calls it at runtime too.
```

---

## Step 4 — Fix the connection pool type annotation

Find this line (~line 30):

```python
pool: oracledb.ConnectionPool | None = None
```

Replace with:

```python
pool: Optional[oracledb.ConnectionPool] = None
```

---

## Step 5 — Fix return type annotations on the three API routes

**`health()`** — find:
```python
def health() -> dict[str, str]:
```
Replace with:
```python
def health() -> Dict[str, str]:
```

**`row_presets()`** — find:
```python
def row_presets() -> dict[str, list[int]]:
```
Replace with:
```python
def row_presets() -> Dict[str, List[int]]:
```

**`chart_data()`** — find:
```python
) -> dict[str, object]:
```
Replace with:
```python
) -> Dict[str, Any]:
```

---

## Summary of all changes

| Location | Original | Replacement |
|---|---|---|
| Top of file | `from __future__ import annotations` | *(delete)* |
| Import block | *(nothing)* | `import inspect`, `import typing`, `from typing import Any, Dict, List, Optional` |
| Before FastAPI imports | *(nothing)* | Runtime patch block (Steps 3) |
| Pool declaration | `oracledb.ConnectionPool \| None` | `Optional[oracledb.ConnectionPool]` |
| `health()` return type | `dict[str, str]` | `Dict[str, str]` |
| `row_presets()` return type | `dict[str, list[int]]` | `Dict[str, List[int]]` |
| `chart_data()` return type | `dict[str, object]` | `Dict[str, Any]` |
