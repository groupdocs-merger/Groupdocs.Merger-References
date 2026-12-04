---
title: __init__ constructor
second_title: GroupDocs.Merger for Python via .NET API References
description: "Initializes a new instance of the OleWordProcessingOptions class."
type: docs
url: /python-net/groupdocs.merger.domain.options/olewordprocessingoptions/__init__/
is_root: false
weight: 10
---


## __init__ {#object_data-image_data-extension-page_number}

Initializes a new instance of the OleWordProcessingOptions class.

```python
def __init__(self, object_data, image_data, extension, page_number):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| object_data | `list[int]` | The data of the embedded object. |
| image_data | `list[int]` | The image data of the embedded object. |
| extension | `str` | The extension of the embedded object. |
| page_number | `int` | The page number for adding embedded object. |

## __init__ {#file_path-image_data-page_number}

Initializes a new instance of the [`OleWordProcessingOptions`](/merger/python-net/groupdocs.merger.domain.options/olewordprocessingoptions/) class.

```python
def __init__(self, file_path, image_data, page_number):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | The file path of the embedded object. |
| image_data | `list[int]` | The image data of the embedded object. |
| page_number | `int` | The page number for adding embedded object. |

## __init__ {#file_path-page_number}

Initializes a new OleWordProcessingOptions instance.

The image of the embedded object is rendered here, before any [`Merger`](/merger/python-net/groupdocs.merger/merger/) exists, so no external resource it references is loaded, whatever the [`LoadOptions`](/merger/python-net/groupdocs.merger.domain.options/loadoptions/) of the target document allow. To show such resources, render the image yourself and use the constructor that takes the image data.

```python
def __init__(self, file_path, page_number):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | The file path of the embedded object. |
| page_number | `int` | The page number for adding embedded object. |

### See Also
* class [`OleWordProcessingOptions`](/merger/python-net/groupdocs.merger.domain.options/olewordprocessingoptions/)
