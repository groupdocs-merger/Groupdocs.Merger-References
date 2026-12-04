---
title: __init__ constructor
second_title: GroupDocs.Merger for Python via .NET API References
description: "Initializes a new instance of the WordJoinOptions class."
type: docs
url: /python-net/groupdocs.merger.domain.options/wordjoinoptions/__init__/
is_root: false
weight: 10
---


## __init__

Initializes a new instance of the [`WordJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/wordjoinoptions/) class.

```python
def __init__(self):
    ...
```

### Example

```python
from groupdocs.merger.domain.options import WordJoinOptions, WordJoinMode

# Create join options for continuous mode
options = WordJoinOptions()
options.mode = WordJoinMode.CONTINUOUS
```

## __init__ {#page_numbers}

Initializes a new WordJoinOptions instance.

```python
def __init__(self, page_numbers):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| page_numbers | `list[int]` | Page numbers. |

## __init__ {#start_number-end_number}

Initializes a new [`WordJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/wordjoinoptions/) instance.

```python
def __init__(self, start_number, end_number):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| start_number | `int` | The start page number. |
| end_number | `int` | The end page number. |

## __init__ {#start_number-end_number-mode}

Initializes a new WordJoinOptions instance.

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

Initializes a new instance of [`WordJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/wordjoinoptions/).

```python
def __init__(self, file_type):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_type | `FileType` | The type of the file to join. |

## __init__ {#file_type-page_numbers}

Initializes a new instance of the [`WordJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/wordjoinoptions/) class.

```python
def __init__(self, file_type, page_numbers):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_type | `FileType` | The type of the file to join. |
| page_numbers | `list[int]` | Page numbers. |

## __init__ {#file_type-start_number-end_number}

Initializes a new instance of the [`WordJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/wordjoinoptions/) class.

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

Initializes a new instance of the WordJoinOptions class.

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
* class [`WordJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/wordjoinoptions/)
