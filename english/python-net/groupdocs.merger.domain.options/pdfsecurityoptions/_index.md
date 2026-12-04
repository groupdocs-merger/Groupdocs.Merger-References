---
title: PdfSecurityOptions class
second_title: GroupDocs.Merger for Python via .NET API References
description: "Represents PDF document security options."
type: docs
url: /python-net/groupdocs.merger.domain.options/pdfsecurityoptions/
is_root: false
weight: 520
---


## PdfSecurityOptions class

Represents PDF document security options.

The PdfSecurityOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/pdfsecurityoptions/__init__/#password) | Initializes a new instance of the [`PdfSecurityOptions`](/merger/python-net/groupdocs.merger.domain.options/pdfsecurityoptions/) class. |

### Properties
| Property | Description |
| :- | :- |
| [owner_password](/merger/python-net/groupdocs.merger.domain.options/pdfsecurityoptions/owner_password/) | The password required to change permission settings. |
| [password](/merger/python-net/groupdocs.merger.domain.options/pdfsecurityoptions/password/) | The password for document protection. |
| [permissions](/merger/python-net/groupdocs.merger.domain.options/pdfsecurityoptions/permissions/) | The PDF document permissions such as printing, modification and data extraction. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import PdfSecurityOptions, PdfSecurityPermissions

def add_password_to_pdf_with_permissions():
    # Load the source PDF document
    with Merger("./input.pdf") as merger:
        # Create PDF-specific security options with an open password
        security_options = PdfSecurityOptions("p@ss")
        # Deny printing so the recipient cannot print the document
        security_options.permissions = PdfSecurityPermissions.DENY_PRINTING
        # Apply the password and permissions
        merger.add_password(security_options)
        # Save the protected PDF
        merger.save("./output.pdf")
```

### See Also
* module [`groupdocs.merger.domain.options`](/merger/python-net/groupdocs.merger.domain.options/)
