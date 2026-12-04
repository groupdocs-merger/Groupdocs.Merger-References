---
title: RotateOptions class
second_title: GroupDocs.Merger for Python via .NET API References
description: "Provides options for the page rotation."
type: docs
url: /python-net/groupdocs.merger.domain.options/rotateoptions/
is_root: false
weight: 590
---


## RotateOptions class

Provides options for the page rotation.

When no page numbers are given, the operation applies to every page of the document.

The RotateOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/rotateoptions/__init__/#rotate_mode) | Initializes a new RotateOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/rotateoptions/__init__/#rotate_mode-page_numbers) | Initializes a new RotateOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/rotateoptions/__init__/#rotate_mode-start_number-end_number) | Initializes a new instance of the [`RotateOptions`](/merger/python-net/groupdocs.merger.domain.options/rotateoptions/) class. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/rotateoptions/__init__/#rotate_mode-start_number-end_number-mode) | Initializes a new RotateOptions instance. |

### Properties
| Property | Description |
| :- | :- |
| [mode](/merger/python-net/groupdocs.merger.domain.options/rotateoptions/mode/) | The mode for rotating (90, 180 or 270 degrees). |
| [pages](/merger/python-net/groupdocs.merger.domain.options/rotateoptions/pages/) | The page numbers for the page options. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import RotateOptions, RotateMode

with Merger("./input.pdf") as merger:
    # Rotate pages 1 and 2 by 90 degrees clockwise
    merger.rotate(RotateOptions(RotateMode.ROTATE90, [1, 2]))
    merger.save("./output.pdf")
```

### See Also
* module [`groupdocs.merger.domain.options`](/merger/python-net/groupdocs.merger.domain.options/)
