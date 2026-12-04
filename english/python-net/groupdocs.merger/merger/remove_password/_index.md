---
title: remove_password method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Removes password from document."
type: docs
url: /python-net/groupdocs.merger/merger/remove_password/
is_root: false
weight: 1140
---


## remove_password

Removes password from document.

Learn more

- More about how to protect document with password: [How to protect PDF, Word, Excel and PowerPoint documents with password](https://docs.groupdocs.com/merger/python-net/add-document-password/)
- More about how to update or change document password: [How to change document password](https://docs.groupdocs.com/merger/python-net/update-document-password/)
- More about how to check document password protected or not: [How to check document password protection](https://docs.groupdocs.com/merger/python-net/check-document-password-protection/)
- More about how to remove document password: [How to remove PDF, Word, Excel and PowerPoint documents password](https://docs.groupdocs.com/merger/python-net/remove-document-password/)

```python
def remove_password(self):
    ...
```

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import LoadOptions

def remove_document_password():
    # Supply the current password so the protected document can be opened
    load_options = LoadOptions(password="p@ss")
    # Load the password-protected document
    with Merger("./protected.pdf", load_options) as merger:
        # Remove the open password from the document
        merger.remove_password()
        # Save the decrypted (unprotected) document
        merger.save("./output.pdf")
```

### See Also
* class [`Merger`](/merger/python-net/groupdocs.merger/merger/)
