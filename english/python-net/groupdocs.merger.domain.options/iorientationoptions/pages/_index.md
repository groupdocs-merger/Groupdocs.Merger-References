---
title: pages property
second_title: GroupDocs.Merger for Python via .NET API References
description: "The page numbers for the page options."
type: docs
url: /python-net/groupdocs.merger.domain.options/iorientationoptions/pages/
is_root: false
weight: 2020
---


## pages property

The page numbers for the page options.

An empty list's meaning is defined by the operation the options are passed to: most operations apply to every page of the document, while extracting, removing and splitting require at least one page number and reject a call without one.

### Definition:
```python
@property
def pages(self):
    ...
```

### See Also
* class [`IOrientationOptions`](/merger/python-net/groupdocs.merger.domain.options/iorientationoptions/)
