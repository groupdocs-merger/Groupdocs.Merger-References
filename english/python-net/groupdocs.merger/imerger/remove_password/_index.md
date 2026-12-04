---
title: remove_password method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Removes password from document."
type: docs
url: /python-net/groupdocs.merger/imerger/remove_password/
is_root: false
weight: 1080
---


## remove_password

Removes password from document.

The document must be opened with the correct password using [`LoadOptions`](/merger/python-net/groupdocs.merger.domain.options/loadoptions/); omitting the password for a protected document raises `IncorrectPasswordException`.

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
    # Load the password‑protected document
    with Merger("./protected.pdf", load_options) as merger:
        # Remove the open password from the document
        merger.remove_password()
        # Save the decrypted (unprotected) document
        merger.save("./output.pdf")
```

### See Also
* class [`IMerger`](/merger/python-net/groupdocs.merger/imerger/)
