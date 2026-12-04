---
title: remove_pages method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Removes pages from a document of known format."
type: docs
url: /python-net/groupdocs.merger/merger/remove_pages/
is_root: false
weight: 1130
---


## remove_pages {#remove_options}

Removes pages from a document of known format.

Learn more:
- More about how to remove page from document: https://docs.groupdocs.com/merger/python-net/remove-pages/

```python
def remove_pages(self, remove_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| remove_options | `IRemoveOptions` | The options for the numbers of pages to be removed. |

| Raises | Description |
| :- | :- |
| `ValueError` | When `remove_options` is None. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import RemoveOptions

def remove_document_pages():
    # Load the source PDF document
    with Merger("./input.pdf") as merger:
        # Remove page 2 from the document
        merger.remove_pages(RemoveOptions([2]))
        # Save the document with the specified page removed
        merger.save("./output.pdf")
```

### Aliases

These names call `remove_pages` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `remove_pages_iremove_options` | `remove_pages_iremove_options(remove_options)` |

### See Also
* class [`Merger`](/merger/python-net/groupdocs.merger/merger/)
