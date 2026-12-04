---
title: __init__ constructor
second_title: GroupDocs.Merger for Python via .NET API References
description: "Initializes a new SwapOptions instance."
type: docs
url: /python-net/groupdocs.merger.domain.options/swapoptions/__init__/
is_root: false
weight: 10
---


## __init__ {#first_page_number-second_page_number}

Initializes a new SwapOptions instance.

```python
def __init__(self, first_page_number, second_page_number):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| first_page_number | `int` | The first page number. |
| second_page_number | `int` | The second page number. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import SwapOptions

with Merger("./input.pdf") as merger:
    merger.swap_pages(SwapOptions(1, 3))
    merger.save("./output.pdf")
```

### See Also
* class [`SwapOptions`](/merger/python-net/groupdocs.merger.domain.options/swapoptions/)
