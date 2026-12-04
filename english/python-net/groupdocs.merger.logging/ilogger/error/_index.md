---
title: error method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Writes an error log message."
type: docs
url: /python-net/groupdocs.merger.logging/ilogger/error/
is_root: false
weight: 1010
---


## error {#message-exception}

Writes an error log message.

```python
def error(self, message, exception):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| message | `str` | The error message. |
| exception | `Exception` | The exception. |

| Raises | Description |
| :- | :- |
| `ValueError` | Thrown when `exception` is None. |

### Aliases

These names call `error` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `error_file` | `error_file(message, exception)` |
| `error_string` | `error_string(message, exception)` |

### See Also
* class [`ILogger`](/merger/python-net/groupdocs.merger.logging/ilogger/)
