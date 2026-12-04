---
title: change_orientation method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Applies a new orientation mode for the specified pages."
type: docs
url: /python-net/groupdocs.merger/merger/change_orientation/
is_root: false
weight: 1030
---


## change_orientation {#orientation_options}

Applies a new orientation mode for the specified pages.

Learn more

- More about how to change orientation for Microsoft Word document pages: https://docs.groupdocs.com/merger/python-net/change-page-orientation/

```python
def change_orientation(self, orientation_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| orientation_options | `IOrientationOptions` | The change orientation options. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `orientation_options` is None. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import OrientationOptions, OrientationMode

with Merger("./input.pdf") as merger:
    merger.change_orientation(OrientationOptions(OrientationMode.LANDSCAPE, [1, 2]))
    merger.save("./output.pdf")
```

### Aliases

These names call `change_orientation` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `change_orientation_iorientation_options` | `change_orientation_iorientation_options(orientation_options)` |

### See Also
* class [`Merger`](/merger/python-net/groupdocs.merger/merger/)
