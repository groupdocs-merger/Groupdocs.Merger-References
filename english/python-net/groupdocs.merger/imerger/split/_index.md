---
title: split method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Splits the single document to multiple documents."
type: docs
url: /python-net/groupdocs.merger/imerger/split/
is_root: false
weight: 1110
---


## split {#split_options}

Splits the single document to multiple documents.

```python
def split(self, split_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| split_options | `ISplitOptions` |  |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import SplitOptions

with Merger("./input.pdf") as merger:
    merger.split(SplitOptions("./page_{0}.pdf", [1, 2, 3]))
```

## split {#split_options}

Splits the single document into multiple documents.

Specify the output file naming pattern and the pages or intervals to split using a [`SplitOptions`](/merger/python-net/groupdocs.merger.domain.options/splitoptions/) instance.

```python
def split(self, split_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| split_options | `ITextSplitOptions` |  |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import SplitOptions

with Merger("./input.pdf") as merger:
    merger.split(SplitOptions("./page_{0}.pdf", [1, 2, 3]))
```

### Aliases

These names call `split` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `split_isplit_options` | `split_isplit_options(split_options)` |
| `split_itext_split_options` | `split_itext_split_options(split_options)` |

### See Also
* class [`IMerger`](/merger/python-net/groupdocs.merger/imerger/)
