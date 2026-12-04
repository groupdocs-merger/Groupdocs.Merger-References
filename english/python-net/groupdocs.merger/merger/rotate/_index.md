---
title: rotate method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Rotate image or pages of the document."
type: docs
url: /python-net/groupdocs.merger/merger/rotate/
is_root: false
weight: 1150
---


## rotate {#rotate_options}

Rotate image or pages of the document.

Learn more

- More about how to rotate PDF document pages: [How to rotate PDF document pages](https://docs.groupdocs.com/merger/python-net/rotate-pages/)

```python
def rotate(self, rotate_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| rotate_options | `IRotateOptions` | The options for the page rotating. |

| Raises | Description |
| :- | :- |
| `ValueError` | When `rotate_options` is None. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import RotateOptions, RotateMode

def rotate_document_pages():
    # Load the source PDF document
    with Merger("./input.pdf") as merger:
        # Rotate pages 1 and 2 by 90 degrees clockwise
        # Pass page numbers as a list — positional integer arguments are not supported
        merger.rotate(RotateOptions(RotateMode.ROTATE90, [1, 2]))
        # Save the document with the rotated pages
        merger.save("./output.pdf")

if __name__ == "__main__":
    rotate_document_pages()
```

### Aliases

These names call `rotate` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `rotate_irotate_options` | `rotate_irotate_options(rotate_options)` |

### See Also
* class [`Merger`](/merger/python-net/groupdocs.merger/merger/)
