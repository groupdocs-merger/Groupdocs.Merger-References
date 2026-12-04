---
title: PdfJoinOptions class
second_title: GroupDocs.Merger for Python via .NET API References
description: "Represents the PDF join options."
type: docs
url: /python-net/groupdocs.merger.domain.options/pdfjoinoptions/
is_root: false
weight: 500
---


## PdfJoinOptions class

Represents the PDF join options.

When no page numbers are given, the operation applies to every page of the document.

The PdfJoinOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/pdfjoinoptions/__init__/) | Initializes a new instance of the [`PdfJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/pdfjoinoptions/) class. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/pdfjoinoptions/__init__/#page_numbers) | Initializes a new PdfJoinOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/pdfjoinoptions/__init__/#start_number-end_number) | Initializes a new PdfJoinOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/pdfjoinoptions/__init__/#start_number-end_number-mode) | Initializes a new PdfJoinOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/pdfjoinoptions/__init__/#file_type) | Initializes a new instance of the [`PdfJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/pdfjoinoptions/) class. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/pdfjoinoptions/__init__/#file_type-page_numbers) | Initializes a new instance of the PdfJoinOptions class. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/pdfjoinoptions/__init__/#file_type-start_number-end_number) | Initializes a new PdfJoinOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/pdfjoinoptions/__init__/#file_type-start_number-end_number-mode) | Initializes a new PdfJoinOptions instance. |

### Properties
| Property | Description |
| :- | :- |
| [pages](/merger/python-net/groupdocs.merger.domain.options/pdfjoinoptions/pages/) | The page numbers for the page options. |
| [preserve_accessibility](/merger/python-net/groupdocs.merger.domain.options/pdfjoinoptions/preserve_accessibility/) | The property indicates whether PDF accessibility (tagged PDF structure) should be preserved during merge; when True, the merged document will have auto-generated accessibility tags for PDF/UA compliance (default is False). |
| [type](/merger/python-net/groupdocs.merger.domain.options/pdfjoinoptions/type/) | The type of the file to join. |
| [use_bookmarks](/merger/python-net/groupdocs.merger.domain.options/pdfjoinoptions/use_bookmarks/) | The property indicates whether all bookmarks are copied by default. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import PdfJoinOptions

def merge_pdf_with_bookmarks():
    # Load the first document as the merge base
    with Merger("./input.pdf") as merger:
        # Configure join options to preserve bookmarks
        pdf_join_options = PdfJoinOptions()
        pdf_join_options.use_bookmarks = True
        # Append the second PDF document with bookmark options applied
        merger.join("./input2.pdf", pdf_join_options)
        # Save the combined document
        merger.save("./output.pdf")
```

### Guides
Task guides that use `PdfJoinOptions`:

* [Merge PDF](/merger/python-net/guides/pdf/)

### See Also
* module [`groupdocs.merger.domain.options`](/merger/python-net/groupdocs.merger.domain.options/)
