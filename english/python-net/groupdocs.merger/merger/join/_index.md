---
title: join method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Joins the documents into one single document."
type: docs
url: /python-net/groupdocs.merger/merger/join/
is_root: false
weight: 1110
---


## join {#document}

Joins the documents into one single document.

```python
def join(self, document):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` | Joined document. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `document` is None. |

### Example

```python
from groupdocs.merger import Merger

with Merger("./base.pdf") as merger:
    merger.join("./additional.pdf")
    merger.save("./merged.pdf")
```

## join {#document-join_options}

Joins the documents into a single document.

```python
def join(self, document, join_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` | Path to the document to be joined. |
| join_options | `IJoinOptions` | The join options. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `join_options` is None. |

## join {#document-join_options}

Joins the documents into one single document.

```python
def join(self, document, join_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` | Path to the document to be joined. |
| join_options | `IPageJoinOptions` | The join options. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `join_options` is None. |

## join {#document-join_options}

Joins the documents into one single document.

```python
def join(self, document, join_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` | The path to the document to be joined. |
| join_options | `IImageJoinOptions` | The image join options. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `join_options` is None. |

## join {#file_path}

Joins the documents into a single document.

```python
def join(self, file_path):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | File path of the joined document. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `file_path` is None or empty. |

### Example

```python
    from groupdocs.merger import Merger

    with Merger("./base.pdf") as merger:
        merger.join("./additional.pdf")
        merger.save("./merged.pdf")
    ```

## join {#file_path-join_options}

Joins the documents into one single document.

```python
def join(self, file_path, join_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | File path of the joined document. |
| join_options | `IJoinOptions` | The join options. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `join_options` is None. |

## join {#file_path-join_options}

Joins the documents into one single document.

```python
def join(self, file_path, join_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | File path of the joined document. |
| join_options | `IPageJoinOptions` | The join options. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `join_options` is None. |

## join {#file_path-join_options}

Joins the documents into one single document.

```python
def join(self, file_path, join_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | File path of the joined document. |
| join_options | `IImageJoinOptions` | The image join options. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `join_options` is None. |

### Aliases

These names call `join` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `join_stream` | `join_stream(document, join_options)`<br>`join_stream(document, join_options)`<br>`join_stream(document, join_options)`<br>`join_stream(document)` |
| `join_streams` | `join_streams(document, join_options)`<br>`join_streams(document, join_options)`<br>`join_streams(document, join_options)`<br>`join_streams(document)` |
| `join_file` | `join_file(file_path, join_options)`<br>`join_file(file_path, join_options)`<br>`join_file(file_path, join_options)`<br>`join_file(file_path)` |
| `join_string` | `join_string(file_path, join_options)`<br>`join_string(file_path, join_options)`<br>`join_string(file_path, join_options)`<br>`join_string(file_path)` |

### See Also
* class [`Merger`](/merger/python-net/groupdocs.merger/merger/)
