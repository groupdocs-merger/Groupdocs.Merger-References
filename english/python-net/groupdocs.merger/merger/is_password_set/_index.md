---
title: is_password_set method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Checks whether the document is password protected."
type: docs
url: /python-net/groupdocs.merger/merger/is_password_set/
is_root: false
weight: 1100
---


## is_password_set

Checks whether the document is password protected.

- More about how to protect document with password: [How to protect PDF, Word, Excel and PowerPoint documents with password](https://docs.groupdocs.com/merger/python-net/add-document-password/)
- More about how to update or change document password: [How to change document password](https://docs.groupdocs.com/merger/python-net/update-document-password/)
- More about how to check document password protected or not: [How to check document password protection](https://docs.groupdocs.com/merger/python-net/check-document-password-protection/)
- More about how to remove document password: [How to remove PDF, Word, Excel and PowerPoint documents password](https://docs.groupdocs.com/merger/python-net/remove-document-password/)

```python
def is_password_set(self):
    ...
```

**Returns:** bool: Indicates whether the document is protected.

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import LoadOptions

def check_document_password_protection():
    # Provide the current password so the protected document can be opened
    load_options = LoadOptions(password="p@ss")
    # Load the password‑protected document
    with Merger("./protected.pdf", load_options) as merger:
        # Returns True if the document has an open password set
        protected = merger.is_password_set()
        print("Is password set:", protected)

if __name__ == "__main__":
    check_document_password_protection()
```

### See Also
* class [`Merger`](/merger/python-net/groupdocs.merger/merger/)
