---
title: __init__ constructor
second_title: GroupDocs.Merger for Python via .NET API References
description: "Initializes a new instance of the ExtractOptions class."
type: docs
url: /python-net/groupdocs.merger.domain.options/extractoptions/__init__/
is_root: false
weight: 10
---


## __init__

Initializes a new instance of the [`ExtractOptions`](/merger/python-net/groupdocs.merger.domain.options/extractoptions/) class.

```python
def __init__(self):
    ...
```

## __init__ {#page_numbers}

Initializes a new [`ExtractOptions`](/merger/python-net/groupdocs.merger.domain.options/extractoptions/) instance.

```python
def __init__(self, page_numbers):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| page_numbers | `list[int]` | Page numbers. |

## __init__ {#start_number-end_number}

Initializes a new ExtractOptions instance.

```python
def __init__(self, start_number, end_number):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| start_number | `int` | The start page number. |
| end_number | `int` | The end page number. |

## __init__ {#start_number-end_number-mode}

Initializes a new ExtractOptions instance.

```python
def __init__(self, start_number, end_number, mode):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| start_number | `int` | The start page number. |
| end_number | `int` | The end page number. |
| mode | `RangeMode` | The range mode. |

### Example

```python
from groupdocs.merger.domain.options import ExtractOptions, RangeMode

# Extract pages 1 through 5
options = ExtractOptions(start_number=1, end_number=5)

# Extract even pages between 1 and 6
options = ExtractOptions(start_number=1, end_number=6, mode=RangeMode.EVEN_PAGES)
```

### See Also
* class [`ExtractOptions`](/merger/python-net/groupdocs.merger.domain.options/extractoptions/)
