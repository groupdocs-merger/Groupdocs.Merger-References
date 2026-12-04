---
title: extract_pages method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Creates a new document containing selected pages from the source document."
type: docs
url: /python-net/groupdocs.merger/imerger/extract_pages/
is_root: false
weight: 1030
---


## extract_pages {#extract_options}

Creates a new document containing selected pages from the source document.

```python
def extract_pages(self, extract_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| extract_options | `IExtractOptions` |  |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import ExtractOptions

with Merger("./input.pdf") as merger:
    merger.extract_pages(ExtractOptions([1, 2]))
    merger.save("./output.pdf")
```

### Aliases

These names call `extract_pages` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `extract_pages_iextract_options` | `extract_pages_iextract_options(extract_options)` |

### See Also
* class [`IMerger`](/merger/python-net/groupdocs.merger/imerger/)
