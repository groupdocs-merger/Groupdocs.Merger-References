---
title: create_page_builder method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Creates a new page builder with predefined document collection."
type: docs
url: /python-net/groupdocs.merger/merger/create_page_builder/
is_root: false
weight: 1040
---


## create_page_builder {#page_builder_options}

Creates a new page builder with predefined document collection.

```python
def create_page_builder(self, page_builder_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| page_builder_options | `PageBuilderOptions` |  |

**Returns:** The created page builder.

| Raises | Description |
| :- | :- |
| `GroupDocsMergerException` | Thrown when the documents are joined as images with `IImageJoinOptions`. Load the images with a document target type, such as PDF or TIFF, to build their pages. |

### Aliases

These names call `create_page_builder` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `create_page_builder_page_builder_options` | `create_page_builder_page_builder_options(page_builder_options)` |

### See Also
* class [`Merger`](/merger/python-net/groupdocs.merger/merger/)
