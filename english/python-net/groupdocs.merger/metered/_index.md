---
title: Metered class
second_title: GroupDocs.Merger for Python via .NET API References
description: "Provides methods for applying Metered license."
type: docs
url: /python-net/groupdocs.merger/metered/
is_root: false
weight: 60
---


## Metered class

Provides methods for applying Metered license.

Learn more

- More about Metered licensing: https://purchase.groupdocs.com/faqs/licensing/metered
- More about GroupDocs.Merger licensing: https://docs.groupdocs.com/merger/python-net/getting-started/licensing-and-subscription/

The Metered type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/merger/python-net/groupdocs.merger/metered/__init__/) |  |

### Methods
| Method | Description |
| :- | :- |
| [get_consumption_credit](/merger/python-net/groupdocs.merger/metered/get_consumption_credit/) | Retrieves the amount of used credits. |
| [get_consumption_quantity](/merger/python-net/groupdocs.merger/metered/get_consumption_quantity/) | Retrieves the amount of megabytes processed. |
| [set_metered_key](/merger/python-net/groupdocs.merger/metered/set_metered_key/#public_key-private_key) | Activates product with Metered keys. |

### Example

```python
from groupdocs.merger import Metered

def set_metered_license():
    public_key = "******"
    private_key = "******"

    if not public_key or public_key == "******" or not private_key or private_key == "******":
        print("Please set your public and private keys")
        return

    metered = Metered()
    metered.set_metered_key(public_key, private_key)

    quantity = metered.get_consumption_quantity()
    print("Quantity consumed:", quantity)

    credits_used = metered.get_consumption_credit()
    print("Credits used:", credits_used)

if __name__ == "__main__":
    set_metered_license()
```

### See Also
* module [`groupdocs.merger`](/merger/python-net/groupdocs.merger/)
