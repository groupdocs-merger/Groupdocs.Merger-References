---
title: whitelisted_resources property
second_title: GroupDocs.Merger for Python via .NET API References
description: "The absolute URI prefixes of external resources that are loaded while IResourceLoadingOptions.skip_external_resources is true, for example https://cdn.example.com/assets/ or file:///C:/assets/."
type: docs
url: /python-net/groupdocs.merger.domain.options/iresourceloadingoptions/whitelisted_resources/
is_root: false
weight: 2030
---


## whitelisted_resources property

The absolute URI prefixes of external resources that are loaded while [`IResourceLoadingOptions.skip_external_resources`](/merger/python-net/groupdocs.merger.domain.options/iresourceloadingoptions/skip_external_resources/) is true, for example `https://cdn.example.com/assets/` or `file:///C:/assets/`.

A resource matches an entry when scheme, host (exact, no subdomains) and port are equal and its path starts with the entry's path at a `/` boundary; paths are compared case‑sensitively after dot segments are removed. Local and UNC paths are compared as `file:` URIs. Relative and protocol‑relative (`//host/...`) references never match an `http` or `https` entry. An entry that is empty, not an absolute URI, carries a query or fragment, or contains `%2F`, `%5C` or `%2E` is rejected with `ValueError` when the [`Merger`](/merger/python-net/groupdocs.merger/merger/) is created. When an allowed resource redirects to another location, the redirect is followed.

### Definition:
```python
@property
def whitelisted_resources(self):
    ...
@whitelisted_resources.setter
def whitelisted_resources(self, value):
    ...
```

### See Also
* class [`IResourceLoadingOptions`](/merger/python-net/groupdocs.merger.domain.options/iresourceloadingoptions/)
