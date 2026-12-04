---
title: Add Document Password
linkTitle: "Add Document Password"
second_title: GroupDocs.Merger for Python via .NET API References
description: "Encrypt a PDF, Word, Excel, or PowerPoint document by adding an open password using AddPasswordOptions with GroupDocs.Merger for Python via .NET."
type: docs
url: /python-net/guides/add-document-password/
is_root: false
weight: 110
---


[**GroupDocs.Merger for Python via .NET**](https://products.groupdocs.com/merger/python-net) lets you add an open password to any supported document format. Once protected, the document can only be opened by users who supply the correct password.

## Steps to add a document password

1. Instantiate the [`Merger`](/merger/python-net/groupdocs.merger/merger/) class with the path to the source document.
2. Create an [`AddPasswordOptions`](/merger/python-net/groupdocs.merger.domain.options/addpasswordoptions/) instance with the desired password string.
3. Call `merger.add_password()` and pass the [`AddPasswordOptions`](/merger/python-net/groupdocs.merger.domain.options/addpasswordoptions/) object.
4. Call `merger.save()` with the output file path to write the protected document.

{{< tabs "add-document-password-example" >}}
{{< tab "add_document_password.py" >}}
```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import AddPasswordOptions

def add_document_password():
    # Load the source document
    with Merger("./input.pdf") as merger:
        # Define the password to apply
        options = AddPasswordOptions("p@ss")
        # Encrypt the document with the specified password
        merger.add_password(options)
        # Save the password-protected document
        merger.save("./output.pdf")

if __name__ == "__main__":
    add_document_password()
```
{{< /tab >}}
{{< tab "input.pdf" >}}

`input.pdf` is a sample file used in this example. Click [here](https://docs.groupdocs.com/merger/python-net/_sample_files/developer-guide/security-operations/add-document-password/input.pdf) to download it.

{{< /tab >}}
{{< tab "output.pdf" >}}  
```text
Binary file (PDF, 204 KB)
```
[Download full output](https://docs.groupdocs.com/merger/python-net/_output_files/developer-guide/security-operations/add-document-password/add_document_password/output.pdf)
{{< /tab >}}
{{< /tabs >}}

### Explanation

- **Load Source Document**: The [`Merger`](/merger/python-net/groupdocs.merger/merger/) class is instantiated with the path to the document that should be protected.
- **Configure Password**: `AddPasswordOptions("p@ss")` sets the password that will be required to open the document.
- **Apply Protection**: `merger.add_password()` encrypts the document using the supplied options.
- **Save Result**: `merger.save()` writes the password-protected file to the specified output path.

Refer to the [GroupDocs.Merger API Reference](https://reference.groupdocs.com/merger/python-net/) for full details on [`AddPasswordOptions`](/merger/python-net/groupdocs.merger.domain.options/addpasswordoptions/) and supported formats.

## See also

- [Add password to PDF with permissions](https://docs.groupdocs.com/merger/python-net/add-password-to-pdf-with-permissions/)
- [Remove document password](https://docs.groupdocs.com/merger/python-net/remove-document-password/)
- [Update document password](https://docs.groupdocs.com/merger/python-net/update-document-password/)
