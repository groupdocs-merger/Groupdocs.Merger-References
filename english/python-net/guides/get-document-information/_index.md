---
title: Get Document Information
linkTitle: "Get Document Information"
second_title: GroupDocs.Merger for Python via .NET API References
description: "Retrieve the file type, page count, file size, and per-page dimensions of any supported document using get_document_info() with GroupDocs.Merger for Python via .NET."
type: docs
url: /python-net/guides/get-document-information/
is_root: false
weight: 120
---


[**GroupDocs.Merger for Python via .NET**](https://products.groupdocs.com/merger/python-net) lets you retrieve metadata about any supported document without performing any merge or split operation. The `get_document_info()` method returns an [`IDocumentInfo`](/merger/python-net/groupdocs.merger.domain.result/idocumentinfo/) object that exposes:

- **`info.type`** — a [`FileType`](/merger/python-net/groupdocs.merger.domain/filetype/) object describing the format (`.file_format` for the human-readable name, `.extension` for the file extension).
- **`info.page_count`** — total number of pages.
- **`info.size`** — file size in bytes.
- **`info.pages`** — a list of [`IPageInfo`](/merger/python-net/groupdocs.merger.domain.result/ipageinfo/) objects; each exposes `.number`, `.width`, `.height`, and `.visible`.

## Steps to get document information

1. Instantiate the [`Merger`](/merger/python-net/groupdocs.merger/merger/) class with the path to the document.
2. Call `merger.get_document_info()` to obtain the [`IDocumentInfo`](/merger/python-net/groupdocs.merger.domain.result/idocumentinfo/) object.
3. Read the desired properties from the returned object.

{{< tabs "get-document-information-example" >}}
{{< tab "read_document_info.py" >}}
```python
from groupdocs.merger import Merger

def read_document_info():
    # Load the document whose information should be retrieved
    with Merger("./input.pdf") as merger:
        # Obtain the document information object
        info = merger.get_document_info()
        # Print file type details
        print("Type:", info.type.file_format)
        # Print overall document statistics
        print("Pages:", info.page_count, "Size:", info.size, "bytes")
        # Iterate over individual page metadata
        for page in info.pages:
            print(f"  page {page.number}: {page.width}x{page.height}")

if __name__ == "__main__":
    read_document_info()
```
{{< /tab >}}
{{< tab "input.pdf" >}}

`input.pdf` is a sample file used in this example. Click [here](https://docs.groupdocs.com/merger/python-net/_sample_files/developer-guide/get-document-information/input.pdf) to download it.

{{< /tab >}}
{{< tab "read-document-info.txt" >}}  
```text
Type: Portable Document Format File
Pages: 6 Size: 325880 bytes
  page 1: 595x842
  page 2: 595x842
  page 3: 842x595
  page 4: 595x842
  page 5: 595x842
  page 6: 595x842
```
[Download full output](https://docs.groupdocs.com/merger/python-net/_output_files/developer-guide/get-document-information/read_document_info/read-document-info.txt)
{{< /tab >}}
{{< /tabs >}}

### Explanation

- **Load Document**: The [`Merger`](/merger/python-net/groupdocs.merger/merger/) context manager opens the document at the given path.
- **Retrieve Info**: `merger.get_document_info()` reads the document metadata and returns an [`IDocumentInfo`](/merger/python-net/groupdocs.merger.domain.result/idocumentinfo/) instance.
- **File Type**: `info.type.file_format` returns a descriptive string such as `"Portable Document Format File"`. Use `info.type.extension` to get the dot-prefixed extension (e.g. `".pdf"`).
- **Page Count and Size**: `info.page_count` gives the total page count; `info.size` gives the file size in bytes.
- **Page Details**: Iterating `info.pages` provides per-page [`IPageInfo`](/merger/python-net/groupdocs.merger.domain.result/ipageinfo/) objects. Each exposes `.number` (1-based), `.width`, and `.height` (in document units), and `.visible` (whether the page is visible).

Use `info.type`, not `info.type_`. The underscore form is a stale alias that no longer exists in the current API.

Refer to the [GroupDocs.Merger API Reference](https://reference.groupdocs.com/merger/python-net/) for full details on [`IDocumentInfo`](/merger/python-net/groupdocs.merger.domain.result/idocumentinfo/) and [`IPageInfo`](/merger/python-net/groupdocs.merger.domain.result/ipageinfo/).

## See also

- [Get supported file types](/merger/python-net/guides/get-supported-file-types/)
- [Generate page previews](/merger/python-net/guides/page-preview/)
- [Load password-protected documents](https://docs.groupdocs.com/merger/python-net/developer-guide/loading-documents/load-password-protected/)
