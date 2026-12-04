---
title: set_metered_key method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Activates product with Metered keys."
type: docs
url: /python-net/groupdocs.merger/metered/set_metered_key/
is_root: false
weight: 1030
---


## set_metered_key {#public_key-private_key}

Activates product with Metered keys.

```python
def set_metered_key(self, public_key, private_key):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| public_key | `str` | The public key. |
| private_key | `str` | The private key. |

### Example

```python
from groupdocs.merger import Metered

public_key = "Public Key"
private_key = "Private Key"

metered = Metered()
metered.set_metered_key(public_key, private_key)
```

### Aliases

These names call `set_metered_key` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `set_metered_key_file` | `set_metered_key_file(public_key, private_key)` |
| `set_metered_key_string` | `set_metered_key_string(public_key, private_key)` |

### See Also
* class [`Metered`](/merger/python-net/groupdocs.merger/metered/)
