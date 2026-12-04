---
title: __init__ constructor
second_title: GroupDocs.Merger for Python via .NET API References
description: "Initializes a new SplitOptions instance."
type: docs
url: /python-net/groupdocs.merger.domain.options/splitoptions/__init__/
is_root: false
weight: 10
---


## __init__ {#file_path_format-page_numbers}

Initializes a new SplitOptions instance.

```python
def __init__(self, file_path_format, page_numbers):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path_format | `str` | The file path format e.g. 'c:/split{0}.doc' or 'c:/split{0}.{1}' with already pre-defined extension. |
| page_numbers | `list[int]` | Page numbers. |

### Example

```python
from groupdocs.merger.domain.options import SplitOptions

# Split pages 1, 2, and 3 into separate files named page_0.pdf, page_1.pdf, etc.
options = SplitOptions("./page_{0}.pdf", [1, 2, 3])
```

## __init__ {#file_path_format-page_numbers-split_mode}

Initializes a new SplitOptions instance.

```python
def __init__(self, file_path_format, page_numbers, split_mode):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path_format | `str` | The file path format e.g. 'c:/split{0}.doc' or 'c:/split{0}.{1}' with already pre-defined extension. |
| page_numbers | `list[int]` | Page numbers. |
| split_mode | `SplitMode` | The splitting mode of `SplitOptions.Mode`. |

## __init__ {#file_path_format-start_number-end_number}

Initializes a new SplitOptions instance.

```python
def __init__(self, file_path_format, start_number, end_number):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path_format | `str` | The file path format e.g. 'c:/split{0}.doc' or 'c:/split{0}.{1}' with already pre-defined extension. |
| start_number | `int` | The start page number. |
| end_number | `int` | The end page number. |

## __init__ {#file_path_format-start_number-end_number-mode}

Initializes a new SplitOptions instance.

```python
def __init__(self, file_path_format, start_number, end_number, mode):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path_format | `str` | The file path format e.g. 'c:/split{0}.doc' or 'c:/split{0}.{1}' with already pre-defined extension. |
| start_number | `int` | The start page number. |
| end_number | `int` | The end page number. |
| mode | `RangeMode` | The range mode. |

## __init__ {#create_split_stream}

Initializes a new instance of SplitOptions.

```python
def __init__(self, create_split_stream):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| create_split_stream | `CreateSplitStream` | The method that instantiates stream used to write output split data. |

## __init__ {#create_split_stream-page_numbers}

Initializes a new SplitOptions instance.

```python
def __init__(self, create_split_stream, page_numbers):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| create_split_stream | `CreateSplitStream` | The method that instantiates stream used to write output split data. |
| page_numbers | `list[int]` | Page numbers. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import SplitOptions

with Merger("./input.pdf") as merger:
    # Split pages 1, 2, and 3 into separate files
    merger.split(SplitOptions("./page_{0}.pdf", [1, 2, 3]))
```

## __init__ {#create_split_stream-page_numbers-split_mode}

Initializes a new SplitOptions instance.

```python
def __init__(self, create_split_stream, page_numbers, split_mode):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| create_split_stream | `CreateSplitStream` | The method that instantiates stream used to write output split data. |
| page_numbers | `list[int]` | Page numbers. |
| split_mode | `SplitMode` | The splitting mode of `SplitOptions.Mode`. |

## __init__ {#create_split_stream-start_number-end_number}

Initializes a new SplitOptions instance.

```python
def __init__(self, create_split_stream, start_number, end_number):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| create_split_stream | `CreateSplitStream` | The method that instantiates stream used to write output split data. |
| start_number | `int` | The start page number. |
| end_number | `int` | The end page number. |

## __init__ {#create_split_stream-start_number-end_number-mode}

Initializes a new SplitOptions instance.

```python
def __init__(self, create_split_stream, start_number, end_number, mode):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| create_split_stream | `CreateSplitStream` | The method that instantiates stream used to write output split data. |
| start_number | `int` | The start page number. |
| end_number | `int` | The end page number. |
| mode | `RangeMode` | The range mode. |

## __init__ {#create_split_stream-release_split_stream}

Initializes a new SplitOptions instance.

```python
def __init__(self, create_split_stream, release_split_stream):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| create_split_stream | `CreateSplitStream` | The method that instantiates stream used to write output split data. |
| release_split_stream | `ReleaseSplitStream` | The method that releases stream created by createPageStream method. |

## __init__ {#create_split_stream-release_split_stream-page_numbers}

Initializes a new SplitOptions instance.

```python
def __init__(self, create_split_stream, release_split_stream, page_numbers):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| create_split_stream | `CreateSplitStream` | Callable that instantiates a stream used to write output split data. |
| release_split_stream | `ReleaseSplitStream` | Callable that releases the stream created by the `create_split_stream` method. |
| page_numbers | `list[int]` | Iterable[int] of page numbers. |

## __init__ {#create_split_stream-release_split_stream-page_numbers-split_mode}

Initializes a new SplitOptions instance.

```python
def __init__(self, create_split_stream, release_split_stream, page_numbers, split_mode):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| create_split_stream | `CreateSplitStream` | The method that instantiates stream used to write output split data. |
| release_split_stream | `ReleaseSplitStream` | The method that releases stream created by createPageStream method. |
| page_numbers | `list[int]` | Page numbers. |
| split_mode | `SplitMode` | The splitting mode of `SplitOptions.Mode`. |

## __init__ {#create_split_stream-release_split_stream-start_number-end_number}

Initializes a new SplitOptions instance.

```python
def __init__(self, create_split_stream, release_split_stream, start_number, end_number):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| create_split_stream | `CreateSplitStream` | The method that instantiates stream used to write output split data. |
| release_split_stream | `ReleaseSplitStream` | The method that releases stream created by createPageStream method. |
| start_number | `int` | The start page number. |
| end_number | `int` | The end page number. |

## __init__ {#create_split_stream-release_split_stream-start_number-end_number-mode}

Initializes a new SplitOptions instance.

```python
def __init__(self, create_split_stream, release_split_stream, start_number, end_number, mode):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| create_split_stream | `CreateSplitStream` | The method that instantiates stream used to write output split data. |
| release_split_stream | `ReleaseSplitStream` | The method that releases stream created by createPageStream method. |
| start_number | `int` | The start page number. |
| end_number | `int` | The end page number. |
| mode | `RangeMode` | The range mode. |

### See Also
* class [`SplitOptions`](/merger/python-net/groupdocs.merger.domain.options/splitoptions/)
