---
title: move_page method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Moves page to a new position within a document of known format."
type: docs
url: /python-net/groupdocs.merger/imerger/move_page/
is_root: false
weight: 1060
---


## move_page {#move_options}

Moves page to a new position within a document of known format.

Relocates any page to a different position within a document. All other pages shift to accommodate the move. The operation is configured through [`MoveOptions`](/merger/python-net/groupdocs.merger.domain.options/moveoptions/).

```python
def move_page(self, move_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| move_options | `IMoveOptions` |  |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import MoveOptions

def move_document_page():
    # Load the source PDF document
    with Merger("./input.pdf") as merger:
        # Move page 4 to position 1 (the beginning of the document)
        merger.move_page(MoveOptions(4, 1))
        # Save the document with the updated page order
        merger.save("./output.pdf")

if __name__ == "__main__":
    move_document_page()
```

### Aliases

These names call `move_page` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `move_page_imove_options` | `move_page_imove_options(move_options)` |

### See Also
* class [`IMerger`](/merger/python-net/groupdocs.merger/imerger/)
