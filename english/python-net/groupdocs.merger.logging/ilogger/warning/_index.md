---
title: warning method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Writes a warning log message providing information about unexpected and recoverable events in the application flow."
type: docs
url: /python-net/groupdocs.merger.logging/ilogger/warning/
is_root: false
weight: 1030
---


## warning {#message}

Writes a warning log message providing information about unexpected and recoverable events in the application flow.

```python
def warning(self, message):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| message | `str` | The warning message. |

| Raises | Description |
| :- | :- |
| `ValueError` | If `message` is None. |

### Aliases

These names call `warning` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `warning_file` | `warning_file(message)` |
| `warning_string` | `warning_string(message)` |

### See Also
* class [`ILogger`](/merger/python-net/groupdocs.merger.logging/ilogger/)
