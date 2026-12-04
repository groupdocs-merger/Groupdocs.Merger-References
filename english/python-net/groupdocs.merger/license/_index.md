---
title: License class
second_title: GroupDocs.Merger for Python via .NET API References
description: "Provides methods to license the component."
type: docs
url: /python-net/groupdocs.merger/license/
is_root: false
weight: 30
---


## License class

Provides methods to license the component.

Learn more.

- More about licensing: https://purchase.groupdocs.com/faqs/licensing
- More about GroupDocs.Merger licensing: https://docs.groupdocs.com/merger/python-net/getting-started/licensing-and-subscription/

The License type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/merger/python-net/groupdocs.merger/license/__init__/) |  |

### Methods
| Method | Description |
| :- | :- |
| [set_license](/merger/python-net/groupdocs.merger/license/set_license/#license_stream) | Licenses the component. |
| [set_license](/merger/python-net/groupdocs.merger/license/set_license/#license_path) | Licenses the component. |

### Example

```python
import os
from groupdocs.merger import License

def set_license_from_file():
    license_path = os.path.abspath("./GroupDocs.Merger.lic")
    if not os.path.exists(license_path):
        print(f"License file not found at: {license_path}")
        return
    license = License()
    license.set_license(license_path)

if __name__ == "__main__":
    set_license_from_file()
```

### See Also
* module [`groupdocs.merger`](/merger/python-net/groupdocs.merger/)
