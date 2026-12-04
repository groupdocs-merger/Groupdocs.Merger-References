---
title: PageJoinOptions class
second_title: GroupDocs.Merger for Python via .NET API References
description: "Provides options for the document joining."
type: docs
url: /python-net/groupdocs.merger.domain.options/pagejoinoptions/
is_root: false
weight: 460
---


## PageJoinOptions class

Provides options for the document joining.

When no page numbers are given, the operation applies to every page of the document.

The PageJoinOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/pagejoinoptions/__init__/) | Initializes a new instance of the [`PageJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/pagejoinoptions/) class. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/pagejoinoptions/__init__/#page_numbers) | Initializes a new instance of the [`PageJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/pagejoinoptions/) class. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/pagejoinoptions/__init__/#start_number-end_number) | Initializes a new PageJoinOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/pagejoinoptions/__init__/#start_number-end_number-mode) | Initializes a new instance of the [`PageJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/pagejoinoptions/) class. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/pagejoinoptions/__init__/#file_type) | Initializes a new PageJoinOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/pagejoinoptions/__init__/#file_type-page_numbers) | Initializes a new instance of the [`PageJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/pagejoinoptions/) class. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/pagejoinoptions/__init__/#file_type-start_number-end_number) | Initializes a new instance of the [`PageJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/pagejoinoptions/) class. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/pagejoinoptions/__init__/#file_type-start_number-end_number-mode) | Initializes a new instance of the [`PageJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/pagejoinoptions/) class. |

### Properties
| Property | Description |
| :- | :- |
| [pages](/merger/python-net/groupdocs.merger.domain.options/pagejoinoptions/pages/) | The page numbers for the page options. |
| [type](/merger/python-net/groupdocs.merger.domain.options/pagejoinoptions/type/) | The type of the file to join. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import PageJoinOptions

with Merger("./invoice.pdf") as merger:
    # pages 1 to 2 of the terms, then page 3 of the appendix
    merger.join("./terms.pdf", PageJoinOptions(1, 2))
    merger.join("./appendix.pdf", PageJoinOptions(3, 3))
    merger.save("./output.pdf")
```

### See Also
* module [`groupdocs.merger.domain.options`](/merger/python-net/groupdocs.merger.domain.options/)
