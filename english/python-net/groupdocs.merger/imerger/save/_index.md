---
title: save method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Saves the result document to the stream document."
type: docs
url: /python-net/groupdocs.merger/imerger/save/
is_root: false
weight: 1100
---


## save {#document-save_options}

Saves the result document to the stream `document`.

```python
def save(self, document, save_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` |  |
| save_options | `ISaveOptions` |  |

## save {#file_path-save_options}

Saves the result document file to `file_path`.

```python
def save(self, file_path, save_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` |  |
| save_options | `ISaveOptions` |  |

## save {#file_path-use_default_directory-save_options}

Saves the result document file to `file_path`.

```python
def save(self, file_path, use_default_directory, save_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` |  |
| use_default_directory | `bool` |  |
| save_options | `ISaveOptions` |  |

### Aliases

These names call `save` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `save_file` | `save_file(file_path, use_default_directory, save_options)`<br>`save_file(file_path, save_options)` |
| `save_string` | `save_string(file_path, use_default_directory, save_options)`<br>`save_string(file_path, save_options)` |
| `save_stream` | `save_stream(document, save_options)` |
| `save_streams` | `save_streams(document, save_options)` |

### See Also
* class [`IMerger`](/merger/python-net/groupdocs.merger/imerger/)
