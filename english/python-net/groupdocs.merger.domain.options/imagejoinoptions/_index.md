---
title: ImageJoinOptions class
second_title: GroupDocs.Merger for Python via .NET API References
description: "The image join options."
type: docs
url: /python-net/groupdocs.merger.domain.options/imagejoinoptions/
is_root: false
weight: 340
---


## ImageJoinOptions class

The image join options.

The ImageJoinOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/imagejoinoptions/__init__/) | Initializes a new ImageJoinOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/imagejoinoptions/__init__/#file_type) | Initializes a new ImageJoinOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/imagejoinoptions/__init__/#image_join_mode) | Initializes a new ImageJoinOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/imagejoinoptions/__init__/#file_type-image_join_mode) | Initializes a new ImageJoinOptions instance. |

### Properties
| Property | Description |
| :- | :- |
| [mode](/merger/python-net/groupdocs.merger.domain.options/imagejoinoptions/mode/) | The image join mode. |
| [type](/merger/python-net/groupdocs.merger.domain.options/imagejoinoptions/type/) | The image file type. |

### Example

```python
from groupdocs.merger.domain import FileType
from groupdocs.merger.domain.options import ImageJoinOptions, ImageJoinMode

# Create options to join images vertically and output as JPEG
options = ImageJoinOptions(FileType.JPEG, ImageJoinMode.VERTICAL)
```

### Guides
Task guides that use `ImageJoinOptions`:

* [Merge images](/merger/python-net/guides/images/)

### See Also
* module [`groupdocs.merger.domain.options`](/merger/python-net/groupdocs.merger.domain.options/)
