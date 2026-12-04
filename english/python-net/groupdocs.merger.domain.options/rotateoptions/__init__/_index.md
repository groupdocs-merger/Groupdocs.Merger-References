---
title: __init__ constructor
second_title: GroupDocs.Merger for Python via .NET API References
description: "Initializes a new RotateOptions instance."
type: docs
url: /python-net/groupdocs.merger.domain.options/rotateoptions/__init__/
is_root: false
weight: 10
---


## __init__ {#rotate_mode}

Initializes a new RotateOptions instance.

```python
def __init__(self, rotate_mode):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| rotate_mode | `RotateMode` | The rotating mode of `RotateOptions.mode`. |

## __init__ {#rotate_mode-page_numbers}

Initializes a new RotateOptions instance.

```python
def __init__(self, rotate_mode, page_numbers):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| rotate_mode | `RotateMode` | The rotating mode of `RotateOptions.Mode`. |
| page_numbers | `list[int]` | Page numbers. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import RotateOptions, RotateMode

with Merger("./input.pdf") as merger:
    merger.rotate(RotateOptions(RotateMode.ROTATE90, [1, 2]))
    merger.save("./output.pdf")
```

## __init__ {#rotate_mode-start_number-end_number}

Initializes a new instance of the [`RotateOptions`](/merger/python-net/groupdocs.merger.domain.options/rotateoptions/) class.

```python
def __init__(self, rotate_mode, start_number, end_number):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| rotate_mode | `RotateMode` | The rotating mode of the options (`RotateOptions.mode`). |
| start_number | `int` | The start page number. |
| end_number | `int` | The end page number. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import RotateOptions, RotateMode

with Merger("./input.pdf") as merger:
    # Rotate pages 1 through 2 by 90 degrees clockwise
    merger.rotate(RotateOptions(RotateMode.ROTATE90, 1, 2))
    merger.save("./output.pdf")
```

## __init__ {#rotate_mode-start_number-end_number-mode}

Initializes a new RotateOptions instance.

```python
def __init__(self, rotate_mode, start_number, end_number, mode):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| rotate_mode | `RotateMode` | The rotating mode of `RotateOptions.Mode`. |
| start_number | `int` | The start page number. |
| end_number | `int` | The end page number. |
| mode | `RangeMode` | The range mode. |

### See Also
* class [`RotateOptions`](/merger/python-net/groupdocs.merger.domain.options/rotateoptions/)
