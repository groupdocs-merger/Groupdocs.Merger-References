---
title: pages property
second_title: GroupDocs.Merger for Python via .NET API References
description: "The page numbers for the page options."
type: docs
url: /python-net/groupdocs.merger.domain.options/ipageoptions/pages/
is_root: false
weight: 2010
---


## pages property

The page numbers for the page options.

An empty list has a meaning that depends on the operation the options are passed to: most operations apply to every page of the document, while extracting, removing, and splitting require at least one page number and reject a call without one.

### Definition:
```python
@property
def pages(self):
    ...
```

### See Also
* class [`IPageOptions`](/merger/python-net/groupdocs.merger.domain.options/ipageoptions/)
