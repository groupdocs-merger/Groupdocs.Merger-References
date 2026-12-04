---
title: __init__ constructor
second_title: GroupDocs.Merger for Python via .NET API References
description: "Initializes a new TextSplitOptions instance."
type: docs
url: /python-net/groupdocs.merger.domain.options/textsplitoptions/__init__/
is_root: false
weight: 10
---


## __init__ {#file_path_format-line_numbers}

Initializes a new TextSplitOptions instance.

```python
def __init__(self, file_path_format, line_numbers):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path_format | `str` | The file path format e.g. 'c:/split{0}.doc' or 'c:/split{0}.{1}' with already defined extension. |
| line_numbers | `list[int]` | Line numbers for text splitting. |

## __init__ {#file_path_format-mode-line_numbers}

Initializes a new instance of TextSplitOptions.

```python
def __init__(self, file_path_format, mode, line_numbers):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path_format | `str` | The file path format e.g. 'c:/split{0}.doc' or 'c:/split{0}.{1}' with already defined extension. |
| mode | `TextSplitMode` | Mode for text splitting. |
| line_numbers | `list[int]` | Line numbers for text splitting. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import TextSplitOptions, TextSplitMode

with Merger("./input.txt") as merger:
    merger.split(TextSplitOptions(
        file_path_format="./lines_{0}.txt",
        line_numbers=[2, 4],
        mode=TextSplitMode.LINES,
    ))
```

## __init__ {#create_split_stream-line_numbers}

Initializes a new instance of TextSplitOptions.

```python
def __init__(self, create_split_stream, line_numbers):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| create_split_stream | `CreateSplitStream` | The method that instantiates the stream used to write output split data. |
| line_numbers | `list[int]` | Line numbers for text splitting. |

## __init__ {#create_split_stream-mode-line_numbers}

Initializes a new instance of the TextSplitOptions class.

```python
def __init__(self, create_split_stream, mode, line_numbers):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| create_split_stream | `CreateSplitStream` | The method that instantiates stream used to write output split data. |
| mode | `TextSplitMode` | Mode for text splitting. |
| line_numbers | `list[int]` | Line numbers for text splitting. |

## __init__ {#create_split_stream-release_split_stream-line_numbers}

Initializes a new TextSplitOptions instance.

```python
def __init__(self, create_split_stream, release_split_stream, line_numbers):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| create_split_stream | `CreateSplitStream` | The method that instantiates stream used to write output split data. |
| release_split_stream | `ReleaseSplitStream` | The method that releases stream created by createPageStream method. |
| line_numbers | `list[int]` | Line numbers for text splitting. |

## __init__ {#create_split_stream-release_split_stream-mode-line_numbers}

Initializes a new TextSplitOptions instance.

```python
def __init__(self, create_split_stream, release_split_stream, mode, line_numbers):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| create_split_stream | `CreateSplitStream` | The method that instantiates the stream used to write output split data. |
| release_split_stream | `ReleaseSplitStream` | Called once a part is written, with the part's number and the stream `create_split_stream` returned; a function with one parameter gets the number only. |
| mode | `TextSplitMode` | Mode for text splitting. |
| line_numbers | `list[int]` | Line numbers for text splitting. |

### See Also
* class [`TextSplitOptions`](/merger/python-net/groupdocs.merger.domain.options/textsplitoptions/)
