# InDesign Export All Stories

An [Adobe InDesign](https://www.adobe.com/products/indesign.html) script that exports the text of a document or book as [plain text](https://amontalenti.com/2016/06/11/simple-and-universal-a-history-of-plain-text-and-why-it-matters), [Markdown](https://www.markdownguide.org/cheat-sheet/), Rich Text, or InDesign Tagged Text. Use it for data exchange, automated processing, backups, search indexing, or moving content into other tools.

## Features

- Exports stories in reading order (by page, then top to bottom and left to right), not in InDesign’s frame-creation order.
- Exports a whole book (`.indb`) in book order without opening any windows.
- Detects headings from style names, the style chain, and text size.
- Handles bulleted and numbered lists, including lists inferred from hanging indents.
- Exports tables as TSV blocks or Markdown tables, with optional captions (id, page, notes). Tables not anchored in an exported story go in a “Standalone Tables” block at the end.
- Exports cross-references as the text they currently display.
- Skips tiny frames, very short stories, the table of contents, and frames on the pasteboard, on master pages, on hidden layers, or hidden with **Object > Hide**.
- Creates filenames that work on both Mac and Windows.
- Never modifies the document and never overwrites existing files.

## Requirements

Adobe InDesign CS6 or later.

## Installation

1. Download `InDesign_Export_All_Stories.jsx`.
2. In InDesign, open the Scripts panel (**Window > Utilities > Scripts**).
3. Expand the **User** folder, open the panel menu, and choose **Reveal in Finder** (macOS) or **Reveal in Explorer** (Windows).

![_Reveal Scripts Folder_](reference/indesign-folder-reveal.png)

4. Drag the script into that folder. It appears in the Scripts panel under **User**.

![_InDesign Scripts Panel_](reference/indesign-scripts-menu.png)

## Usage

1. Open a document, or open a book in the Book panel.
2. In the Scripts panel, double-click **InDesign_Export_All_Stories.jsx**.

![_Export Options_](reference/indesign-export-options.png)

3. If a book is open, choose a **Source**: the active document or the whole book.
4. Choose a format:
   - **Rich Text (rtf)**: keeps InDesign’s styling. One file per story.
   - **Plain Text (txt)**: one file for the whole document.
   - **Markdown (md)**: headings, lists, and tables as Markdown. One file for the whole document.
   - **InDesign Tagged Text (txt)**: lossless and re-importable. One file per story.
5. Set the options:
   - **Minimum words per story** and **minimum text frame size** filter out captions, page numbers, and stray fragments.
   - **Include list markers** keeps the original bullets and numbers (Markdown and Plain Text only).
   - **Include tables** and **Table captions** control table output.
   - **Infer headings from text size** ranks larger point sizes as H1–H6, for documents without consistent paragraph styles (Markdown only).
6. Click **OK**. The script reveals the result in the Finder (macOS) or opens the output folder in Explorer (Windows). It shows a dialog only if stories fail, book chapters can't be opened, or nothing qualifies for export.

![_Export Progress_](reference/export-progress.png)

7. Review the output. Structure detection is best-effort.

![_Result_](reference/exported-basic-text.png)

## Exporting books

- Markdown and Plain Text go into one `<Book>_all_stories` file, with each chapter marked by `<!-- Chapter: name -->` (Markdown) or `======== name ========` (Plain Text).
- RTF and Tagged Text go into a new `<Book>_all_stories` folder, with a numbered subfolder for each chapter, such as `03_Chapter Three`.
- The script leaves chapters you already have open as they are, and closes the others without saving.
- The script skips missing or unreadable chapters and lists them at the end. It suppresses missing-font and missing-link alerts while opening chapters.
- Opening each chapter takes most of the time on large books. The progress palette shows the current chapter.

## Known limitations

- Markdown and Plain Text omit footnotes, including their reference numbers. RTF and Tagged Text keep them.
- In a book, the script infers heading sizes and collects standalone tables per chapter, so table ids are unique only within a chapter.
- In a book, continued numbering reflects the last book update; the script does not renumber the book.
- The script replaces page-number placeholders with `[#]` only after the English word “Page”; otherwise it removes them.
- The script skips nested tables (tables inside table cells).
- A frame must meet the minimum size in both dimensions. At the default 72 pt, a short full-width frame, such as a one-line headline, is skipped. Lower the value to include it.

## Notes

- Based on Adobe’s `ExportAllStories.jsx` (December 2009).
- For scripting details, see the [InDesign Scripting SDK](https://www.adobe.com/devnet/indesign/sdk.html) or the [InDesign Scripting Forum](https://community.adobe.com/t5/indesign-discussions/ct-p/ct-indesign?page=1&sort=latest_replies&lang=all&tabid=all).

## License

MIT License. See `license.md`. The script derives from Adobe's original `ExportAllStories.jsx`, distributed under the [Adobe SDK license](https://developer.adobe.com/indesign/).
