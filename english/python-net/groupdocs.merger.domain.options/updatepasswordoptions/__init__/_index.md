---
title: __init__ constructor
second_title: GroupDocs.Merger for Python via .NET API References
description: "Initializes a new UpdatePasswordOptions instance with the specified new password."
type: docs
url: /python-net/groupdocs.merger.domain.options/updatepasswordoptions/__init__/
is_root: false
weight: 10
---


## __init__ {#new_password}

Initializes a new UpdatePasswordOptions instance with the specified new password.

```python
def __init__(self, new_password):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| new_password | `str` | The new password. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import LoadOptions, UpdatePasswordOptions

load_options = LoadOptions(password="old_p@ss")
with Merger("./protected.pdf", load_options) as merger:
    update_options = UpdatePasswordOptions("new_p@ss")
    merger.update_password(update_options)
    merger.save("./output.pdf")
```

### See Also
* class [`UpdatePasswordOptions`](/merger/python-net/groupdocs.merger.domain.options/updatepasswordoptions/)
