---
title: IPageInfo class
second_title: GroupDocs.Merger for Python via .NET API References
description: "Represents page description properties."
type: docs
url: /python-net/groupdocs.merger.domain.result/ipageinfo/
is_root: false
weight: 30
---


## IPageInfo class

Represents page description properties.

The IPageInfo type exposes the following members:

### Properties
| Property | Description |
| :- | :- |
| [document](/merger/python-net/groupdocs.merger.domain.result/ipageinfo/document/) | The document info. |
| [height](/merger/python-net/groupdocs.merger.domain.result/ipageinfo/height/) | The page height in pixels when converted to an image. |
| [number](/merger/python-net/groupdocs.merger.domain.result/ipageinfo/number/) | The page number. |
| [visible](/merger/python-net/groupdocs.merger.domain.result/ipageinfo/visible/) | The page visibility flag indicating whether the page is visible. |
| [width](/merger/python-net/groupdocs.merger.domain.result/ipageinfo/width/) | The page width in pixels when converted to an image. |

### Example

```python
from groupdocs.merger import Merger

with Merger("doc.pdf") as merger:
    info = merger.get_document_info()
    for page in info.pages:
        print(f"Page {page.number}: {page.width}x{page.height}")
```

### See Also
* module [`groupdocs.merger.domain.result`](/merger/python-net/groupdocs.merger.domain.result/)
