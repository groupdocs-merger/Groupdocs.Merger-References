---
title: PreviewOptions class
second_title: GroupDocs.Merger for Python via .NET API References
description: "Represents document preview options."
type: docs
url: /python-net/groupdocs.merger.domain.options/previewoptions/
is_root: false
weight: 550
---


## PreviewOptions class

Represents document preview options.

When no page numbers are given, the operation applies to every page of the document.

The PreviewOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/previewoptions/__init__/#create_page_stream-preview_mode) | Initializes a new instance of the [`PreviewOptions`](/merger/python-net/groupdocs.merger.domain.options/previewoptions/) class. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/previewoptions/__init__/#create_page_stream-preview_mode-page_numbers) | Initializes a new PreviewOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/previewoptions/__init__/#create_page_stream-preview_mode-start_number-end_number) | Initializes a new PreviewOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/previewoptions/__init__/#create_page_stream-preview_mode-start_number-end_number-mode) | Initializes a new PreviewOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/previewoptions/__init__/#create_page_stream-release_page_stream-preview_mode) | Initializes a new PreviewOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/previewoptions/__init__/#create_page_stream-release_page_stream-preview_mode-page_numbers) | Initializes a new PreviewOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/previewoptions/__init__/#create_page_stream-release_page_stream-preview_mode-start_number-end_number) | Initializes a new PreviewOptions instance. |
| [__init__](/merger/python-net/groupdocs.merger.domain.options/previewoptions/__init__/#create_page_stream-release_page_stream-preview_mode-start_number-end_number-mode) | Initializes a new instance of PreviewOptions. |

### Methods
| Method | Description |
| :- | :- |
| [get_path_by_page_number](/merger/python-net/groupdocs.merger.domain.options/previewoptions/get_path_by_page_number/#page_number-extension) | Gets the full file path of the previewed document for a given page number and file extension. |
| [validate](/merger/python-net/groupdocs.merger.domain.options/previewoptions/validate/#file_type) | Validates the preview options. |

### Properties
| Property | Description |
| :- | :- |
| [create_stream](/merger/python-net/groupdocs.merger.domain.options/previewoptions/create_stream/) | The delegate that defines a method to create an output page preview stream. |
| [height](/merger/python-net/groupdocs.merger.domain.options/previewoptions/height/) | The preview height. |
| [mode](/merger/python-net/groupdocs.merger.domain.options/previewoptions/mode/) | The mode for preview. |
| [pages](/merger/python-net/groupdocs.merger.domain.options/previewoptions/pages/) | The page numbers for the preview operation. |
| [release_stream](/merger/python-net/groupdocs.merger.domain.options/previewoptions/release_stream/) | The delegate that defines a method to release the output page preview stream. |
| [resolution](/merger/python-net/groupdocs.merger.domain.options/previewoptions/resolution/) | The image resolution. |
| [width](/merger/python-net/groupdocs.merger.domain.options/previewoptions/width/) | The preview width. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import PreviewOptions, PreviewMode

def generate_page_previews():
    # Callback: called once per requested page; returns a writable binary stream
    def create_page_stream(page_number):
        return open(f"./page-{page_number}.png", "wb")

    with Merger("./input.pdf") as merger:
        preview_options = PreviewOptions(create_page_stream, PreviewMode.PNG, [1, 2])
        merger.generate_preview(preview_options)

if __name__ == "__main__":
    generate_page_previews()
```

### Guides
Task guides that use `PreviewOptions`:

* [Generate Page Previews](/merger/python-net/guides/page-preview/)

### See Also
* module [`groupdocs.merger.domain.options`](/merger/python-net/groupdocs.merger.domain.options/)
