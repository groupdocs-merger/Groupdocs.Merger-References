---
title: generate_preview method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Generates document pages preview."
type: docs
url: /python-net/groupdocs.merger/merger/generate_preview/
is_root: false
weight: 1070
---


## generate_preview {#preview_options}

Generates document pages preview.

```python
def generate_preview(self, preview_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| preview_options | `IPreviewOptions` | The preview options. |

| Raises | Description |
| :- | :- |
| `ValueError` | When `preview_options` is None. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import PreviewOptions, PreviewMode

def generate_page_previews():
    # Callback: called once per requested page; returns a writable stream
    def create_page_stream(page_number):
        return open(f"./page-{page_number}.png", "wb")

    with Merger("./input.pdf") as merger:
        preview_options = PreviewOptions(create_page_stream, PreviewMode.PNG, [1, 2])
        merger.generate_preview(preview_options)

if __name__ == "__main__":
    generate_page_previews()
```

### Aliases

These names call `generate_preview` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `generate_preview_ipreview_options` | `generate_preview_ipreview_options(preview_options)` |

### See Also
* class [`Merger`](/merger/python-net/groupdocs.merger/merger/)
