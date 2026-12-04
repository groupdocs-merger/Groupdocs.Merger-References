---
title: __init__ constructor
second_title: GroupDocs.Merger for Python via .NET API References
description: "Initializes a new ImageJoinOptions instance."
type: docs
url: /python-net/groupdocs.merger.domain.options/imagejoinoptions/__init__/
is_root: false
weight: 10
---


## __init__

Initializes a new ImageJoinOptions instance.

```python
def __init__(self):
    ...
```

## __init__ {#file_type}

Initializes a new ImageJoinOptions instance.

```python
def __init__(self, file_type):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_type | `FileType` | The image file type. |

## __init__ {#image_join_mode}

Initializes a new ImageJoinOptions instance.

```python
def __init__(self, image_join_mode):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| image_join_mode | `ImageJoinMode` | The image join mode. |

## __init__ {#file_type-image_join_mode}

Initializes a new ImageJoinOptions instance.

```python
def __init__(self, file_type, image_join_mode):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_type | `FileType` | The image file type. |
| image_join_mode | `ImageJoinMode` | The image join mode. |

### Example

```python
from groupdocs.merger.domain import FileType
from groupdocs.merger.domain.options import ImageJoinOptions, ImageJoinMode

options = ImageJoinOptions(FileType.JPEG, ImageJoinMode.VERTICAL)
```

### See Also
* class [`ImageJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/imagejoinoptions/)
