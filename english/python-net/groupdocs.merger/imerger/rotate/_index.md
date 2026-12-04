---
title: rotate method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Rotate pages of the document."
type: docs
url: /python-net/groupdocs.merger/imerger/rotate/
is_root: false
weight: 1090
---


## rotate {#rotate_options}

Rotate pages of the document.

```python
def rotate(self, rotate_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| rotate_options | `IRotateOptions` |  |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import RotateOptions, RotateMode

with Merger("./input.pdf") as merger:
    merger.rotate(RotateOptions(RotateMode.ROTATE90, [1, 2]))
    merger.save("./output.pdf")
```

### Aliases

These names call `rotate` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `rotate_irotate_options` | `rotate_irotate_options(rotate_options)` |

### See Also
* class [`IMerger`](/merger/python-net/groupdocs.merger/imerger/)
