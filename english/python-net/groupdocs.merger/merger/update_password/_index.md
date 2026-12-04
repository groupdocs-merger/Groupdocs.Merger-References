---
title: update_password method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Updates the existing password for a document."
type: docs
url: /python-net/groupdocs.merger/merger/update_password/
is_root: false
weight: 1190
---


## update_password {#update_password_options}

Updates the existing password for a document.

- More about how to protect document with password: [How to protect PDF, Word, Excel and PowerPoint documents with password](https://docs.groupdocs.com/merger/python-net/add-document-password/)
- More about how to update or change document password: [How to change document password](https://docs.groupdocs.com/merger/python-net/update-document-password/)
- More about how to check document password protected or not: [How to check document password protection](https://docs.groupdocs.com/merger/python-net/check-document-password-protection/)
- More about how to remove document password: [How to remove PDF, Word, Excel and PowerPoint documents password](https://docs.groupdocs.com/merger/python-net/remove-document-password/)

```python
def update_password(self, update_password_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| update_password_options | `IUpdatePasswordOptions` | The options for specifying the current/new passwords. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `update_password_options` is None. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import LoadOptions, UpdatePasswordOptions

def update_document_password():
    # Supply the current (old) password so the protected document can be opened
    load_options = LoadOptions(password="old_p@ss")
    # Load the password-protected document
    with Merger("./protected.pdf", load_options) as merger:
        # Define the replacement password
        update_options = UpdatePasswordOptions("new_p@ss")
        # Apply the new password to the document
        merger.update_password(update_options)
        # Save the document encrypted with the new password
        merger.save("./output.pdf")

if __name__ == "__main__":
    update_document_password()
```

### Aliases

These names call `update_password` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `update_password_iupdate_password_options` | `update_password_iupdate_password_options(update_password_options)` |

### See Also
* class [`Merger`](/merger/python-net/groupdocs.merger/merger/)
