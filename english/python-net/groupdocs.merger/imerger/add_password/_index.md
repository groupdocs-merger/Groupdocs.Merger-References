---
title: add_password method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Protects document with password."
type: docs
url: /python-net/groupdocs.merger/imerger/add_password/
is_root: false
weight: 1010
---


## add_password {#add_password_options}

Protects document with password.

```python
def add_password(self, add_password_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| add_password_options | `IAddPasswordOptions` |  |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import AddPasswordOptions

with Merger("./input.pdf") as merger:
    options = AddPasswordOptions("p@ss")
    merger.add_password(options)
    merger.save("./output.pdf")
```

### Aliases

These names call `add_password` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `add_password_iadd_password_options` | `add_password_iadd_password_options(add_password_options)` |

### See Also
* class [`IMerger`](/merger/python-net/groupdocs.merger/imerger/)
