---
title: __init__ constructor
second_title: GroupDocs.Merger for Python via .NET API References
description: "Initializes a new instance of Merger."
type: docs
url: /python-net/groupdocs.merger/merger/__init__/
is_root: false
weight: 10
---


## __init__ {#document}

Initializes a new instance of [`Merger`](/merger/python-net/groupdocs.merger/merger/).

```python
def __init__(self, document):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` | The readable stream. |

| Raises | Description |
| :- | :- |
| `ValueError` | When `document` is None. |

### Example

```python
from groupdocs.merger import Merger

def merge_pdf_documents():
    # Load the first PDF as the merge base
    with Merger("./input.pdf") as merger:
        # Append the second PDF
        merger.join("./input2.pdf")
        # Save the merged PDF
        merger.save("./output.pdf")
```

## __init__ {#document-load_options}

Initializes a new instance of [`Merger`](/merger/python-net/groupdocs.merger/merger/).

```python
def __init__(self, document, load_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` | The readable stream. |
| load_options | `ILoadOptions` | The document load options. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `load_options` is None. |

## __init__ {#document-settings}

Initializes a new instance of [`Merger`](/merger/python-net/groupdocs.merger/merger/).

```python
def __init__(self, document, settings):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` | The readable stream. |
| settings | `MergerSettings` | The Merger settings. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `settings` is None. |

## __init__ {#document-load_options-settings}

Initializes a new instance of the Merger class.

```python
def __init__(self, document, load_options, settings):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` | The readable stream. |
| load_options | `ILoadOptions` | The document load options. |
| settings | `MergerSettings` | The Merger settings. |

| Raises | Description |
| :- | :- |
| `ValueError` | Thrown when `settings` is None. |

## __init__ {#get_file_stream}

Initializes a new instance of [`Merger`](/merger/python-net/groupdocs.merger/merger/).

```python
def __init__(self, get_file_stream):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| get_file_stream | `Func[io.RawIOBase]` | The method that returns a readable stream. |

| Raises | Description |
| :- | :- |
| `ValueError` | When `get_file_stream` is None. |

## __init__ {#get_file_stream-load_options}

Initializes a new instance of [`Merger`](/merger/python-net/groupdocs.merger/merger/).

```python
def __init__(self, get_file_stream, load_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| get_file_stream | `Func[io.RawIOBase]` | The method that returns a readable stream. |
| load_options | `ILoadOptions` | The document load options. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `load_options` is None. |

## __init__ {#get_file_stream-settings}

Initializes a new Merger instance.

```python
def __init__(self, get_file_stream, settings):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| get_file_stream | `Func[io.RawIOBase]` | The method that returns a readable stream. |
| settings | `MergerSettings` | The Merger settings. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `settings` is None. |

## __init__ {#get_file_stream-load_options-settings}

Initializes a new instance of [`Merger`](/merger/python-net/groupdocs.merger/merger/).

```python
def __init__(self, get_file_stream, load_options, settings):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| get_file_stream | `Func[io.RawIOBase]` | The method that returns a readable `io.RawIOBase` stream. |
| load_options | `ILoadOptions` | The document load options. |
| settings | `MergerSettings` | The Merger settings. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `settings` is None. |

## __init__ {#file_path}

Initializes a new [`Merger`](/merger/python-net/groupdocs.merger/merger/) instance.

```python
def __init__(self, file_path):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | The file path. |

| Raises | Description |
| :- | :- |
| `ValueError` | Raised when `file_path` is None or empty. |

### Example

```python
from groupdocs.merger import Merger

with Merger("./input.pdf") as merger:
    merger.join("./input2.pdf")
    merger.save("./output.pdf")
```

## __init__ {#file_path-load_options}

Initializes a new instance of [`Merger`](/merger/python-net/groupdocs.merger/merger/).

```python
def __init__(self, file_path, load_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | The file path. |
| load_options | `ILoadOptions` | The document load options. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `load_options` is None. |

## __init__ {#file_path-settings}

Initializes a new Merger instance.

```python
def __init__(self, file_path, settings):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | The file path. |
| settings | `MergerSettings` | The Merger settings. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `settings` is None. |

## __init__ {#file_path-load_options-settings}

Initializes a new [`Merger`](/merger/python-net/groupdocs.merger/merger/) instance.

```python
def __init__(self, file_path, load_options, settings):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | The file path. |
| load_options | `ILoadOptions` | The document load options. |
| settings | `MergerSettings` | The Merger settings. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `settings` is None. |

### See Also
* class [`Merger`](/merger/python-net/groupdocs.merger/merger/)
