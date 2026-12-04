---
title: ExtractOptions class
second_title: GroupDocs.Merger for Python via .NET API References
description: "Provides options to extract the document pages."
type: docs
url: /python-net/groupdocs.merger.domain.options/extractoptions/
is_root: false
weight: 30
---


## ExtractOptions class

Provides options to extract the document pages.

At least one page number is required; a call with no page numbers is rejected.

The ExtractOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/extractoptions/__init__/) | Initializes a new instance of the [`ExtractOptions`](/merger/python-net/groupdocs.merger.domain.options/extractoptions/) class. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/extractoptions/__init__/#page_numbers) | Initializes a new [`ExtractOptions`](/merger/python-net/groupdocs.merger.domain.options/extractoptions/) instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/extractoptions/__init__/#start_number-end_number) | Initializes a new ExtractOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/extractoptions/__init__/#start_number-end_number-mode) | Initializes a new ExtractOptions instance. |

### Properties
| Property | Description |
| :- | :- |
| [pages](/merger/python-net/groupdocs.merger.domain.options/extractoptions/pages/) | The page numbers for the page options. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import ExtractOptions

with Merger("./input.pdf") as merger:
    merger.extract_pages(ExtractOptions([1, 2]))
    merger.save("./output.pdf")
```

### Guides
Task guides that use `ExtractOptions`:

* [Quick Start Guide](/merger/python-net/guides/quick-start-guide/)

### See Also
* module [`groupdocs.merger.domain.options`](/merger/python-net/groupdocs.merger.domain.options/)
