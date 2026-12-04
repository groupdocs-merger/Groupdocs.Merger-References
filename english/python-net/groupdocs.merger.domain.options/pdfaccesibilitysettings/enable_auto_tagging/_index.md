---
title: enable_auto_tagging property
second_title: GroupDocs.Merger for Python via .NET API References
description: "The property enables auto tagging, adding a logical structure tree to the saved PDF document."
type: docs
url: /python-net/groupdocs.merger.domain.options/pdfaccesibilitysettings/enable_auto_tagging/
is_root: false
weight: 2010
---


## enable_auto_tagging property

The property enables auto tagging, adding a logical structure tree to the saved PDF document.

The saved document keeps the PDF format and the title of the source document. Auto tagging does not make the document PDF/UA compliant: a source that is not marked as PDF/UA is saved without that mark, and a source that is already marked as PDF/UA keeps its mark.

### Definition:
```python
@property
def enable_auto_tagging(self):
    ...
@enable_auto_tagging.setter
def enable_auto_tagging(self, value):
    ...
```

### See Also
* class [`PdfAccesibilitySettings`](/merger/python-net/groupdocs.merger.domain.options/pdfaccesibilitysettings/)
