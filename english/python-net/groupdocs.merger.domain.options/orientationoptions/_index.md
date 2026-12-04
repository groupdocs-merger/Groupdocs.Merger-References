---
title: OrientationOptions class
second_title: GroupDocs.Merger for Python via .NET API References
description: "The options for page orientation."
type: docs
url: /python-net/groupdocs.merger.domain.options/orientationoptions/
is_root: false
weight: 440
---


## OrientationOptions class

The options for page orientation.

When no page numbers are given, the operation applies to every page of the document.

The OrientationOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/orientationoptions/__init__/#orientation_mode) | Initializes a new instance of the OrientationOptions class. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/orientationoptions/__init__/#orientation_mode-page_numbers) | Initializes a new instance of the OrientationOptions class. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/orientationoptions/__init__/#orientation_mode-start_number-end_number) | Initializes a new instance of the OrientationOptions class. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/orientationoptions/__init__/#orientation_mode-start_number-end_number-mode) | Initializes a new instance of the OrientationOptions class. |

### Properties
| Property | Description |
| :- | :- |
| [mode](/merger/python-net/groupdocs.merger.domain.options/orientationoptions/mode/) | The mode for the page orientation. |
| [pages](/merger/python-net/groupdocs.merger.domain.options/orientationoptions/pages/) | The page numbers for the page options. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import OrientationOptions, OrientationMode

with Merger("./input.pdf") as merger:
    # Set pages 1 and 2 to Landscape orientation
    merger.change_orientation(OrientationOptions(OrientationMode.LANDSCAPE, [1, 2]))
    merger.save("./output.pdf")
```

### See Also
* module [`groupdocs.merger.domain.options`](/merger/python-net/groupdocs.merger.domain.options/)
