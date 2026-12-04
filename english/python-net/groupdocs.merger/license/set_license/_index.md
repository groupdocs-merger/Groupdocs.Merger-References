---
title: set_license method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Licenses the component."
type: docs
url: /python-net/groupdocs.merger/license/set_license/
is_root: false
weight: 1010
---


## set_license {#license_stream}

Licenses the component.

```python
def set_license(self, license_stream):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| license_stream | `io.RawIOBase` | The license stream. |

### Example

```python
import os
from groupdocs.merger import License

def set_license_from_file():
    license_path = os.path.abspath("./GroupDocs.Merger.lic")
    if not os.path.exists(license_path):
        print(f"License file not found at: {license_path}")
        return

    lic = License()
    lic.set_license(license_path)

if __name__ == "__main__":
    set_license_from_file()
```

## set_license {#license_path}

Licenses the component.

```python
def set_license(self, license_path):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| license_path | `str` | The license path. |

### Example

```python
import os
from groupdocs.merger import License

license_path = os.path.abspath("./GroupDocs.Merger.lic")
if os.path.exists(license_path):
    lic = License()
    lic.set_license(license_path)
```

### Aliases

These names call `set_license` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `set_license_stream` | `set_license_stream(license_stream)` |
| `set_license_streams` | `set_license_streams(license_stream)` |
| `set_license_file` | `set_license_file(license_path)` |
| `set_license_string` | `set_license_string(license_path)` |

### See Also
* class [`License`](/merger/python-net/groupdocs.merger/license/)
