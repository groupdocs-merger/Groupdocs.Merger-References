---
title: __init__ constructor
second_title: GroupDocs.Merger for Python via .NET API References
description: "Initializes a new MoveOptions instance."
type: docs
url: /python-net/groupdocs.merger.domain.options/moveoptions/__init__/
is_root: false
weight: 10
---


## __init__ {#page_number_to_move-new_page_number}

Initializes a new MoveOptions instance.

```python
def __init__(self, page_number_to_move, new_page_number):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| page_number_to_move | `int` | The page number to move. |
| new_page_number | `int` | The new page number. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import MoveOptions

with Merger("./input.pdf") as merger:
    merger.move_page(MoveOptions(4, 1))
    merger.save("./output.pdf")
```

### See Also
* class [`MoveOptions`](/merger/python-net/groupdocs.merger.domain.options/moveoptions/)
