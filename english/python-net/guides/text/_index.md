---
title: Merge text files
linkTitle: "Merge text files"
second_title: GroupDocs.Merger for Python via .NET API References
description: "Learn how to merge TXT files, combine TXT files into one file programmatically in Python via .NET language using GroupDocs.Merger for Python via .NET library."
type: docs
url: /python-net/guides/text/
is_root: false
weight: 90
---


GroupDocs.Merger for Python via .NET makes it easy to combine multiple plain-text files into a single TXT file programmatically. No third-party software or text editor is required.

A file with the `.TXT` extension represents a text document that contains plain text organized in lines. Paragraphs are recognized by carriage returns, and the content is human-readable as a sequence of characters. Standard text documents can be opened in any text editor or word processing application on any operating system.

## Steps to merge TXT files

1. Create an instance of the [`Merger`](/merger/python-net/groupdocs.merger/merger/) class and pass the path to the first (base) TXT file.
2. Call `merger.join()` with the path to each additional TXT file to append.
3. Call `merger.save()` with the desired output path to write the merged file.

{{< tabs "merge-text-example" >}}
{{< tab "merge_text_documents.py" >}}
```python
from groupdocs.merger import Merger

def merge_text_documents():
    # Load the first text file as the merge base
    with Merger("./input.txt") as merger:
        # Append the second text file
        merger.join("./input2.txt")
        # Save the combined text file
        merger.save("./output.txt")

if __name__ == "__main__":
    merge_text_documents()
```
{{< /tab >}}
{{< tab "input.txt" >}}

`input.txt` is a sample file used in this example. Click [here](https://docs.groupdocs.com/merger/python-net/_sample_files/developer-guide/merge/text/input.txt) to download it.

{{< /tab >}}
{{< tab "input2.txt" >}}

`input2.txt` is a sample file used in this example. Click [here](https://docs.groupdocs.com/merger/python-net/_sample_files/developer-guide/merge/text/input2.txt) to download it.

{{< /tab >}}
{{< tab "output.txt" >}}  
```text
QD-1  05:15  Truck 1, route West 1: 24 cages loaded, seal 48211, driver Theo Grant.
QD-2  05:40  Truck 2, route West 2: 18 cages loaded, seal 48212.
QD-3  06:05  Truck 3, route Coast: 21 cages and 4 chilled totes, seal 48213.
QD-4  06:30  Truck 1 left 10 minutes late: one pallet had to be wrapped again.
QD-5  09:20  A late order for Harbourside Bistro added to truck 5, route West 2.
QD-6  14:00  The east side's orders now go to North Pier; Quayside dispatch closes at 22:00.
ND-1  05:30  The nigh
[TRUNCATED]
```
[Download full output](https://docs.groupdocs.com/merger/python-net/_output_files/developer-guide/merge/text/merge_text_documents/output.txt)
{{< /tab >}}
{{< /tabs >}}

### Explanation

- **Load base document**: `Merger("./input.txt")` opens the first text file as the merge base inside a context manager.
- **Append second document**: `merger.join("./input2.txt")` appends the content of the second file. Call `join` again for each additional file.
- **Save result**: `merger.save("./output.txt")` writes the merged text to disk.

### Merge TXT Live Demo

GroupDocs.Merger for Python via .NET provides an online [**TXT Merger App**](https://products.groupdocs.app/merger/txt), which allows you to try it for free and check its quality and accuracy.

## API reference

- [`Merger`](https://reference.groupdocs.com/merger/python-net/groupdocs.merger/merger/) — main class; `join`, `save` methods.

## See also

- [Merge Word documents](/merger/python-net/guides/word/)
- [Split a text file](https://docs.groupdocs.com/merger/python-net/split-text-file/)
- [More use-cases and complete Python via .NET sources](https://docs.groupdocs.com/merger/python-net/showcases/)
