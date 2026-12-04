---
title: trace method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Writes a trace log message providing generally useful information about application flow."
type: docs
url: /python-net/groupdocs.merger.logging/ilogger/trace/
is_root: false
weight: 1020
---


## trace {#message}

Writes a trace log message providing generally useful information about application flow.

```python
def trace(self, message):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| message | `str` | The trace message. |

| Raises | Description |
| :- | :- |
| `ValueError` | Raised when `message` is None. |

### Aliases

These names call `trace` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `trace_file` | `trace_file(message)` |
| `trace_string` | `trace_string(message)` |

### See Also
* class [`ILogger`](/merger/python-net/groupdocs.merger.logging/ilogger/)
