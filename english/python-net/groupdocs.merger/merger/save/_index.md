---
title: save method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Saves the result document to the stream document."
type: docs
url: /python-net/groupdocs.merger/merger/save/
is_root: false
weight: 1160
---


## save {#document-save_options}

Saves the result document to the stream `document`.

```python
def save(self, document, save_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` | The document stream. |
| save_options | `ISaveOptions` | The options for saving. |

| Raises | Description |
| :- | :- |
| `ValueError` | Thrown when `document` is None. |

### Example

```python
import io

from groupdocs.merger import Merger
from groupdocs.merger.domain.options import PdfSaveOptions

with Merger("./input.pdf") as merger:
    merger.join("./input2.pdf")
    output = io.BytesIO()
    merger.save(output, PdfSaveOptions())
# output.getvalue() holds the joined PDF
```

## save {#file_path-save_options}

Saves the result document file to the specified path.

```python
def save(self, file_path, save_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | The file name or full file path. |
| save_options | `ISaveOptions` | The options for saving. |

| Raises | Description |
| :- | :- |
| `ValueError` | When `file_path` is None or empty. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import PdfSaveOptions

options = PdfSaveOptions()
options.accesibility_settings.enable_auto_tagging = True  # a tagged PDF, for screen readers

with Merger("./input.pdf") as merger:
    merger.join("./input2.pdf")
    merger.save("./output.pdf", options)
```

## save {#file_path-use_default_directory-save_options}

Saves the result document file to the specified path.

```python
def save(self, file_path, use_default_directory, save_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | The file path or name in case of default directory usage. |
| use_default_directory | `bool` | Use the default directory from settings. |
| save_options | `ISaveOptions` | The options for saving. |

| Raises | Description |
| :- | :- |
| `ValueError` | Raised when `file_path` is None or empty. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import PdfSaveOptions

with Merger("./input.pdf") as merger:
    merger.join("./input2.pdf")
    # False: the path is used as given, not inside the default directory
    merger.save("./output.pdf", False, PdfSaveOptions())
```

### Aliases

These names call `save` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `save_file` | `save_file(file_path, use_default_directory, save_options)`<br>`save_file(file_path, save_options)` |
| `save_string` | `save_string(file_path, use_default_directory, save_options)`<br>`save_string(file_path, save_options)` |
| `save_stream` | `save_stream(document, save_options)` |
| `save_streams` | `save_streams(document, save_options)` |

### See Also
* class [`Merger`](/merger/python-net/groupdocs.merger/merger/)
