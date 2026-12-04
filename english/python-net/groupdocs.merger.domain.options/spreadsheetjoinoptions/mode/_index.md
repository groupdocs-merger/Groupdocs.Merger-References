---
title: mode property
second_title: GroupDocs.Merger for Python via .NET API References
description: "The spreadsheet join mode."
type: docs
url: /python-net/groupdocs.merger.domain.options/spreadsheetjoinoptions/mode/
is_root: false
weight: 2010
---


## mode property

The spreadsheet join mode. The default is `SpreadsheetJoinMode.Worksheets`.

In `SpreadsheetJoinMode.Rows` mode the page numbers select the worksheets of the joined spreadsheet whose rows are appended. Cell values, formulas, cell styles, merged cells and row heights are carried; charts, pictures and other floating objects, pivot tables, tables, conditional formatting and data validation are not. Formulas referring to other worksheets or workbooks may point at different data after joining.

### Definition:
```python
@property
def mode(self):
    ...
@mode.setter
def mode(self, value):
    ...
```

### See Also
* class [`SpreadsheetJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/spreadsheetjoinoptions/)
