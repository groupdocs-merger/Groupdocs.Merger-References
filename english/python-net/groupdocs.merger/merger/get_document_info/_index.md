---
title: get_document_info method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Retrieves information about document pages, including their sizes, the maximum page height, and the width of the page with the maximum height."
type: docs
url: /python-net/groupdocs.merger/merger/get_document_info/
is_root: false
weight: 1080
---


## get_document_info

Retrieves information about document pages, including their sizes, the maximum page height, and the width of the page with the maximum height.

Learn more about document file type, pages count, size and many other format‑specific properties: https://docs.groupdocs.com/merger/python-net/get-document-information/

```python
def get_document_info(self):
    ...
```

**Returns:** IDocumentInfo: Information about document properties.

### Example

```python
from groupdocs.merger import Merger

def read_document_info():
    with Merger("./input.pdf") as merger:
        info = merger.get_document_info()
        print("Type:", info.type.file_format)
        print("Pages:", info.page_count, "Size:", info.size, "bytes")
        for page in info.pages:
            print(f"  page {page.number}: {page.width}x{page.height}")
```

### See Also
* class [`Merger`](/merger/python-net/groupdocs.merger/merger/)
