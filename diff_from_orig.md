# Changes from Original — Compatibility with FastAPI 0.95.2 / Pydantic 1.9.1 / Python 3.12

This document describes every change made to the original project in order to run on the pinned dependency versions listed below.

| Component | Original | Pinned |
|---|---|---|
| Python | 3.12 (unchanged) | 3.12 |
| FastAPI | `>=0.115,<1` | `==0.95.2` |
| Pydantic | (transitive, v2) | `==1.9.1` |

---

## `app/requirements.txt`

**Original:**
```
fastapi>=0.115,<1
oracledb>=2.5,<4
uvicorn[standard]>=0.34,<1
```

**Changed to:**
```
fastapi==0.95.2
pydantic==1.9.1
oracledb>=2.5,<4
uvicorn[standard]>=0.34,<1
```

Pydantic was not explicitly listed in the original requirements — FastAPI >=0.115 pulls in Pydantic v2 as a transitive dependency. Pinning FastAPI to 0.95.2 pulls in Pydantic v1 transitively (starlette~=0.27), but `pydantic==1.9.1` is pinned explicitly to match the exact version available in the air-gapped environment.

---

## `app/main.py`

### 1. Removed `from __future__ import annotations`

**Why:** Pydantic v1 evaluates type annotations at class-definition time using `typing.get_type_hints()`. The `from __future__ import annotations` directive (PEP 563) defers all annotations as strings, which breaks Pydantic v1's introspection and causes `NameError` or silent mis-typing of fields.

### 2. Replaced bare `import` block; added `typing` imports for legacy generics

**Original imports:**
```python
from __future__ import annotations
...
from fastapi import FastAPI, HTTPException, Query
from fastapi.responses import FileResponse
from fastapi.staticfiles import StaticFiles
```

**Changed to:**
```python
import inspect
import typing
from typing import Any, Dict, List, Optional
...
```

Pydantic v1 does not support the lowercase built-in generic aliases (`dict[...]`, `list[...]`, `X | Y`) introduced in Python 3.9/3.10 as type hint forms. All type annotations in route return types and the connection-pool variable were updated to use `typing.*` equivalents:

| Original | Replacement |
|---|---|
| `dict[str, str]` | `Dict[str, str]` |
| `dict[str, list[int]]` | `Dict[str, List[int]]` |
| `dict[str, object]` | `Dict[str, Any]` |
| `oracledb.ConnectionPool \| None` | `Optional[oracledb.ConnectionPool]` |

### 3. Runtime monkey-patches for Python 3.12 incompatibilities

Pydantic 1.9.1 pre-dates two breaking changes made to the Python standard library in 3.11 and 3.12. Both surface at import time when FastAPI builds its internal OpenAPI `Schema` model. Two targeted patches are applied before `fastapi` is imported.

#### Patch A — `inspect.iskeyword` (Python 3.11+)

**Root cause:** Python 3.11 added a `keyword.iskeyword()` guard inside `inspect.Parameter.__init__` that raises `ValueError` if a parameter name is a Python keyword. FastAPI's OpenAPI `Schema` Pydantic model contains a field named `not` (a valid JSON Schema keyword). Pydantic v1 surfaces every model field as an `inspect.Parameter` when building the model's `__signature__`, causing the crash:

```
ValueError: 'not' is not a valid parameter name
```

**Fix:** `inspect.Parameter.__init__` resolves `iskeyword` via `LOAD_GLOBAL` from the `inspect` module's own namespace at call time. Replacing `inspect.iskeyword` with a no-op lambda before the FastAPI import bypasses the check. The original is restored immediately after the import completes.

```python
_orig_iskeyword = inspect.iskeyword
inspect.iskeyword = lambda name: False
from fastapi import FastAPI, HTTPException, Query
from fastapi.responses import FileResponse
from fastapi.staticfiles import StaticFiles
inspect.iskeyword = _orig_iskeyword
```

#### Patch B — `typing.ForwardRef._evaluate()` (Python 3.12)

**Root cause:** Python 3.12 added `type_params` as a new third positional argument to `ForwardRef._evaluate()` and made `recursive_guard` keyword-only with no default. Pydantic 1.9.x calls the old three-argument form `_evaluate(globalns, localns, set())`, where `set()` was the `recursive_guard` frozenset in Python ≤3.11. In 3.12 that positional lands in `type_params` and `recursive_guard` is missing, causing:

```
TypeError: ForwardRef._evaluate() missing 1 required keyword-only argument: 'recursive_guard'
```

**Fix:** Wrap `_evaluate` to match the new signature while providing a default for `recursive_guard`. This patch is left in place for the lifetime of the process because Pydantic also calls `_evaluate` at request-handling time when resolving forward-referenced types.

```python
_orig_evaluate = typing.ForwardRef._evaluate

def _compat_evaluate(self, globalns, localns, type_params=None, *, recursive_guard=frozenset()):
    return _orig_evaluate(self, globalns, localns, type_params, recursive_guard=recursive_guard)

typing.ForwardRef._evaluate = _compat_evaluate
```

---

## No changes required

- `app/Dockerfile` — base image remains `python:3.12-slim`
- `compose.yaml` — unchanged
- `app/static/` — unchanged; no frontend dependencies are version-sensitive
