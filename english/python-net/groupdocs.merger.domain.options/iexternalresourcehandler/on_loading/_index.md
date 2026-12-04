---
title: on_loading method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Called before an external resource is loaded."
type: docs
url: /python-net/groupdocs.merger.domain.options/iexternalresourcehandler/on_loading/
is_root: false
weight: 1010
---


## on_loading {#args}

Called before an external resource is loaded.

May be called concurrently from worker threads of the document engines.

Also called for resources carried inside the document (`data:`, `cid:`); skipping them removes them from the output.

If the handler throws, the resource is skipped.

```python
def on_loading(self, args):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| args | `ExternalResourceLoadingArgs` | The resource being loaded. |

### Aliases

These names call `on_loading` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `on_loading_external_resource_loading_args` | `on_loading_external_resource_loading_args(args)` |

### See Also
* class [`IExternalResourceHandler`](/merger/python-net/groupdocs.merger.domain.options/iexternalresourcehandler/)
