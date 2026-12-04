---
title: __init__ constructor
second_title: GroupDocs.Merger for Python via .NET API References
description: "Initializes a new instance of the PreviewOptions class."
type: docs
url: /python-net/groupdocs.merger.domain.options/previewoptions/__init__/
is_root: false
weight: 10
---


## __init__ {#create_page_stream-preview_mode}

Initializes a new instance of the [`PreviewOptions`](/merger/python-net/groupdocs.merger.domain.options/previewoptions/) class.

```python
def __init__(self, create_page_stream, preview_mode):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| create_page_stream | `CreatePageStream` | The method that instantiates a stream used to write output page data. |
| preview_mode | `PreviewMode` | The preview mode of `PreviewOptions.mode`. |

## __init__ {#create_page_stream-preview_mode-page_numbers}

Initializes a new PreviewOptions instance.

```python
def __init__(self, create_page_stream, preview_mode, page_numbers):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| create_page_stream | `CreatePageStream` | Callable that creates a writable binary stream used to write output page data. |
| preview_mode | `PreviewMode` | The preview mode. |
| page_numbers | `list[int]` | List of page numbers to render. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import PreviewOptions, PreviewMode

def generate_page_previews():
    def create_page_stream(page_number):
        return open(f"./page-{page_number}.png", "wb")

    with Merger("./input.pdf") as merger:
        preview_options = PreviewOptions(create_page_stream, PreviewMode.PNG, [1, 2])
        merger.generate_preview(preview_options)
```

## __init__ {#create_page_stream-preview_mode-start_number-end_number}

Initializes a new PreviewOptions instance.

```python
def __init__(self, create_page_stream, preview_mode, start_number, end_number):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| create_page_stream | `CreatePageStream` | The method that instantiates stream used to write output page data. |
| preview_mode | `PreviewMode` | The preview mode of `PreviewOptions.Mode`. |
| start_number | `int` | The start page number. |
| end_number | `int` | The end page number. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import PreviewOptions, PreviewMode

def create_page_stream(page_number):
    return open(f"./page-{page_number}.png", "wb")

with Merger("./input.pdf") as merger:
    preview_options = PreviewOptions(create_page_stream, PreviewMode.PNG, 1, 2)
    merger.generate_preview(preview_options)
```

## __init__ {#create_page_stream-preview_mode-start_number-end_number-mode}

Initializes a new PreviewOptions instance.

```python
def __init__(self, create_page_stream, preview_mode, start_number, end_number, mode):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| create_page_stream | `CreatePageStream` | The method that instantiates stream used to write output page data. |
| preview_mode | `PreviewMode` | The preview mode of `PreviewOptions.mode`. |
| start_number | `int` | The start page number. |
| end_number | `int` | The end page number. |
| mode | `RangeMode` | The range mode. |

## __init__ {#create_page_stream-release_page_stream-preview_mode}

Initializes a new PreviewOptions instance.

```python
def __init__(self, create_page_stream, release_page_stream, preview_mode):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| create_page_stream | `CreatePageStream` | The callable that instantiates a stream used to write output page data. |
| release_page_stream | `ReleasePageStream` | The callable that releases the stream created by `create_page_stream`. |
| preview_mode | `PreviewMode` | The preview mode of `PreviewOptions.Mode`. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import PreviewOptions, PreviewMode

def create_page_stream(page_number):
    # Return a writable binary stream for each page (file or BytesIO)
    return open(f"./page-{page_number}.png", "wb")

with Merger("./input.pdf") as merger:
    # Generate PNG previews for pages 1 and 2
    preview_options = PreviewOptions(create_page_stream, PreviewMode.PNG, [1, 2])
    merger.generate_preview(preview_options)
```

## __init__ {#create_page_stream-release_page_stream-preview_mode-page_numbers}

Initializes a new PreviewOptions instance.

```python
def __init__(self, create_page_stream, release_page_stream, preview_mode, page_numbers):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| create_page_stream | `CreatePageStream` | The method that instantiates a stream used to write output page data. |
| release_page_stream | `ReleasePageStream` | Called once a page is written, with the page number and the stream `create_page_stream` returned; a function with one parameter gets the page number only. |
| preview_mode | `PreviewMode` | The preview mode of `PreviewOptions.Mode`. |
| page_numbers | `list[int]` | Page numbers. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import PreviewOptions, PreviewMode

def create_page_stream(page_number):
    # Return a writable binary stream for the rendered page
    return open(f"./page-{page_number}.png", "wb")

def release_page_stream(stream):
    # Close the stream after the page has been written
    stream.close()

with Merger("./input.pdf") as merger:
    preview_options = PreviewOptions(
        create_page_stream,
        release_page_stream,
        PreviewMode.PNG,
        [1, 2]
    )
    merger.generate_preview(preview_options)
```

## __init__ {#create_page_stream-release_page_stream-preview_mode-start_number-end_number}

Initializes a new PreviewOptions instance.

```python
def __init__(self, create_page_stream, release_page_stream, preview_mode, start_number, end_number):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| create_page_stream | `CreatePageStream` | The method that instantiates the stream used to write output page data. |
| release_page_stream | `ReleasePageStream` | Called once a page is written, with the page number and the stream `create_page_stream` returned; a function with one parameter gets the page number only. |
| preview_mode | `PreviewMode` | The preview mode of `PreviewOptions.Mode`. |
| start_number | `int` | The start page number. |
| end_number | `int` | The end page number. |

## __init__ {#create_page_stream-release_page_stream-preview_mode-start_number-end_number-mode}

Initializes a new instance of PreviewOptions.

```python
def __init__(self, create_page_stream, release_page_stream, preview_mode, start_number, end_number, mode):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| create_page_stream | `CreatePageStream` | Callable[[int], io.RawIOBase] that creates a writable binary stream for the specified page number. |
| release_page_stream | `ReleasePageStream` | Callable[[int, io.RawIOBase], None], called once a page is written, with the page number and the stream `create_page_stream` returned; a function with one parameter gets the page number only. |
| preview_mode | `PreviewMode` | `PreviewMode` indicating the format of the generated preview (e.g., PNG, JPEG). |
| start_number | `int` | int representing the first page number to render. |
| end_number | `int` | int representing the last page number to render. |
| mode | `RangeMode` | Range mode that defines how the page range is interpreted. |

### Example

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import PreviewMode, PreviewOptions, RangeMode

def create_page_stream(page_number):
    # Return a writable binary stream for each page
    return open(f"./page-{page_number}.png", "wb")

def release_page_stream(page_number, stream):
    # The file create_page_stream returned, closed and complete
    print("page", page_number, "written to", stream.name)

with Merger("./input.pdf") as merger:
    # PNG previews of the odd pages from 1 to 5
    preview_options = PreviewOptions(create_page_stream, release_page_stream, PreviewMode.PNG,
                                     1, 5, RangeMode.ODD_PAGES)
    merger.generate_preview(preview_options)
```

### See Also
* class [`PreviewOptions`](/merger/python-net/groupdocs.merger.domain.options/previewoptions/)
