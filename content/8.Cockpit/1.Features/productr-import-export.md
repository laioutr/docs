---
title: Productr import and export
description: Write Productr's products, prices and stock out as a CSV file or an Excel workbook, change them in a spreadsheet and import the file again. Map the columns, save the mapping as a profile, preview the first rows, and correct the refused rows in a file of their own.
seo:
  title: Productr import and export | Cockpit
sitemap:
  loc: /cockpit/features/productr-import-export
  lastmod: 2026-12-26
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2026-12-26
  commit: 386a0f9eaea6
  sources:
    - apps/pim-api/src/plugins/import-export/README.md
    - apps/pim-api/admin/src/messages/en.json
    - apps/pim-api/admin/src/features/files/ImportSteps.tsx
    - apps/pim-api/src/plugins/import-export/api/fileOperations.ts
    - apps/pim-api/src/plugins/import-export/const/vocabulary.ts
    - apps/pim-api/src/plugins/import-export/business/xlsxWriter.ts
    - apps/pim-api/src/plugins/import-export/business/xlsx.ts
    - apps/pim-api/admin/src/features/files/ExportDialog.tsx
  entries:
    - productr@2026-12-23#productr-imports-excel-workbooks-xlsx-as-it-imports-csv-file
    - productr@2026-12-23#an-import-can-now-replace-values-someone-set-in-productr-wit
---

## Import and export

Your catalogue changes in a spreadsheet as often as in a form: a supplier sends new prices, a merchandiser fills in materials for a whole season, a warehouse counts its stock. **Import and export** in [Productr](/cockpit/features/productr) writes products, prices and stock out as a CSV file or an Excel workbook and reads a file back, so you change many products at once in the tool you already use.

Open **Productr → Import and export**. It lists the latest imports and exports with their state and what they changed. Importing and exporting needs the permission **Edit products**, held by Content Managers and above.

## The file

A file has one row per variant and its header in the first row, and holds at most 10 MB, 50,000 rows and 400 columns. It is either CSV in UTF-8, with a comma, a semicolon or a tab between the fields, or an Excel workbook (`.xlsx`). Productr tells the two apart by the file's content, not by its name.

| Column | Read as |
| --- | --- |
| `variant_id`, `sku`, `gtin`, `external_id` | What finds the variant, tried in this order. A row needs one of them. |
| `product_id`, `product_code`, `family`, `family_variant`, `enabled`, `categories` | The product. Categories are keys joined by `\|`; the first is the primary category. |
| `<attribute>`, `<attribute>.<language>` | A value, for example `material` or `description.de`. Use `attribute:<key>` for an attribute whose key is also a column name above. |
| `price:<list>` | The price of one unit in that price list, in the list's currency, with a decimal point or a comma |
| `stock:<source>` | The quantity at that stock source |
| `slug`, `slug.<language>` | The product's slug for every language, or its slug in one language |

```csv [shirts.csv]
sku,product_code,family,name.en,name.de,material,price:retail-eur,stock:berlin
SHIRT-BLU-M,SHIRT-01,shirts,Linen shirt,Leinenhemd,linen,49.90,12
SHIRT-BLU-L,SHIRT-01,shirts,Linen shirt,Leinenhemd,linen,49.90,7
```

In a CSV export, a cell a spreadsheet could read as a formula is written with an apostrophe in front, and the import takes it away again. A workbook needs no apostrophes, because its text cells are never formulas. A control character other than a tab or a line break refuses the file, in both formats.

### Excel workbooks

A workbook is read from its first visible sheet, into the same rows a CSV file gives. Mapping, preview, import and refused rows work the same for both formats.

| Cell | Read as |
| --- | --- |
| Text | Its text |
| Number | A plain decimal, such as `0.001` for `1E-3`. The cell's number format is not read. |
| Formula | The value it last showed, or empty if none was saved |
| Error | Empty |
| Date | Excel's serial number, which a date attribute refuses at its row. Format the column as text and write dates as `2026-12-23`. |

A workbook is refused when it is protected with a password, has no visible sheet, or has a row with more cells than the header. Save it again in Excel as an Excel workbook (`.xlsx`) without a password, with the rows on its first sheet and no cell right of the header.

A sheet counts its rows up to 200,000, blank ones included. If formatting runs far down past the last row, the sheet can be refused for too many rows although it holds only a few: clear the formatting of the empty rows.

