---
title: IDocumentInfo class
second_title: GroupDocs.Merger for Python via .NET API References
description: "The interface for the document description properties."
type: docs
url: /python-net/groupdocs.merger.domain.result/idocumentinfo/
is_root: false
weight: 20
---


## IDocumentInfo class

The interface for the document description properties.

The IDocumentInfo type exposes the following members:

### Properties
| Property | Description |
| :- | :- |
| [page_count](/merger/python-net/groupdocs.merger.domain.result/idocumentinfo/page_count/) | The document pages count. |
| [pages](/merger/python-net/groupdocs.merger.domain.result/idocumentinfo/pages/) | The document pages collection. |
| [size](/merger/python-net/groupdocs.merger.domain.result/idocumentinfo/size/) | The document size in bytes. |
| [type](/merger/python-net/groupdocs.merger.domain.result/idocumentinfo/type/) | The file type of the document. |

### Example

```python
from groupdocs.merger import Merger

with Merger("./input.pdf") as merger:
    info = merger.get_document_info()
    print("Type:", info.type.file_format)
    print("Pages:", info.page_count, "Size:", info.size, "bytes")
    for page in info.pages:
        print(f"  page {page.number}: {page.width}x{page.height}")
```

### See Also
* module [`groupdocs.merger.domain.result`](/merger/python-net/groupdocs.merger.domain.result/)
