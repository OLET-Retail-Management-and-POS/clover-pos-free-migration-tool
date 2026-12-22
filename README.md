<p align="left">
  <a href="https://getolet.com/tools/clover-migration-export-tool/"><img src=".github/assets/olet-icon.png" width="72" height="72" alt="OLET - retail management and POS"></a>
</p>

<h1 align="left">Clover Migration Tool</h1>

<p align="left">
  <strong>Save your Clover sales history before you leave.</strong><br>
  Turn your Clover Dashboard exports into one file you can search offline. Free, no sign-up.
</p>

<p align="left">
  <a href="https://getolet.com/tools/clover-migration-export-tool/">Use it online</a> ·
  <a href="#download">Download</a> ·
  <a href="https://getolet.com/tools/clover-migration-export-tool/sample.html">See a sample</a> ·
  <a href="#how-to-export-from-clover">How to export</a> ·
  <a href="https://getolet.com/">Made by OLET</a>
</p>
<br>
<p align="left">
  <img src=".github/assets/sample-archive.png" width="900" alt="The sales overview of a finished archive for a made-up store: gross, refunds, net, tips and orders.">
</p>

## Why use it

You are switching to another POS, closing the store, or want an easy dashboard for your sales. Do it before you close your Clover account, while you can still sign in to the Dashboard.

What you get: one file that opens in a web browser, offline, plus a zip of clean CSV files.

- See a sales overview with gross, refunds and net. Net is gross minus refunds.
- Look through your orders, line items, customers and items in one place.
- Hand your accountant the zip of clean CSV files.

The tool reads the files in your browser and builds the archive on your computer. Nothing is uploaded.

## How to export from Clover

In the Clover Dashboard, each list has its own export. Menu names can differ by plan and device.

| Data | Where in the Clover Dashboard | Needed? |
| --- | --- | --- |
| Orders | Sales activity > Orders, pick a date range, then "Export orders from this page" | Yes |
| Line items | Same screen, Line Items tab, same date range, then "Export individual line items" | Yes |
| Customers | Customers > Customers list, three-dot menu, then Download | Optional |
| Items | Items > Item list, three-dot menu, then Export (saves an Excel file) | Optional |

The Orders screen shows 50 orders per page, but the export saves every order in the date range you picked. Skip "Export summarized line items": the tool does not read that file.

Step by step, with screenshots: [Clover migration export tool](https://getolet.com/tools/clover-migration-export-tool/).

## How to build your archive

1. Open the tool [online](https://getolet.com/tools/clover-migration-export-tool/), or download `clover-archive-builder.html` and double-click it. It works in Chrome, Edge, Firefox and Safari.
2. Add your files. You need the Orders file and the Line items file. Customers and Items are optional. If two files have the same name, rename one.
3. Download the archive, and the zip of CSV files if you want it. Keep two copies of the downloaded file.

## Download

| File | What it is |
| --- | --- |
| [`clover-archive-builder.html`](clover-archive-builder.html) | The tool. Download it, then double-click it. No install. |
| [`sample-archive.html`](sample-archive.html) | A finished archive for a made-up store (Hollow Lane Goods), so you can see the result first. |

Open a file above, then click "Download raw file". To get everything, use **Code > Download ZIP**, or take the files from the [latest release](../../releases/latest).

## Questions

**Where do I download my customer list in Clover?**<br>
Open Customers, then Customers list, click the three-dot menu at the top right and choose Download. Clover saves a CSV file.

**How do I get my item list out of Clover?**<br>
Open Items, then Item list, click the three-dot menu and choose Export. Clover saves an Excel file, and the tool reads it as it is.

**Can I export more than 50 orders at a time from Clover?**<br>
Yes. Export orders from this page saves every order in the date range you picked, not only the 50 shown.

**Why are orders and line items two exports?**<br>
The orders file has one row per order, with its totals and refunds. The line items file has one row per item sold. The tool reads both.

**How are refunds counted in the sales total?**<br>
Net is gross minus refunds. Refunds add up the Refunds Total and Manual Refunds Total columns of the orders export.

**Are my files uploaded?**<br>
No. The tool reads your files in your browser and builds the archive on your computer.

**Do I need Clover or the internet to open the archive later?**<br>
No. It is one file that opens in a web browser, offline.

**Can I open the Clover exports in Excel?**<br>
Yes. The items export is already an Excel file, and the customers and orders exports are CSV files, which Excel opens. The zip from the tool holds clean CSV copies too.

**Is this made by Clover?**<br>
No. It is a free tool from OLET and is not affiliated with Clover.

## Found a problem?

[Open an issue](../../issues/new/choose). Never attach your real export files: describe the problem, or share a few rows with the names and amounts changed.

---

Made by [OLET](https://getolet.com/), retail management software with a built-in POS.<br>
Not affiliated with or endorsed by Clover Network, LLC or Fiserv, Inc. "Clover" is a trademark of its owner. [MIT licensed](LICENSE).