## Export products

**Export all products** writes the whole catalogue. To export part of it, open **Products**, narrow the list with **Add filter** or tick products, and use **Export** or **Export selected**. An export takes the list's conditions, not the storefront filters, so clear those first.

Choose the columns beside the identifiers: the attributes, the **Languages**, the price lists, the stock sources and the categories. Under **Format**, choose **CSV** or **Excel (.xlsx)**. An export holds at most 10,000 products, or 1,000 products picked one by one. The file can be downloaded for 7 days.

A workbook has one sheet. Prices, stock and single-valued number attributes are written as numbers. A value with a unit, such as `2.5 kg`, a number with more than 15 significant digits, identifiers such as the SKU and the GTIN, and every other value stay text, so Excel keeps a leading zero and never shows a GTIN in scientific notation. Excel keeps at most 32,767 characters in a cell: a variant with a longer value is left out of the workbook and named among the export's failures. Export it as CSV to keep it whole.

An export's header is exactly the mapping that reads the file back, so you can change the file and import it again as it is. An export writes no slugs. Cost prices are written only for people who may see them.

## Import a file

1. **Drop a CSV or Excel file here** or **Choose a file**. Productr reads the file and waits for its mapping.
2. Under **Columns**, Productr suggests what each column is read as. Change a column's **Read as**, or choose **Not imported** to leave it out. **Use a saved profile** reads the file as a profile you saved before.
3. If the file carries IDs from another system, name that system under **System the external IDs come from**, such as `erp`. The same IDs are found again under that name in the next import.
4. **Save as profile** keeps the mapping, so the next file with these columns is read the same way.
5. **Preview** writes the first rows on trial and shows what would change, row by row. Nothing is written yet.
6. **Import** starts the import after you confirm the number of rows.

The import runs in the background and shows its progress. When it ends, it counts the rows that were **New**, **Changed**, **Unchanged** and **Refused**.

### What a row does

- A row is compared with what the catalogue holds, and only what differs is written. The same file imported twice changes nothing the second time.
- An empty cell leaves the value as it is. An import never removes a value.
- Values are written as a file import, so a value a person set in Productr stays in front of it. The preview names such columns. To let the file win, see [Replace values set in Productr](#replace-values-set-in-productr). Prices, stock, categories, the family and `enabled` are replaced.
- A row that finds no variant adds one to the product its `product_code` or `product_id` names, or creates a product in its `family` and `family_variant`.
- SKU, GTIN and the product code find records and are never changed by an import. A row whose identifiers disagree is refused.
- A new product takes the slugs its row names and gets one from its name in every other language. When an existing product's slug changes, its old address keeps leading to it. A slug another product holds refuses the row.
- Two rows that say different things about the same product or variant are refused, if they are close together in the file. Rows of one product far apart are not compared: the later one wins.

### Replace values set in Productr

A supplier's file is right and the corrections people made in Productr are out of date. Tick **Replace values set in Productr with the file's** in the preview before you start the import. The preview is read again and names, for the rows it tries, the columns in which the file replaces such values. It is off for every new import.

- A value a person set is cleared where the file says otherwise, and the file's value takes its place. From then on the product follows the file.
- Only the languages the file holds are touched. An empty cell still changes nothing.
- A value that was set for all languages, before its attribute was kept per language, stays in front of the file's value.

### Refused rows

A refused row leaves nothing of itself behind; the other rows are written. The refused rows come back in a file of their own, each row as you sent it with its row number, the column and the reason. Correct them in that file and import it as it is. The file of refused rows is always CSV, also when the import was a workbook. It is kept for 7 days.

If an import stops before the end of the file, what it wrote stays written. Import the file again to go on: the rows already written change nothing.

## With the API or an AI assistant

The same imports and exports run through the [Productr API](/data-api/management-api/productr#import-and-export) with the scopes **Read imports and exports** and **Run imports and exports**: your system uploads a CSV file or an Excel workbook, previews and starts its import, and starts an export in either format. A token issued for a connected system writes its import as that system, and cannot replace attribute values a person set. An export's file is downloaded on the page.

Larry Copilot and AI tools connected over [Laioutr MCP](/agent-api/laioutr-mcp/supported-tools) can preview and start the import of a file you uploaded on the page, and start an export, after you confirm.

## Related pages

- [Productr](/cockpit/features/productr)
- [Productr API](/data-api/management-api/productr)
