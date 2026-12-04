---
title: Merge images
linkTitle: "Merge images"
second_title: GroupDocs.Merger for Python via .NET API References
description: "Learn how to merge image files, combine image files into one file programmatically in Python via .NET language using GroupDocs.Merger for Python via .NET library."
type: docs
url: /python-net/guides/images/
is_root: false
weight: 80
---


GroupDocs.Merger for Python via .NET allows you to stack multiple images into a single output image programmatically. Use [`ImageJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/imagejoinoptions/) to control the output format and the direction in which images are joined — horizontally side by side or vertically one above the other.

The library supports JPG, PNG, BMP, and other common image formats.

## Steps to merge JPEG images vertically

1. Create an instance of the [`Merger`](/merger/python-net/groupdocs.merger/merger/) class and pass the path to the first (base) image.
2. Create an [`ImageJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/imagejoinoptions/) instance specifying the target [`FileType`](/merger/python-net/groupdocs.merger.domain/filetype/) and the [`ImageJoinMode`](/merger/python-net/groupdocs.merger.domain.options/imagejoinmode/).
3. Call `merger.join()` with the path to each additional image and the join options.
4. Call `merger.save()` with the desired output path.

{{< tabs "merge-images-example" >}}
{{< tab "merge_image_documents.py" >}}
```python
from groupdocs.merger import Merger
from groupdocs.merger.domain import FileType
from groupdocs.merger.domain.options import ImageJoinOptions, ImageJoinMode

def merge_image_documents():
    # Load the first image as the merge base
    with Merger("./input.jpg") as merger:
        # Configure join options: output as JPEG, stack images vertically
        image_join_options = ImageJoinOptions(FileType.JPEG, ImageJoinMode.VERTICAL)
        # Append the second image with the join options applied
        merger.join("./input2.jpg", image_join_options)
        # Save the combined image
        merger.save("./output.jpg")

if __name__ == "__main__":
    merge_image_documents()
```
{{< /tab >}}
{{< tab "input.jpg" >}}

`input.jpg` is a sample file used in this example. Click [here](https://docs.groupdocs.com/merger/python-net/_sample_files/developer-guide/merge/images/input.jpg) to download it.

{{< /tab >}}
{{< tab "input2.jpg" >}}

`input2.jpg` is a sample file used in this example. Click [here](https://docs.groupdocs.com/merger/python-net/_sample_files/developer-guide/merge/images/input2.jpg) to download it.

{{< /tab >}}
{{< tab "output.jpg" >}}  
```text
Binary file (JPG, 65 KB)
```
[Download full output](https://docs.groupdocs.com/merger/python-net/_output_files/developer-guide/merge/images/merge_image_documents/output.jpg)
{{< /tab >}}
{{< /tabs >}}

### Explanation

- **Load base image**: `Merger("./input.jpg")` opens the first image as the merge base inside a context manager.
- **`ImageJoinOptions(FileType.JPEG, ImageJoinMode.VERTICAL)`**: Specifies that the output should be a JPEG file and that images should be stacked vertically (top to bottom). Use `ImageJoinMode.HORIZONTAL` to place them side by side instead.
- **Append second image**: `merger.join("./input2.jpg", image_join_options)` appends the second image according to the join options.
- **Save result**: `merger.save("./output.jpg")` writes the merged image to disk.

## Merge different image file formats

- [How to merge JPG images in Python via .NET](https://docs.groupdocs.com/merger/python-net/getting-started/use-cases/how-to-merge-jpg-images-using-python-net/)
- [How to merge PNG images in Python via .NET](https://docs.groupdocs.com/merger/python-net/getting-started/use-cases/how-to-merge-png-images-using-python-net/)
- [How to merge BMP images in Python via .NET](https://docs.groupdocs.com/merger/python-net/getting-started/use-cases/how-to-merge-bmp-images-using-python-net/)

### Merge Images Live Demo

GroupDocs.Merger offers the following free online tools to test its quality and accuracy:

- [**JPG Merger App**](https://products.groupdocs.app/merger/jpg)
- [**PNG Merger App**](https://products.groupdocs.app/merger/png)
- [**BMP Merger App**](https://products.groupdocs.app/merger/bmp)

## API reference

- [`Merger`](https://reference.groupdocs.com/merger/python-net/groupdocs.merger/merger/) — main class; `join`, `save` methods.
- [`ImageJoinOptions`](https://reference.groupdocs.com/merger/python-net/groupdocs.merger.domain.options/imagejoinoptions/) — image-specific join settings.
- [`ImageJoinMode`](https://reference.groupdocs.com/merger/python-net/groupdocs.merger.domain.options/imagejoinmode/) — enum: `HORIZONTAL`, `VERTICAL`.
- [`FileType`](https://reference.groupdocs.com/merger/python-net/groupdocs.merger.domain/filetype/) — file type descriptor used to specify the output format.

## See also

- [Merge PDF files](/merger/python-net/guides/pdf/)
- [More use-cases and complete Python via .NET sources](https://docs.groupdocs.com/merger/python-net/showcases/)
