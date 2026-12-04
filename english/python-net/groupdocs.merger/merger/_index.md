---
title: Merger class
second_title: GroupDocs.Merger for Python via .NET API References
description: "Represents the main class that controls the document merging process."
type: docs
url: /python-net/groupdocs.merger/merger/
is_root: false
weight: 40
---


## Merger class

Represents the main class that controls the document merging process.

The Merger type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/merger/python-net/groupdocs.merger/merger/__init__/#document) | Initializes a new instance of [`Merger`](/merger/python-net/groupdocs.merger/merger/). |
| [__init__](/merger/python-net/groupdocs.merger/merger/__init__/#document-load_options) | Initializes a new instance of [`Merger`](/merger/python-net/groupdocs.merger/merger/). |
| [__init__](/merger/python-net/groupdocs.merger/merger/__init__/#document-settings) | Initializes a new instance of [`Merger`](/merger/python-net/groupdocs.merger/merger/). |
| [__init__](/merger/python-net/groupdocs.merger/merger/__init__/#document-load_options-settings) | Initializes a new instance of the Merger class. |
| [__init__](/merger/python-net/groupdocs.merger/merger/__init__/#get_file_stream) | Initializes a new instance of [`Merger`](/merger/python-net/groupdocs.merger/merger/). |
| [__init__](/merger/python-net/groupdocs.merger/merger/__init__/#get_file_stream-load_options) | Initializes a new instance of [`Merger`](/merger/python-net/groupdocs.merger/merger/). |
| [__init__](/merger/python-net/groupdocs.merger/merger/__init__/#get_file_stream-settings) | Initializes a new Merger instance. |
| [__init__](/merger/python-net/groupdocs.merger/merger/__init__/#get_file_stream-load_options-settings) | Initializes a new instance of [`Merger`](/merger/python-net/groupdocs.merger/merger/). |
| [__init__](/merger/python-net/groupdocs.merger/merger/__init__/#file_path) | Initializes a new [`Merger`](/merger/python-net/groupdocs.merger/merger/) instance. |
| [__init__](/merger/python-net/groupdocs.merger/merger/__init__/#file_path-load_options) | Initializes a new instance of [`Merger`](/merger/python-net/groupdocs.merger/merger/). |
| [__init__](/merger/python-net/groupdocs.merger/merger/__init__/#file_path-settings) | Initializes a new Merger instance. |
| [__init__](/merger/python-net/groupdocs.merger/merger/__init__/#file_path-load_options-settings) | Initializes a new [`Merger`](/merger/python-net/groupdocs.merger/merger/) instance. |

### Methods
| Method | Description |
| :- | :- |
| [add_password](/merger/python-net/groupdocs.merger/merger/add_password/#add_password_options) | Protects document with password. |
| [apply_page_builder](/merger/python-net/groupdocs.merger/merger/apply_page_builder/#page_builder) | Applies page builder changes. |
| [change_orientation](/merger/python-net/groupdocs.merger/merger/change_orientation/#orientation_options) | Applies a new orientation mode for the specified pages. |
| [create_page_builder](/merger/python-net/groupdocs.merger/merger/create_page_builder/#page_builder_options) | Creates a new page builder with predefined document collection. |
| [dispose](/merger/python-net/groupdocs.merger/merger/dispose/) | Disposes resources. |
| [extract_pages](/merger/python-net/groupdocs.merger/merger/extract_pages/#extract_options) | Creates a new document containing selected pages from the source document. |
| [generate_preview](/merger/python-net/groupdocs.merger/merger/generate_preview/#preview_options) | Generates document pages preview. |
| [get_document_info](/merger/python-net/groupdocs.merger/merger/get_document_info/) | Retrieves information about document pages, including their sizes, the maximum page height, and the width of the page with the maximum height. |
| [import_document](/merger/python-net/groupdocs.merger/merger/import_document/#import_document_options) | Imports the document as attachment or embedded via Ole. |
| [is_password_set](/merger/python-net/groupdocs.merger/merger/is_password_set/) | Checks whether the document is password protected. |
| [join](/merger/python-net/groupdocs.merger/merger/join/#document) | Joins the documents into one single document. |
| [join](/merger/python-net/groupdocs.merger/merger/join/#document-join_options) | Joins the documents into a single document. |
| [join](/merger/python-net/groupdocs.merger/merger/join/#document-join_options) | Joins the documents into one single document. |
| [join](/merger/python-net/groupdocs.merger/merger/join/#document-join_options) | Joins the documents into one single document. |
| [join](/merger/python-net/groupdocs.merger/merger/join/#file_path) | Joins the documents into a single document. |
| [join](/merger/python-net/groupdocs.merger/merger/join/#file_path-join_options) | Joins the documents into one single document. |
| [join](/merger/python-net/groupdocs.merger/merger/join/#file_path-join_options) | Joins the documents into one single document. |
| [join](/merger/python-net/groupdocs.merger/merger/join/#file_path-join_options) | Joins the documents into one single document. |
| [move_page](/merger/python-net/groupdocs.merger/merger/move_page/#move_options) | Moves page to a new position within document of known format. |
| [remove_pages](/merger/python-net/groupdocs.merger/merger/remove_pages/#remove_options) | Removes pages from a document of known format. |
| [remove_password](/merger/python-net/groupdocs.merger/merger/remove_password/) | Removes password from document. |
| [rotate](/merger/python-net/groupdocs.merger/merger/rotate/#rotate_options) | Rotate image or pages of the document. |
| [save](/merger/python-net/groupdocs.merger/merger/save/#document-save_options) | Saves the result document to the stream `document`. |
| [save](/merger/python-net/groupdocs.merger/merger/save/#file_path-save_options) | Saves the result document file to the specified path. |
| [save](/merger/python-net/groupdocs.merger/merger/save/#file_path-use_default_directory-save_options) | Saves the result document file to the specified path. |
| [split](/merger/python-net/groupdocs.merger/merger/split/#split_options) | Splits a single document into multiple documents. |
| [split](/merger/python-net/groupdocs.merger/merger/split/#split_options) | Splits a single document into multiple documents. |
| [swap_pages](/merger/python-net/groupdocs.merger/merger/swap_pages/#swap_options) | Swaps two pages within a document of known format. |
| [update_password](/merger/python-net/groupdocs.merger/merger/update_password/#update_password_options) | Updates the existing password for a document. |

### Example

```python
from groupdocs.merger import Merger

def merge_documents():
    # Load the first document as the merge base
    with Merger("./input.pdf") as merger:
        # Append the second document
        merger.join("./input2.pdf")
        # Save the merged result
        merger.save("./output.pdf")
```

### Guides
Task guides that use `Merger`:

* [Quick Start Guide](/merger/python-net/guides/quick-start-guide/)
* [Merge PDF](/merger/python-net/guides/pdf/)
* [Merge Word documents](/merger/python-net/guides/word/)
* [Merge Excel spreadsheets](/merger/python-net/guides/excel/)
* [Merge PowerPoint Presentations](/merger/python-net/guides/powerpoint/)
* [Merge images](/merger/python-net/guides/images/)
* [Merge text files](/merger/python-net/guides/text/)
* [Generate Page Previews](/merger/python-net/guides/page-preview/)
* [Add Document Password](/merger/python-net/guides/add-document-password/)
* [Get Document Information](/merger/python-net/guides/get-document-information/)

### See Also
* module [`groupdocs.merger`](/merger/python-net/groupdocs.merger/)
