# PasteTable

Turn a range from Excel, Google Sheets or LibreOffice into a GitHub Markdown table for a README, issue or pull request.

**Download [index.html](index.html)** using GitHub's Download raw file button. Open the saved file in a modern browser. No server, package install, analytics or network access required.

1. Copy spreadsheet cells and paste into **Spreadsheet cells**, or click **Try example**.
2. Uncheck **First row is a header** to generate column names.
3. Check the preview, click **Copy Markdown**, then paste into GitHub after a blank line. If clipboard access is blocked, use Ctrl+C or Cmd+C on the selected output.

## Example

~~~md
| Feature | Owner | Status |
| --- | --- | --- |
| Search \| filters | Maya | Ready |
| Export | Kai | In review<br>Due Friday |
~~~

| Feature | Owner | Status |
| --- | --- | --- |
| Search \| filters | Maya | Ready |
| Export | Kai | In review<br>Due Friday |

## Format and limits

Input is tab-separated text. Quote cells containing tabs or newlines and double any quotes inside them. Short rows get empty cells. The converter escapes pipes, HTML and common inline Markdown punctuation. The preview shows cell text, so GitHub may render whitespace, mentions or URLs differently.

Preview shows up to 100 data rows and 50 columns. Copy includes the full table. The size check reserves one extra row and limits the rectangular result to 500,000 cells.

## Development

Edit index.html directly. Run **node test.cjs** with Node.js 18+ to test the embedded converter. No dependencies.

MIT licensed.
