---
title: remove_pages method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Removes pages from a document of known format."
type: docs
url: /python-net/groupdocs.merger/imerger/remove_pages/
is_root: false
weight: 1070
---


## remove_pages {#remove_options}

Removes pages from a document of known format.

```python
def remove_pages(self, remove_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| remove_options | `IRemoveOptions` |  |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import RemoveOptions

with Merger("./input.pdf") as merger:
    merger.remove_pages(RemoveOptions([2]))
    merger.save("./output.pdf")
```

### Aliases

These names call `remove_pages` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `remove_pages_iremove_options` | `remove_pages_iremove_options(remove_options)` |

### See Also
* class [`IMerger`](/merger/python-net/groupdocs.merger/imerger/)
