---
title: __init__ constructor
second_title: GroupDocs.Merger for Python via .NET API References
description: "Initializes a new instance of the RemoveOptions class."
type: docs
url: /python-net/groupdocs.merger.domain.options/removeoptions/__init__/
is_root: false
weight: 10
---


## __init__

Initializes a new instance of the [`RemoveOptions`](/merger/python-net/groupdocs.merger.domain.options/removeoptions/) class.

```python
def __init__(self):
    ...
```

## __init__ {#page_numbers}

Initializes a new RemoveOptions instance.

```python
def __init__(self, page_numbers):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| page_numbers | `list[int]` | Page numbers. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import RemoveOptions

with Merger("./input.pdf") as merger:
    merger.remove_pages(RemoveOptions([2]))
    merger.save("./output.pdf")
```

## __init__ {#start_number-end_number}

Initializes a new RemoveOptions instance.

```python
def __init__(self, start_number, end_number):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| start_number | `int` | The start page number. |
| end_number | `int` | The end page number. |

## __init__ {#start_number-end_number-mode}

Initializes a new RemoveOptions instance.

```python
def __init__(self, start_number, end_number, mode):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| start_number | `int` | The start page number. |
| end_number | `int` | The end page number. |
| mode | `RangeMode` | The range mode. |

### See Also
* class [`RemoveOptions`](/merger/python-net/groupdocs.merger.domain.options/removeoptions/)
