---
title: UpdatePasswordOptions class
second_title: GroupDocs.Merger for Python via .NET API References
description: "Provides options for updating a document password."
type: docs
url: /python-net/groupdocs.merger.domain.options/updatepasswordoptions/
is_root: false
weight: 690
---


## UpdatePasswordOptions class

Provides options for updating a document password.

The UpdatePasswordOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/updatepasswordoptions/__init__/#new_password) | Initializes a new UpdatePasswordOptions instance with the specified new password. |

### Properties
| Property | Description |
| :- | :- |
| [new_password](/merger/python-net/groupdocs.merger.domain.options/updatepasswordoptions/new_password/) | The new password for the document protection. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import LoadOptions, UpdatePasswordOptions

def update_document_password():
    # Open the protected document with the current password
    load_options = LoadOptions(password="old_p@ss")
    with Merger("./protected.pdf", load_options) as merger:
        # Set the new password
        update_options = UpdatePasswordOptions("new_p@ss")
        merger.update_password(update_options)
        # Save the document with the new password
        merger.save("./output.pdf")
```

### See Also
* module [`groupdocs.merger.domain.options`](/merger/python-net/groupdocs.merger.domain.options/)
