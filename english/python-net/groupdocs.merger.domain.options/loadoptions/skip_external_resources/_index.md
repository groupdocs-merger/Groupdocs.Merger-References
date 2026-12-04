---
title: skip_external_resources property
second_title: GroupDocs.Merger for Python via .NET API References
description: "The property determines whether external resources are loaded."
type: docs
url: /python-net/groupdocs.merger.domain.options/loadoptions/skip_external_resources/
is_root: false
weight: 2050
---


## skip_external_resources property

The property determines whether external resources are loaded. If True, no external resource is loaded except those matching [`LoadOptions.WhitelistedResources`](/merger/python-net/groupdocs.merger.domain.options/loadoptions/whitelisted_resources/) or allowed by [`LoadOptions.ExternalResourceHandler`](/merger/python-net/groupdocs.merger.domain.options/loadoptions/external_resource_handler/). Default value is True.

Loading resources named by an untrusted document can reach internal network addresses, leak Windows credentials through UNC paths, or copy local files into the output. Set to False only for trusted input.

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
* class [`LoadOptions`](/merger/python-net/groupdocs.merger.domain.options/loadoptions/)
