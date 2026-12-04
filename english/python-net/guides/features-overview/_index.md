---
title: Features Overview
linkTitle: "Features overview"
second_title: GroupDocs.Merger for Python via .NET API References
description: "Key features of GroupDocs.Merger for Python via .NET — merge, split, page operations, rotation, password security, document inspection, page preview, and AI-pipeline integration."
type: docs
url: /python-net/guides/features-overview/
is_root: false
weight: 30
---


## Overview

GroupDocs.Merger for Python via .NET provides a comprehensive set of document manipulation features across **70+ supported formats** — Microsoft Office, PDF, OpenDocument, images, Visio diagrams, eBooks, archives, and more. It runs entirely on-premise, requires no third-party office applications, and ships as a pre-built wheel on Windows, Linux, and macOS.

See the full list of [supported formats](https://docs.groupdocs.com/merger/python-net/supported-document-formats/) or browse the [Developer Guide](https://docs.groupdocs.com/merger/python-net/developer-guide/) for runnable examples of every API surface.

## Merge / Join

The core capability is combining multiple documents into one. You can merge entire documents or select specific pages or page ranges from each source document. Format-specific join options let you control how the documents are stitched together — for example, continuous section breaks for Word documents or bookmark preservation for PDFs.

- Merge whole documents — see [Merge Files](https://docs.groupdocs.com/merger/python-net/merge/).
- Merge specific pages from each source — see [Merge PDF](/merger/python-net/guides/pdf/) or any per-format merge page.
- Word-specific options ([`WordJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/wordjoinoptions/)) and PDF-specific options ([`PdfJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/pdfjoinoptions/)) are documented per format in [Merge Files](https://docs.groupdocs.com/merger/python-net/merge/).
- Append the rows of several spreadsheets to one worksheet ([`SpreadsheetJoinOptions`](/merger/python-net/groupdocs.merger.domain.options/spreadsheetjoinoptions/)) — see [Merge Excel](/merger/python-net/guides/excel/).
- Build a document from chosen pages of several documents, in any order ([`PageBuilder`](/merger/python-net/groupdocs.merger.domain.builders/pagebuilder/)) — see [Merge pages in an arbitrary order](https://docs.groupdocs.com/merger/python-net/merge-pages-in-arbitrary-order/).

## Split

Split a document into a collection of smaller documents. You can emit one file per listed page, split by interval (every N pages), or split a plain-text file by line numbers.

- Split by page list or interval — see [Split Document](https://docs.groupdocs.com/merger/python-net/split-document/).
- Split a text file at specific line numbers — see [Split Text File](https://docs.groupdocs.com/merger/python-net/split-text-file/).

## Page Operations

GroupDocs.Merger exposes granular, page-level control over any document without requiring a round-trip through an office application.

### Extract Pages

Produce a new document that contains only the specified pages or page range from a source document. See [Extract Pages](https://docs.groupdocs.com/merger/python-net/extract-pages/).

### Remove Pages

Remove one or more pages from a document by page number. See [Remove Pages](https://docs.groupdocs.com/merger/python-net/remove-pages/).

### Swap Pages

Exchange the positions of two pages within a document. See [Swap Pages](https://docs.groupdocs.com/merger/python-net/swap-pages/).

### Move Page

Move a single page to a different position within the page order. See [Move Page](https://docs.groupdocs.com/merger/python-net/move-page/).

### Rotate Pages

Rotate selected pages by 90°, 180°, or 270° using [`RotateMode`](/merger/python-net/groupdocs.merger.domain.options/rotatemode/) enum values. See [Rotate Pages](https://docs.groupdocs.com/merger/python-net/rotate-pages/).

### Change Page Orientation

Switch selected pages between portrait and landscape orientation using [`OrientationMode`](/merger/python-net/groupdocs.merger.domain.options/orientationmode/). See [Change Page Orientation](https://docs.groupdocs.com/merger/python-net/change-page-orientation/).

## Security

GroupDocs.Merger manages document password protection without requiring the document to be opened in an editor:

- **Add a password** — protect a document with a new password.
- **Update a password** — change an existing password after loading with the current one.
- **Remove a password** — strip protection after loading with the correct password.
- **Check protection** — call `merger.is_password_set()` to test whether a document is protected.

See [Security Operations](https://docs.groupdocs.com/merger/python-net/security-operations/) for runnable examples of each operation.

## Document Inspection

Read metadata from a document without modifying it — file type, page count, page dimensions, visibility flags, and file size. Enumerate all formats supported at runtime via `FileType.get_supported_file_types()`.

- Read document metadata — see [Get Document Information](/merger/python-net/guides/get-document-information/).
- List all supported formats at runtime — see [Get Supported File Types](/merger/python-net/guides/get-supported-file-types/).

## Import Documents

Embed a whole file into another document: as an OLE object in a Word processing document, a spreadsheet, a presentation or a Visio diagram, or as an attachment of a PDF document. See [Import Documents](https://docs.groupdocs.com/merger/python-net/import-documents/).

## Page Preview

Generate raster image previews (PNG, JPEG, or BMP) of individual document pages. Previews are useful for displaying document thumbnails in a UI, validating page content before merging, or feeding page images into a vision model.

See [Page Preview](/merger/python-net/guides/page-preview/) for a runnable example using the file-stream callback pattern.

## Loading Documents

GroupDocs.Merger accepts documents from local disk, binary streams (file handles, in-memory buffers), and password-protected files via [`LoadOptions`](/merger/python-net/groupdocs.merger.domain.options/loadoptions/).

- Load from local disk — see [Load from Local Disk](https://docs.groupdocs.com/merger/python-net/developer-guide/loading-documents/load-from-local-disk/).
- Load from a stream — see [Load from Stream](https://docs.groupdocs.com/merger/python-net/developer-guide/loading-documents/load-from-stream/).
- Load a password-protected file — see [Load Password Protected Document](https://docs.groupdocs.com/merger/python-net/developer-guide/loading-documents/load-password-protected/).
- Control external resources: they are denied by default, and you can allow trusted locations or decide per resource — see [Skip Loading of External Resources](https://docs.groupdocs.com/merger/python-net/skip-loading-external-resources/).

## Command Line

The package installs a `groupdocs-merger` command that merges documents, splits them, and extracts or removes pages without a Python script, for example `groupdocs-merger merge north-pier-report.pdf cold-store-audit.pdf -o north-pier.pdf`. See [Command Line Interface](https://docs.groupdocs.com/merger/python-net/command-line-interface/) for every subcommand and option.

## AI / LLM Integration

GroupDocs.Merger is designed to be a first-class building block for AI document pipelines. The `groupdocs-merger-net` pip package ships an `AGENTS.md` file inside the wheel so AI coding assistants can discover the API surface automatically, and GroupDocs runs a public [MCP server](https://docs.groupdocs.com/mcp) for on-demand documentation lookups.

See [Agents and LLM Integration](https://docs.groupdocs.com/merger/python-net/agents-and-llm-integration/) for the full story — including a runnable pipeline that merges PDFs and extracts a page subset for downstream AI processing.

## On-Premise Deployment

No cloud calls, no outbound network traffic, no Microsoft Office or Adobe Acrobat installation required. The wheel is self-contained on Windows and ships its own native runtime libraries on Linux and macOS. On Linux the engine needs ICU, and fontconfig for presentations: see [System Requirements](https://docs.groupdocs.com/merger/python-net/system-requirements/) for every package and what it is for.
