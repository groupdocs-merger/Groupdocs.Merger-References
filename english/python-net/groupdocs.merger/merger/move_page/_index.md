---
title: move_page method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Moves page to a new position within document of known format."
type: docs
url: /python-net/groupdocs.merger/merger/move_page/
is_root: false
weight: 1120
---


## move_page {#move_options}

Moves page to a new position within document of known format.

Learn more

- More about how to move page to another position within document: [How to move PDF, Word, Excel and PowerPoint document pages](https://docs.groupdocs.com/merger/python-net/move-page/)

```python
def move_page(self, move_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| move_options | `IMoveOptions` | The move options. |

| Raises | Description |
| :- | :- |
| `ValueError` | When `move_options` is None. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import MoveOptions

with Merger("./input.pdf") as merger:
    # Move page 4 to position 1 (the beginning of the document)
    merger.move_page(MoveOptions(4, 1))
    merger.save("./output.pdf")
```

### Aliases

These names call `move_page` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `move_page_imove_options` | `move_page_imove_options(move_options)` |

### See Also
* class [`Merger`](/merger/python-net/groupdocs.merger/merger/)
