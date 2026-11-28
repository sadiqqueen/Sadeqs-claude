# Word documents on Windows

Word is installed; drive it through COM from PowerShell. It keeps formatting perfectly, which docx libraries often do not.

## Basics
- Attach to a running Word: `[Runtime.InteropServices.Marshal]::GetActiveObject("Word.Application")`; otherwise `New-Object -ComObject Word.Application` with `Visible = $false`.
- Work on a **copy**: `Copy-Item original copy`, then `Documents.Open(copy)`. Open originals read-only (`Documents.Open(path, $false, $true)`) if you only read them.
- **PowerShell variables are case-insensitive**: `$P` and `$p`, `$W` and `$w` are the same variable. A loop variable can silently overwrite your plan or your Word object. Use distinct names (`$EDITS`, `$word`, `$para`).
- Word COM booleans are `-1` (true) and `0` (false). Passing a PowerShell `[bool]` cast to `[int]` gives `1`, which some properties reject with "Value does not fall within the expected range".
- Close drafts you created with `Close(0)` (no save) after a failed run, or they pile up as "Document3".

## Reading a document
- Non-table paragraphs: loop `$doc.Paragraphs`, skip those with `Range.Information(12)` (inside a table).
- Table cells: loop `$doc.Tables(k).Range.Cells` (some cells fail with `Paragraph.Range.Cells(1)`); record `RowIndex`, `ColumnIndex`.
- Sort both lists by `Range.Start` to get document order. Strip `\r`, `\a`, `\f`; `\v` (char 11) is a manual line break; `\f` marks a page break.

## Editing
- Capture all paragraph ranges first, then edit **from the end backwards** so earlier ranges stay valid.
- Replace a paragraph's text without its mark: `$rg.MoveEnd(1,-1); $rg.Text = new`. Replace a cell: same on `Cell(r,c).Range`.
- Delete a paragraph: `$rg.Delete()` on the full range. Delete a table: `$doc.Tables(k).Delete()` (highest index first).
- Before each edit, check the current text starts with what you expect; stop if not.
- Find/replace one sentence: `$doc.Content.Find.Execute(find, $true, $false, $false, $false, $false, $true, 0, $false, replace, 1)`.

## Checking the result
- Re-extract the text and compare item by item with the intended version; report the exact differences (there should be only the planned ones).
- **Rendering pages without poppler/PyMuPDF**: `$doc.ActiveWindow.Panes(1).Pages.Item(n).EnhMetaFileBits` → `System.Drawing.Imaging.Metafile` → draw onto a Bitmap → PNG. Put four pages on one image to review quickly.
- `ExportAsFixedFormat(pdfPath, 17)` makes a PDF; `ComputeStatistics(2)` gives the page count.
- To show the user a file: activate the document window, restore it if minimised, and call `SetForegroundWindow` on `ActiveWindow.Hwnd` (send an Alt key first so Windows allows it).

## Small sheets for the user to fill in
A landscape table "# | Where | Text now | Must keep | Your version" works well when he must rewrite paragraphs himself; fill "Text now" from the live document, keep rows from breaking across pages.
