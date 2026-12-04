---
title: __init__ constructor
second_title: GroupDocs.Merger for Python via .NET API References
description: "Initializes a new LoadOptions instance."
type: docs
url: /python-net/groupdocs.merger.domain.options/loadoptions/__init__/
is_root: false
weight: 10
---


## __init__ {#file_type}

Initializes a new LoadOptions instance.

```python
def __init__(self, file_type):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_type | `FileType` | The type of the file to load. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `file_type` is None. |

### Example

```python
from groupdocs.merger.domain.options import LoadOptions

# Supply the password for a protected document
load_options = LoadOptions(password="p@ss")
```

## __init__ {#password}

Initializes a new LoadOptions instance.

```python
def __init__(self, password):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| password | `str` | The password for opening a password‑protected file. |

### Example

```python
from groupdocs.merger.domain.options import LoadOptions

# Provide the password to open a protected document
load_options = LoadOptions(password="p@ss")
```

## __init__ {#password-encoding}

Initializes a new LoadOptions instance.

```python
def __init__(self, password, encoding):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| password | `str` | The password for opening password‑protected file. |
| encoding | `System.Text.Encoding` | The encoding used when opening text‑based files such as `FileType.csv` or `FileType.txt`. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `encoding` is None. |

## __init__ {#file_type-password}

Initializes a new LoadOptions instance.

```python
def __init__(self, file_type, password):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_type | `FileType` | The type of the file to load. |
| password | `str` | The password for opening password-protected file. |

| Raises | Description |
| :- | :- |
| `ValueError` | When `file_type` is None. |

## __init__ {#file_type-password-encoding}

Initializes a new LoadOptions instance.

```python
def __init__(self, file_type, password, encoding):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_type | `FileType` | The type of the file to load. |
| password | `str` | The password for opening password‑protected file. |
| encoding | `System.Text.Encoding` | The encoding used when opening text‑based files such as `FileType.csv` or `FileType.txt`. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `encoding` is None. |

## __init__ {#extension-file_type-password-encoding}

Initializes a new LoadOptions instance.

```python
def __init__(self, extension, file_type, password, encoding):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| extension | `str` | The extension of the file to load. |
| file_type | `FileType` | The type of the file to load. |
| password | `str` | The password for opening a password‑protected file. |
| encoding | `System.Text.Encoding` | The encoding used when opening text‑based files such as `FileType.csv` or `FileType.txt`. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `encoding` is None. |

## __init__ {#ini_file_type-file_type-password-encoding}

Initializes a new LoadOptions instance.

```python
def __init__(self, ini_file_type, file_type, password, encoding):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| ini_file_type | `FileType` | The type of the file to init. |
| file_type | `FileType` | The type of the file to load. |
| password | `str` | The password for opening a password‑protected file. |
| encoding | `System.Text.Encoding` | The encoding used when opening text‑based files such as `FileType.csv` or `FileType.txt`. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `encoding` is None. |

## __init__ {#ini_file_type-file_type-password}

Initializes a new LoadOptions instance.

```python
def __init__(self, ini_file_type, file_type, password):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| ini_file_type | `FileType` | The type of the file to init. |
| file_type | `FileType` | The type of the file to load. |
| password | `str` | The password for opening password‑protected file. |

| Raises | Description |
| :- | :- |
| `ValueError` | When `file_type` is None. |

## __init__ {#ini_file_type-file_type}

Initializes a new LoadOptions instance.

```python
def __init__(self, ini_file_type, file_type):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| ini_file_type | `FileType` | The type of the file to init. |
| file_type | `FileType` | The type of the file to load. |

| Raises | Description |
| :- | :- |
| `ValueError` | When `file_type` is None. |

### See Also
* class [`LoadOptions`](/merger/python-net/groupdocs.merger.domain.options/loadoptions/)
