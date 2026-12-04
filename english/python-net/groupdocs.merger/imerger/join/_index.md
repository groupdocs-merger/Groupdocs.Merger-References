---
title: join method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Joins the documents into one single document."
type: docs
url: /python-net/groupdocs.merger/imerger/join/
is_root: false
weight: 1050
---


## join {#document}

Joins the documents into one single document.

```python
def join(self, document):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` |  |

### Example

```python
from groupdocs.merger import Merger

with Merger("./input.pdf") as merger:
    merger.join("./input2.pdf")
    merger.save("./output.pdf")
```

## join {#document-join_options}

Joins the documents into one single document.

```python
def join(self, document, join_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` |  |
| join_options | `IJoinOptions` |  |

## join {#document-join_options}

Joins the documents into one single document.

```python
def join(self, document, join_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` |  |
| join_options | `IPageJoinOptions` |  |

## join {#document-join_options}

Joins the documents into one single document.

```python
def join(self, document, join_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` |  |
| join_options | `IImageJoinOptions` |  |

## join {#file_path}

Joins the documents into one single document.

```python
def join(self, file_path):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` |  |

### Example

```python
from groupdocs.merger import Merger

with Merger("./input.pdf") as merger:
    merger.join("./input2.pdf")
    merger.save("./output.pdf")
```

## join {#file_path-join_options}

Joins the documents into one single document.

```python
def join(self, file_path, join_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` |  |
| join_options | `IImageJoinOptions` |  |

## join {#file_path-join_options}

Joins the documents into one single document.

```python
def join(self, file_path, join_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` |  |
| join_options | `IJoinOptions` |  |

## join {#file_path-join_options}

Joins the documents into a single document.

```python
def join(self, file_path, join_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` |  |
| join_options | `IPageJoinOptions` |  |

### Aliases

These names call `join` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `join_stream` | `join_stream(document, join_options)`<br>`join_stream(document, join_options)`<br>`join_stream(document, join_options)`<br>`join_stream(document)` |
| `join_streams` | `join_streams(document, join_options)`<br>`join_streams(document, join_options)`<br>`join_streams(document, join_options)`<br>`join_streams(document)` |
| `join_file` | `join_file(file_path, join_options)`<br>`join_file(file_path, join_options)`<br>`join_file(file_path, join_options)`<br>`join_file(file_path)` |
| `join_string` | `join_string(file_path, join_options)`<br>`join_string(file_path, join_options)`<br>`join_string(file_path, join_options)`<br>`join_string(file_path)` |

### See Also
* class [`IMerger`](/merger/python-net/groupdocs.merger/imerger/)
