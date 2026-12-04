---
title: add_page method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Adds a page to the page collection."
type: docs
url: /python-net/groupdocs.merger.domain.builders/pagebuilder/add_page/
is_root: false
weight: 1010
---


## add_page {#document_index-page_number}

Adds a page to the page collection.

```python
def add_page(self, document_index, page_number):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document_index | `int` | DocumentInfo index. |
| page_number | `int` | PageInfo number. |

## add_page {#page}

Add page to the page collection.

```python
def add_page(self, page):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| page | `IPageInfo` | PageInfo instance. |

### Aliases

These names call `add_page` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `add_page_int32` | `add_page_int32(document_index, page_number)` |
| `add_page_ipage_info` | `add_page_ipage_info(page)` |

### See Also
* class [`PageBuilder`](/merger/python-net/groupdocs.merger.domain.builders/pagebuilder/)
