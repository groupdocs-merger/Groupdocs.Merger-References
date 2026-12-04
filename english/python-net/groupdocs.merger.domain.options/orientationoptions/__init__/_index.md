---
title: __init__ constructor
second_title: GroupDocs.Merger for Python via .NET API References
description: "Initializes a new instance of the OrientationOptions class."
type: docs
url: /python-net/groupdocs.merger.domain.options/orientationoptions/__init__/
is_root: false
weight: 10
---


## __init__ {#orientation_mode}

Initializes a new instance of the OrientationOptions class.

```python
def __init__(self, orientation_mode):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| orientation_mode | `OrientationMode` | The orientation mode of `OrientationMode`. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import OrientationOptions, OrientationMode

with Merger("./input.pdf") as merger:
    # Set all pages to landscape orientation
    merger.change_orientation(OrientationOptions(OrientationMode.LANDSCAPE))
    merger.save("./output.pdf")
```

## __init__ {#orientation_mode-page_numbers}

Initializes a new instance of the OrientationOptions class.

```python
def __init__(self, orientation_mode, page_numbers):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| orientation_mode | `OrientationMode` | The orientation mode of `OrientationMode`. |
| page_numbers | `list[int]` | Page numbers. |

### Example

```python
from groupdocs.merger.domain.options import OrientationOptions, OrientationMode

# Set pages 1 and 2 to landscape orientation
options = OrientationOptions(OrientationMode.LANDSCAPE, [1, 2])
```

## __init__ {#orientation_mode-start_number-end_number}

Initializes a new instance of the OrientationOptions class.

```python
def __init__(self, orientation_mode, start_number, end_number):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| orientation_mode | `OrientationMode` | The orientation mode of `OrientationMode`. |
| start_number | `int` | The start page number. |
| end_number | `int` | The end page number. |

## __init__ {#orientation_mode-start_number-end_number-mode}

Initializes a new instance of the OrientationOptions class.

```python
def __init__(self, orientation_mode, start_number, end_number, mode):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| orientation_mode | `OrientationMode` | The orientation mode of `OrientationMode`. |
| start_number | `int` | The start page number. |
| end_number | `int` | The end page number. |
| mode | `RangeMode` | The range mode. |

### See Also
* class [`OrientationOptions`](/merger/python-net/groupdocs.merger.domain.options/orientationoptions/)
