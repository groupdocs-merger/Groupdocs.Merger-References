---
title: swap_pages method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Swaps two pages within a document of known format."
type: docs
url: /python-net/groupdocs.merger/imerger/swap_pages/
is_root: false
weight: 1120
---


## swap_pages {#swap_options}

Swaps two pages within a document of known format.

The operation exchanges the positions of the specified pages while preserving the order of all other pages. Configuration is provided via a [`SwapOptions`](/merger/python-net/groupdocs.merger.domain.options/swapoptions/) instance that defines the page indices to swap.

```python
def swap_pages(self, swap_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| swap_options | `ISwapOptions` |  |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import SwapOptions

def swap_document_pages():
    # Load the source PDF document
    with Merger("./input.pdf") as merger:
        # Swap page 1 and page 3 — they will exchange positions in the output
        merger.swap_pages(SwapOptions(1, 3))
        # Save the document with the pages swapped
        merger.save("./output.pdf")

if __name__ == "__main__":
    swap_document_pages()
```

### Aliases

These names call `swap_pages` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `swap_pages_iswap_options` | `swap_pages_iswap_options(swap_options)` |

### See Also
* class [`IMerger`](/merger/python-net/groupdocs.merger/imerger/)
