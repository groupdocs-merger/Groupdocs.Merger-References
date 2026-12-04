---
title: split method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Splits a single document into multiple documents."
type: docs
url: /python-net/groupdocs.merger/merger/split/
is_root: false
weight: 1170
---


## split {#split_options}

Splits a single document into multiple documents.

- More about document split scenarios and use cases: [How to split PDF, Word, Excel and PowerPoint documents in 3 lines of code](https://docs.groupdocs.com/merger/python-net/split-document/)
- Quick guide about how to split text files in different ways: [Split text files guide](https://docs.groupdocs.com/merger/python-net/split-text-file/)

```python
def split(self, split_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| split_options | `ISplitOptions` | The page split options. |

| Raises | Description |
| :- | :- |
| `ValueError` | When `split_options` is None. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import SplitOptions

with Merger("./input.pdf") as merger:
    # Split pages 1, 2, and 3 into separate files
    merger.split(SplitOptions("./page_{0}.pdf", [1, 2, 3]))
```

## split {#split_options}

Splits a single document into multiple documents.

Learn more

- More about document split scenarios and use cases: How to split PDF, Word, Excel and PowerPoint documents in 3 lines of code (https://docs.groupdocs.com/merger/python-net/split-document/)
- Quick guide about how to split text files in different ways: Split text files guide (https://docs.groupdocs.com/merger/python-net/split-text-file/)

```python
def split(self, split_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| split_options | `ITextSplitOptions` | The text split options. |

| Raises | Description |
| :- | :- |
| `ValueError` | When `split_options` is None. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import SplitOptions

def split_document_pages():
    # Load the source PDF
    with Merger("./input.pdf") as merger:
        # Split pages 1, 2, and 3 into separate files
        # {0} in the path format is replaced with the page number
        merger.split(SplitOptions("./page_{0}.pdf", [1, 2, 3]))

if __name__ == "__main__":
    split_document_pages()
```

### Aliases

These names call `split` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `split_isplit_options` | `split_isplit_options(split_options)` |
| `split_itext_split_options` | `split_itext_split_options(split_options)` |

### See Also
* class [`Merger`](/merger/python-net/groupdocs.merger/merger/)
