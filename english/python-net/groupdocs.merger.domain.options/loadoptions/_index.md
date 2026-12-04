---
title: LoadOptions class
second_title: GroupDocs.Merger for Python via .NET API References
description: "Provides options for the document loading."
type: docs
url: /python-net/groupdocs.merger.domain.options/loadoptions/
is_root: false
weight: 370
---


## LoadOptions class

Provides options for the document loading.

The LoadOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/loadoptions/__init__/#file_type) | Initializes a new LoadOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/loadoptions/__init__/#password) | Initializes a new LoadOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/loadoptions/__init__/#password-encoding) | Initializes a new LoadOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/loadoptions/__init__/#file_type-password) | Initializes a new LoadOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/loadoptions/__init__/#file_type-password-encoding) | Initializes a new LoadOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/loadoptions/__init__/#extension-file_type-password-encoding) | Initializes a new LoadOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/loadoptions/__init__/#ini_file_type-file_type-password-encoding) | Initializes a new LoadOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/loadoptions/__init__/#ini_file_type-file_type-password) | Initializes a new LoadOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/loadoptions/__init__/#ini_file_type-file_type) | Initializes a new LoadOptions instance. |

### Properties
| Property | Description |
| :- | :- |
| [encoding](/merger/python-net/groupdocs.merger.domain.options/loadoptions/encoding/) | The encoding used when opening text-based files such as [`FileType.csv`](/merger/python-net/groupdocs.merger.domain/filetype/csv/) or [`FileType.txt`](/merger/python-net/groupdocs.merger.domain/filetype/txt/). |
| [extension](/merger/python-net/groupdocs.merger.domain.options/loadoptions/extension/) | The extension of the file to init. |
| [external_resource_handler](/merger/python-net/groupdocs.merger.domain.options/loadoptions/external_resource_handler/) | The handler that is called for every external resource before it is loaded and can allow, skip, or replace it. Default value is None. |
| [password](/merger/python-net/groupdocs.merger.domain.options/loadoptions/password/) | The password for opening password-protected file. |
| [skip_external_resources](/merger/python-net/groupdocs.merger.domain.options/loadoptions/skip_external_resources/) | The property determines whether external resources are loaded. If True, no external resource is loaded except those matching [`LoadOptions.WhitelistedResources`](/merger/python-net/groupdocs.merger.domain.options/loadoptions/whitelisted_resources/) or allowed by [`LoadOptions.ExternalResourceHandler`](/merger/python-net/groupdocs.merger.domain.options/loadoptions/external_resource_handler/). Default value is True. |
| [type](/merger/python-net/groupdocs.merger.domain.options/loadoptions/type/) | The type of the file to load. |
| [whitelisted_resources](/merger/python-net/groupdocs.merger.domain.options/loadoptions/whitelisted_resources/) | The absolute URI prefixes of external resources that are loaded while [`LoadOptions.SkipExternalResources`](/merger/python-net/groupdocs.merger.domain.options/loadoptions/skip_external_resources/) is true. |

### Example

```python
from groupdocs.merger.domain.options import LoadOptions

# Supply the current password so the protected document can be opened
load_options = LoadOptions(password="p@ss")
```

### See Also
* module [`groupdocs.merger.domain.options`](/merger/python-net/groupdocs.merger.domain.options/)
