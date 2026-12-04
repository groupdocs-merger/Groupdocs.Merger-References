---
title: SwapOptions class
second_title: GroupDocs.Merger for Python via .NET API References
description: "Represents options for swapping document pages."
type: docs
url: /python-net/groupdocs.merger.domain.options/swapoptions/
is_root: false
weight: 660
---


## SwapOptions class

Represents options for swapping document pages.

The SwapOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/swapoptions/__init__/#first_page_number-second_page_number) | Initializes a new SwapOptions instance. |

### Properties
| Property | Description |
| :- | :- |
| [first_page_number](/merger/python-net/groupdocs.merger.domain.options/swapoptions/first_page_number/) | The first page number to exchange. |
| [second_page_number](/merger/python-net/groupdocs.merger.domain.options/swapoptions/second_page_number/) | The second page number to exchange. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import SwapOptions

with Merger("./input.pdf") as merger:
    merger.swap_pages(SwapOptions(1, 3))
    merger.save("./output.pdf")
```

### See Also
* module [`groupdocs.merger.domain.options`](/merger/python-net/groupdocs.merger.domain.options/)
