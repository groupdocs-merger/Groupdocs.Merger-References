---
title: __init__ constructor
second_title: GroupDocs.Merger for Python via .NET API References
description: "Initializes a new DocumentInfo instance."
type: docs
url: /python-net/groupdocs.merger.domain.result/documentinfo/__init__/
is_root: false
weight: 10
---


## __init__ {#file_type-pages-size}

Initializes a new DocumentInfo instance.

```python
def __init__(self, file_type, pages, size):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_type | `FileType` | The type of the file. |
| pages | `list[IPageInfo]` | The list of pages to view. |
| size | `int` | The size of the file. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `pages` is None. |

### See Also
* class [`DocumentInfo`](/merger/python-net/groupdocs.merger.domain.result/documentinfo/)
