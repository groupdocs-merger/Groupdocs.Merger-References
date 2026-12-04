---
title: get_supported_file_types method
second_title: GroupDocs.Merger for Python via .NET API References
description: "Retrieves the collection of supported file types."
type: docs
url: /python-net/groupdocs.merger.domain/filetype/get_supported_file_types/
is_root: false
weight: 1040
---


## get_supported_file_types

Retrieves the collection of supported file types.

```python
def get_supported_file_types(cls):
    ...
```

**Returns:** Iterable of `FileType` objects representing each supported format.

### Example

```python
    from groupdocs.merger.domain import FileType

    def list_supported_file_types():
        supported = FileType.get_supported_file_types()
        for ft in supported:
            print(ft.file_format, ft.extension)

    if __name__ == "__main__":
        list_supported_file_types()
    ```

### See Also
* class [`FileType`](/merger/python-net/groupdocs.merger.domain/filetype/)
