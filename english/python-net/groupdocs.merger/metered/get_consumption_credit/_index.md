---
title: get_consumption_credit method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Retrieves the amount of used credits."
type: docs
url: /python-net/groupdocs.merger/metered/get_consumption_credit/
is_root: false
weight: 1010
---


## get_consumption_credit

Retrieves the amount of used credits.

```python
def get_consumption_credit(cls):
    ...
```

**Returns:** float: The number of credits used.

### Example

```python
    from groupdocs.merger import Metered

    # Set your public and private keys
    public_key = "your_public_key"
    private_key = "your_private_key"

    metered = Metered()
    metered.set_metered_key(public_key, private_key)

    credits = metered.get_consumption_credit()
    print("Credits used:", credits)
    ```

### See Also
* class [`Metered`](/merger/python-net/groupdocs.merger/metered/)
