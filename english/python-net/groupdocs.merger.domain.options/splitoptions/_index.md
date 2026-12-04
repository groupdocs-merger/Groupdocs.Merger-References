---
title: SplitOptions class
second_title: GroupDocs.Merger for Python via .NET API References
description: "Provides options for the document page splitting."
type: docs
url: /python-net/groupdocs.merger.domain.options/splitoptions/
is_root: false
weight: 620
---


## SplitOptions class

Provides options for the document page splitting.

At least one page number is required; a call with no page numbers is rejected.

The SplitOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/splitoptions/__init__/#file_path_format-page_numbers) | Initializes a new SplitOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/splitoptions/__init__/#file_path_format-page_numbers-split_mode) | Initializes a new SplitOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/splitoptions/__init__/#file_path_format-start_number-end_number) | Initializes a new SplitOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/splitoptions/__init__/#file_path_format-start_number-end_number-mode) | Initializes a new SplitOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/splitoptions/__init__/#create_split_stream) | Initializes a new instance of SplitOptions. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/splitoptions/__init__/#create_split_stream-page_numbers) | Initializes a new SplitOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/splitoptions/__init__/#create_split_stream-page_numbers-split_mode) | Initializes a new SplitOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/splitoptions/__init__/#create_split_stream-start_number-end_number) | Initializes a new SplitOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/splitoptions/__init__/#create_split_stream-start_number-end_number-mode) | Initializes a new SplitOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/splitoptions/__init__/#create_split_stream-release_split_stream) | Initializes a new SplitOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/splitoptions/__init__/#create_split_stream-release_split_stream-page_numbers) | Initializes a new SplitOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/splitoptions/__init__/#create_split_stream-release_split_stream-page_numbers-split_mode) | Initializes a new SplitOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/splitoptions/__init__/#create_split_stream-release_split_stream-start_number-end_number) | Initializes a new SplitOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/splitoptions/__init__/#create_split_stream-release_split_stream-start_number-end_number-mode) | Initializes a new SplitOptions instance. |

### Methods
| Method | Description |
| :- | :- |
| [get_path_by_index](/merger/python-net/groupdocs.merger.domain.options/splitoptions/get_path_by_index/#index-extension) | Returns the full file path of a split document for the given index and extension. |
| [validate](/merger/python-net/groupdocs.merger.domain.options/splitoptions/validate/#file_type) | Validates the split options. |

### Properties
| Property | Description |
| :- | :- |
| [create_stream](/merger/python-net/groupdocs.merger.domain.options/splitoptions/create_stream/) | The delegate that defines a method to create an output split stream. |
| [mode](/merger/python-net/groupdocs.merger.domain.options/splitoptions/mode/) | The mode for page splitting. |
| [pages](/merger/python-net/groupdocs.merger.domain.options/splitoptions/pages/) | The page numbers for the page options. |
| [release_stream](/merger/python-net/groupdocs.merger.domain.options/splitoptions/release_stream/) | The delegate that defines a method to release the output split stream. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import SplitOptions

with Merger("./input.pdf") as merger:
    merger.split(SplitOptions("./page_{0}.pdf", [1, 2, 3]))
```

### Guides
Task guides that use `SplitOptions`:

* [Quick Start Guide](/merger/python-net/guides/quick-start-guide/)

### See Also
* module [`groupdocs.merger.domain.options`](/merger/python-net/groupdocs.merger.domain.options/)
