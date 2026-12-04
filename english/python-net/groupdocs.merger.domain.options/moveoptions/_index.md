---
title: MoveOptions class
second_title: GroupDocs.Merger for Python via .NET API References
description: "Provides options for moving a document page."
type: docs
url: /python-net/groupdocs.merger.domain.options/moveoptions/
is_root: false
weight: 380
---


## MoveOptions class

Provides options for moving a document page.

The MoveOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/moveoptions/__init__/#page_number_to_move-new_page_number) | Initializes a new MoveOptions instance. |

### Properties
| Property | Description |
| :- | :- |
| [new_page_number](/merger/python-net/groupdocs.merger.domain.options/moveoptions/new_page_number/) | The new page number. |
| [page_number_to_move](/merger/python-net/groupdocs.merger.domain.options/moveoptions/page_number_to_move/) | The page number to move. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import MoveOptions

with Merger("./input.pdf") as merger:
    # Move page 4 to the beginning of the document (position 1)
    merger.move_page(MoveOptions(4, 1))
    merger.save("./output.pdf")
```

### See Also
* module [`groupdocs.merger.domain.options`](/merger/python-net/groupdocs.merger.domain.options/)
