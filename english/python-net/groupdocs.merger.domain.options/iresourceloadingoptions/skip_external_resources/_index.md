---
title: skip_external_resources property
second_title: GroupDocs.Merger for Python via .NET API References
description: "The flag indicating whether external resources are loaded."
type: docs
url: /python-net/groupdocs.merger.domain.options/iresourceloadingoptions/skip_external_resources/
is_root: false
weight: 2020
---


## skip_external_resources property

The flag indicating whether external resources are loaded.

If True, no external resource is loaded except those matching [`IResourceLoadingOptions.whitelisted_resources`](/merger/python-net/groupdocs.merger.domain.options/iresourceloadingoptions/whitelisted_resources/) or allowed by [`IResourceLoadingOptions.external_resource_handler`](/merger/python-net/groupdocs.merger.domain.options/iresourceloadingoptions/external_resource_handler/). Default value is True.

### Definition:
```python
@property
def skip_external_resources(self):
    ...
@skip_external_resources.setter
def skip_external_resources(self, value):
    ...
```

### See Also
* class [`IResourceLoadingOptions`](/merger/python-net/groupdocs.merger.domain.options/iresourceloadingoptions/)
