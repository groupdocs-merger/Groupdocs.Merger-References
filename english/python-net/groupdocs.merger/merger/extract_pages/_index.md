---
title: extract_pages method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Creates a new document containing selected pages from the source document."
type: docs
url: /python-net/groupdocs.merger/merger/extract_pages/
is_root: false
weight: 1060
---


## extract_pages {#extract_options}

Creates a new document containing selected pages from the source document.

Learn more:
- More about how to extract specific document pages or page range: https://docs.groupdocs.com/merger/python-net/extract-pages/

```python
def extract_pages(self, extract_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| extract_options | `IExtractOptions` | The page options. |

| Raises | Description |
| :- | :- |
| `ValueError` | When `extract_options` is None. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import ExtractOptions

with Merger("./input.pdf") as merger:
    # Extract pages 2, 4, and 6 into a new document
    merger.extract_pages(ExtractOptions([2, 4, 6]))
    merger.save("./output.pdf")
```

### Aliases

These names call `extract_pages` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `extract_pages_iextract_options` | `extract_pages_iextract_options(extract_options)` |

### See Also
* class [`Merger`](/merger/python-net/groupdocs.merger/merger/)
