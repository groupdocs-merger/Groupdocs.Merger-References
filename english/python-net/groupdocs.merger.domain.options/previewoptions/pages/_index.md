---
title: pages property
second_title: GroupDocs.Merger for Python via .NET API References
description: "The page numbers for the preview operation."
type: docs
url: /python-net/groupdocs.merger.domain.options/previewoptions/pages/
is_root: false
weight: 2040
---


## pages property

The page numbers for the preview operation.

An empty list's meaning is defined by the operation the options are passed to: most operations apply to every page of the document, while extracting, removing, and splitting require at least one page number and reject a call without one.

### Definition:
```python
@property
def pages(self):
    ...
```

### See Also
* class [`PreviewOptions`](/merger/python-net/groupdocs.merger.domain.options/previewoptions/)
