---
title: add_password method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Protects document with password."
type: docs
url: /python-net/groupdocs.merger/merger/add_password/
is_root: false
weight: 1010
---


## add_password {#add_password_options}

Protects document with password.

- More about how to protect document with password: [How to protect PDF, Word, Excel and PowerPoint documents with password](https://docs.groupdocs.com/merger/python-net/add-document-password/)
- More about how to update or change document password: [How to change document password](https://docs.groupdocs.com/merger/python-net/update-document-password/)
- More about how to check document password protected or not: [How to check document password protection](https://docs.groupdocs.com/merger/python-net/check-document-password-protection/)
- More about how to remove document password: [How to remove PDF, Word, Excel and PowerPoint documents password](https://docs.groupdocs.com/merger/python-net/remove-document-password/)

```python
def add_password(self, add_password_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| add_password_options | `IAddPasswordOptions` | The options for specifying the password. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `add_password_options` is None. |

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
* class [`Merger`](/merger/python-net/groupdocs.merger/merger/)
