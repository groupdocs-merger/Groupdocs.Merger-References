---
title: RemoveOptions class
second_title: GroupDocs.Merger for Python via .NET API References
description: "Provides options for removing pages."
type: docs
url: /python-net/groupdocs.merger.domain.options/removeoptions/
is_root: false
weight: 570
---


## RemoveOptions class

Provides options for removing pages.

At least one page number is required; a call with no page numbers is rejected.

The RemoveOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/removeoptions/__init__/) | Initializes a new instance of the [`RemoveOptions`](/merger/python-net/groupdocs.merger.domain.options/removeoptions/) class. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/removeoptions/__init__/#page_numbers) | Initializes a new RemoveOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/removeoptions/__init__/#start_number-end_number) | Initializes a new RemoveOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/removeoptions/__init__/#start_number-end_number-mode) | Initializes a new RemoveOptions instance. |

### Properties
| Property | Description |
| :- | :- |
| [pages](/merger/python-net/groupdocs.merger.domain.options/removeoptions/pages/) | The page numbers for the page options. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import RemoveOptions

def quick_remove_page():
    # Load the source document
    with Merger("./input.pdf") as merger:
        # Remove page 2
        merger.remove_pages(RemoveOptions([2]))
        # Save the modified document
        merger.save("./output.pdf")

if __name__ == "__main__":
    quick_remove_page()
```

### See Also
* module [`groupdocs.merger.domain.options`](/merger/python-net/groupdocs.merger.domain.options/)
