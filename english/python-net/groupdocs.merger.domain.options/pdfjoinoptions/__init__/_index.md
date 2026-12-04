---
title: __init__ constructor
second_title: GroupDocs.Merger for Python via .NET API References
description: "Initializes a new instance of the PdfJoinOptions class."
type: docs
url: /python-net/groupdocs.merger.domain.options/pdfjoinoptions/__init__/
is_root: false
weight: 10
---


## __init__

Initializes a new instance of the [`PdfJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/pdfjoinoptions/) class.

```python
def __init__(self):
    ...
```

### Example

```python
from groupdocs.merger.domain.options import PdfJoinOptions

# Create default PDF join options
pdf_join_options = PdfJoinOptions()
# Enable preservation of bookmarks when merging PDFs
pdf_join_options.use_bookmarks = True
```

## __init__ {#page_numbers}

Initializes a new PdfJoinOptions instance.

```python
def __init__(self, page_numbers):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| page_numbers | `list[int]` | Page numbers. |

## __init__ {#start_number-end_number}

Initializes a new PdfJoinOptions instance.

```python
def __init__(self, start_number, end_number):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| start_number | `int` | The start page number. |
| end_number | `int` | The end page number. |

## __init__ {#start_number-end_number-mode}

Initializes a new PdfJoinOptions instance.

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

Initializes a new instance of the [`PdfJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/pdfjoinoptions/) class.

```python
def __init__(self, file_type):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_type | `FileType` | The type of the file to join. |

## __init__ {#file_type-page_numbers}

Initializes a new instance of the PdfJoinOptions class.

```python
def __init__(self, file_type, page_numbers):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_type | `FileType` | The type of the file to join. |
| page_numbers | `list[int]` | Page numbers. |

## __init__ {#file_type-start_number-end_number}

Initializes a new PdfJoinOptions instance.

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

Initializes a new PdfJoinOptions instance.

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
* class [`PdfJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/pdfjoinoptions/)
