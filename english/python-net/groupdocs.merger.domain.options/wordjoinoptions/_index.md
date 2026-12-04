---
title: WordJoinOptions class
second_title: GroupDocs.Merger for Python via .NET API References
description: "The Word join options."
type: docs
url: /python-net/groupdocs.merger.domain.options/wordjoinoptions/
is_root: false
weight: 720
---


## WordJoinOptions class

The Word join options.

When no page numbers are given, the operation applies to every page of the document.

The WordJoinOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/wordjoinoptions/__init__/) | Initializes a new instance of the [`WordJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/wordjoinoptions/) class. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/wordjoinoptions/__init__/#page_numbers) | Initializes a new WordJoinOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/wordjoinoptions/__init__/#start_number-end_number) | Initializes a new [`WordJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/wordjoinoptions/) instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/wordjoinoptions/__init__/#start_number-end_number-mode) | Initializes a new WordJoinOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/wordjoinoptions/__init__/#file_type) | Initializes a new instance of [`WordJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/wordjoinoptions/). |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/wordjoinoptions/__init__/#file_type-page_numbers) | Initializes a new instance of the [`WordJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/wordjoinoptions/) class. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/wordjoinoptions/__init__/#file_type-start_number-end_number) | Initializes a new instance of the [`WordJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/wordjoinoptions/) class. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/wordjoinoptions/__init__/#file_type-start_number-end_number-mode) | Initializes a new instance of the WordJoinOptions class. |

### Properties
| Property | Description |
| :- | :- |
| [compliance](/merger/python-net/groupdocs.merger.domain.options/wordjoinoptions/compliance/) | The compliance mode for the Word OOXML format. |
| [mode](/merger/python-net/groupdocs.merger.domain.options/wordjoinoptions/mode/) | The Word join mode. |
| [pages](/merger/python-net/groupdocs.merger.domain.options/wordjoinoptions/pages/) | The page numbers for the page options. |
| [type](/merger/python-net/groupdocs.merger.domain.options/wordjoinoptions/type/) | The type of the file to join. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import WordJoinOptions, WordJoinMode

def merge_word_documents_continuous():
    # Load the first document as the merge base
    with Merger("./input.docx") as merger:
        # Configure join options for continuous (no page break) merging
        word_join_options = WordJoinOptions()
        word_join_options.mode = WordJoinMode.CONTINUOUS
        # Append the second document in continuous mode
        merger.join("./input2.docx", word_join_options)
        # Save the combined document
        merger.save("./output.docx")
```

### Guides
Task guides that use `WordJoinOptions`:

* [Merge Word documents](/merger/python-net/guides/word/)

### See Also
* module [`groupdocs.merger.domain.options`](/merger/python-net/groupdocs.merger.domain.options/)
