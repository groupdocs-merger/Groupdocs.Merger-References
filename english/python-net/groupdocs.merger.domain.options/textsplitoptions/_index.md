---
title: TextSplitOptions class
second_title: GroupDocs.Merger for Python via .NET API References
description: "Provides options for the document text splitting."
type: docs
url: /python-net/groupdocs.merger.domain.options/textsplitoptions/
is_root: false
weight: 680
---


## TextSplitOptions class

Provides options for the document text splitting.

The TextSplitOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/textsplitoptions/__init__/#file_path_format-line_numbers) | Initializes a new TextSplitOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/textsplitoptions/__init__/#file_path_format-mode-line_numbers) | Initializes a new instance of TextSplitOptions. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/textsplitoptions/__init__/#create_split_stream-line_numbers) | Initializes a new instance of TextSplitOptions. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/textsplitoptions/__init__/#create_split_stream-mode-line_numbers) | Initializes a new instance of the TextSplitOptions class. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/textsplitoptions/__init__/#create_split_stream-release_split_stream-line_numbers) | Initializes a new TextSplitOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/textsplitoptions/__init__/#create_split_stream-release_split_stream-mode-line_numbers) | Initializes a new TextSplitOptions instance. |

### Methods
| Method | Description |
| :- | :- |
| [get_path_by_index](/merger/python-net/groupdocs.merger.domain.options/textsplitoptions/get_path_by_index/#index-extension) | Returns the full file path of the split document for the specified index and file extension. |
| [validate](/merger/python-net/groupdocs.merger.domain.options/textsplitoptions/validate/#file_type) | Validates the split options. |

### Properties
| Property | Description |
| :- | :- |
| [create_stream](/merger/python-net/groupdocs.merger.domain.options/textsplitoptions/create_stream/) | The delegate that defines a method to create an output split stream. |
| [line_numbers](/merger/python-net/groupdocs.merger.domain.options/textsplitoptions/line_numbers/) | The line numbers for text splitting. |
| [mode](/merger/python-net/groupdocs.merger.domain.options/textsplitoptions/mode/) | The mode for text splitting. |
| [release_stream](/merger/python-net/groupdocs.merger.domain.options/textsplitoptions/release_stream/) | The delegate that defines a method to release the output split stream. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import TextSplitOptions, TextSplitMode

with Merger("./input.txt") as merger:
    merger.split(
        TextSplitOptions(
            file_path_format="./lines_{0}.txt",
            line_numbers=[2, 4],
            mode=TextSplitMode.LINES,
        )
    )
```

### See Also
* module [`groupdocs.merger.domain.options`](/merger/python-net/groupdocs.merger.domain.options/)
