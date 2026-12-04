---
title: apply_page_builder method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Applies page builder changes."
type: docs
url: /python-net/groupdocs.merger/merger/apply_page_builder/
is_root: false
weight: 1020
---


## apply_page_builder {#page_builder}

Applies page builder changes.

Learn more.

```python
def apply_page_builder(self, page_builder):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| page_builder | `PageBuilder` | The page builder. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `page_builder` is None. |
| `GroupDocsMergerException` | When the documents are joined as images with `IImageJoinOptions`. Load the images with a document target type, such as PDF or TIFF, to build their pages. |

### Aliases

These names call `apply_page_builder` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `apply_page_builder_page_builder` | `apply_page_builder_page_builder(page_builder)` |

### See Also
* class [`Merger`](/merger/python-net/groupdocs.merger/merger/)
