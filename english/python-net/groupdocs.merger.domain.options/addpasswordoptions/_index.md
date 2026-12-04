---
title: AddPasswordOptions class
second_title: GroupDocs.Merger for Python via .NET API References
description: "Provides options for adding a document password."
type: docs
url: /python-net/groupdocs.merger.domain.options/addpasswordoptions/
is_root: false
weight: 10
---


## AddPasswordOptions class

Provides options for adding a document password.

The AddPasswordOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/addpasswordoptions/__init__/#password) | Initializes a new AddPasswordOptions instance. |

### Properties
| Property | Description |
| :- | :- |
| [password](/merger/python-net/groupdocs.merger.domain.options/addpasswordoptions/password/) | The password for document protection. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import AddPasswordOptions

with Merger("./input.pdf") as merger:
    options = AddPasswordOptions("p@ss")
    merger.add_password(options)
    merger.save("./output.pdf")
```

### Guides
Task guides that use `AddPasswordOptions`:

* [Add Document Password](/merger/python-net/guides/add-document-password/)

### See Also
* module [`groupdocs.merger.domain.options`](/merger/python-net/groupdocs.merger.domain.options/)
