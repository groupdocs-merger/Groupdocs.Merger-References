---
title: get_consumption_quantity method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Retrieves the amount of megabytes processed."
type: docs
url: /python-net/groupdocs.merger/metered/get_consumption_quantity/
is_root: false
weight: 1020
---


## get_consumption_quantity

Retrieves the amount of megabytes processed.

The method returns the total data volume, in MB, that has been processed under the current metered license.

```python
def get_consumption_quantity(cls):
    ...
```

**Returns:** float: The number of megabytes processed.

### Example

```python
from groupdocs.merger import Metered

# Set your public and private keys
public_key = "YOUR_PUBLIC_KEY"
private_key = "YOUR_PRIVATE_KEY"

metered = Metered()
metered.set_metered_key(public_key, private_key)

quantity = metered.get_consumption_quantity()
print("Quantity consumed:", quantity)
```

### See Also
* class [`Metered`](/merger/python-net/groupdocs.merger/metered/)
