---
title: __init__ constructor
second_title: GroupDocs.Merger for Python via .NET API References
description: "Initializes a new instance of the PageJoinOptions class."
type: docs
url: /python-net/groupdocs.merger.domain.options/pagejoinoptions/__init__/
is_root: false
weight: 10
---


## __init__

Initializes a new instance of the [`PageJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/pagejoinoptions/) class.

```python
def __init__(self):
    ...
```

## __init__ {#page_numbers}

Initializes a new instance of the [`PageJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/pagejoinoptions/) class.

```python
def __init__(self, page_numbers):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| page_numbers | `list[int]` | Page numbers. |

## __init__ {#start_number-end_number}

Initializes a new PageJoinOptions instance.

Defines an inclusive 1‑based page range. Only the specified pages are merged, keeping the final PDF compact.

```python
def __init__(self, start_number, end_number):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| start_number | `int` | The start page number. |
| end_number | `int` | The end page number. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import PageJoinOptions

with Merger("./invoice.pdf") as merger:
    # pages 1 to 2 of the terms, then page 3 of the appendix
    merger.join("./terms.pdf", PageJoinOptions(1, 2))
    merger.join("./appendix.pdf", PageJoinOptions(3, 3))
    merger.save("./output.pdf")
```

## __init__ {#start_number-end_number-mode}

Initializes a new instance of the [`PageJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/pagejoinoptions/) class.

```python
def __init__(self, start_number, end_number, mode):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| start_number | `int` | The start page number. |
| end_number | `int` | The end page number. |
| mode | `RangeMode` | The range mode. |

## __init__ {#file_type}

Initializes a new PageJoinOptions instance.

```python
def __init__(self, file_type):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_type | `FileType` | The type of the file to join. |

## __init__ {#file_type-page_numbers}

Initializes a new instance of the [`PageJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/pagejoinoptions/) class.

```python
def __init__(self, file_type, page_numbers):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_type | `FileType` | The type of the file to join. |
| page_numbers | `list[int]` | Page numbers. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain import FileType
from groupdocs.merger.domain.options import PageJoinOptions

with Merger("./report.pdf") as merger:
    # pages 1 and 3 of a PDF
    merger.join("./appendix.pdf", PageJoinOptions(FileType.PDF, [1, 3]))
    merger.save("./output.pdf")
```

## __init__ {#file_type-start_number-end_number}

Initializes a new instance of the [`PageJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/pagejoinoptions/) class.

```python
def __init__(self, file_type, start_number, end_number):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_type | `FileType` | The type of the file to join. |
| start_number | `int` | The start page number. |
| end_number | `int` | The end page number. |

## __init__ {#file_type-start_number-end_number-mode}

Initializes a new instance of the [`PageJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/pagejoinoptions/) class.

```python
def __init__(self, file_type, start_number, end_number, mode):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_type | `FileType` | The type of the file to join. |
| start_number | `int` | The start page number. |
| end_number | `int` | The end page number. |
| mode | `RangeMode` | The range mode. |

### See Also
* class [`PageJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/pagejoinoptions/)
