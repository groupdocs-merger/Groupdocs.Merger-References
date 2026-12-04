---
title: __init__ constructor
second_title: GroupDocs.Merger for Python via .NET API References
description: "Initializes a new PageInfo instance."
type: docs
url: /python-net/groupdocs.merger.domain.result/pageinfo/__init__/
is_root: false
weight: 10
---


## __init__ {#number-visible}

Initializes a new PageInfo instance.

```python
def __init__(self, number, visible):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| number | `int` | The page number. |
| visible | `bool` | The page visibility indicator. |

| Raises | Description |
| :- | :- |
| `ValueError` | Raised when `number` is less or equal to zero. |

## __init__ {#number-visible-width-height}

Initializes a new PageInfo instance.

```python
def __init__(self, number, visible, width, height):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| number | `int` | The page number. |
| visible | `bool` | The page visibility indicator. |
| width | `int` | The width of the page in pixels when viewing as JPG or PNG. |
| height | `int` | The height of the page in pixels when viewing as JPG or PNG. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `height` is less than or equal to zero. |

### See Also
* class [`PageInfo`](/merger/python-net/groupdocs.merger.domain.result/pageinfo/)
