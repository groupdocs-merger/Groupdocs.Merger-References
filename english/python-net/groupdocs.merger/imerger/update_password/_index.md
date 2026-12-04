---
title: update_password method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Updates existing password for document."
type: docs
url: /python-net/groupdocs.merger/imerger/update_password/
is_root: false
weight: 1130
---


## update_password {#update_password_options}

Updates existing password for document.

```python
def update_password(self, update_password_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| update_password_options | `IUpdatePasswordOptions` |  |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import LoadOptions, UpdatePasswordOptions

def update_document_password():
    load_options = LoadOptions(password="old_p@ss")
    with Merger("./protected.pdf", load_options) as merger:
        update_options = UpdatePasswordOptions("new_p@ss")
        merger.update_password(update_options)
        merger.save("./output.pdf")
```

### Aliases

These names call `update_password` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `update_password_iupdate_password_options` | `update_password_iupdate_password_options(update_password_options)` |

### See Also
* class [`IMerger`](/merger/python-net/groupdocs.merger/imerger/)
