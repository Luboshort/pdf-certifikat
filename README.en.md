# PDF certifikát

[Čeština](README.md) | **English**

Checks and converts print PDFs to **PDF/X-1a, X-3 and X-4** for FOGRA printing conditions (FOGRA39 by
default) and Euroscale Coated v2. It checks ink coverage, image resolution, fonts, lines, overprint, bleed, the trimmed size given
in the file name, spot colours and the PDF/X structure. For every file it creates a print inspection
certificate – optionally verified in Adobe Acrobat Pro and digitally signed.

---

## Requirements

- Mac with **Apple Silicon** (M1 or later)
- **macOS 14** or later
- Optional: **Adobe Acrobat Pro** – for the final Preflight verification
- Nothing else (no Python, Ghostscript or Homebrew) – everything is included in the app

## Installation

Open **Terminal** (Applications › Utilities › Terminal), paste this command and press Enter:

```
curl -fsSL https://raw.githubusercontent.com/Luboshort/pdf-certifikat/main/install.sh | bash
```

The command downloads the latest full app (about 160 MB), installs it and launches it. It installs into
**Applications**; if you have no rights there (e.g. a company Mac), into your user **Applications** folder
(`~/Applications`). Run the same command at any time to reinstall.

<details>
<summary>Manual installation without Terminal (alternative)</summary>

1. Download **[PDFCertifikat-macOS.zip](https://github.com/Luboshort/pdf-certifikat/releases/download/aplikace/PDFCertifikat-macOS.zip)**
   (do not download the `PDFCertifikat-update-…` files attached to individual versions – they are used
   for updates only).
2. Unzip it and drag **PDF certifikát** into **Applications** or your user **Applications** folder.
3. In Terminal, remove the quarantine flag once – depending on where you put the app:

   ```
   xattr -dr com.apple.quarantine "/Applications/PDF certifikát.app"
   xattr -dr com.apple.quarantine ~/Applications/"PDF certifikát.app"
   ```

   The app is not signed with an Apple certificate; without this step macOS will not open it, or it is
   checked for a long time on first launch (the icon just bounces in the Dock).
4. Launch **PDF certifikát**.

</details>

> If macOS still blocks the app: **System Settings › Privacy & Security**, at the bottom next to the
> message about PDF certifikát click **Open Anyway**.

## Updates

After every launch the app checks whether a new version is available. If so, it offers it together with
the release notes – just click **Update**. The app downloads the new version, quits and reopens in the
new version a few seconds later. Settings, presets and the signing password are kept.

Manual check: menu **PDF certifikát › Check for Updates…**

## Quick start

1. Switch the app to English in the window's toolbar at the top left, next to the app name (**CZ | EN**).
2. At the top left choose a **preset** (e.g. *Default X-1a FOGRA39* or *GWG Sheetfed offset CMYK*).
3. **Drop PDFs** (or a whole folder) into the window.
4. After the check you will see the result **Passed / Passed with warnings / Failed**, a list of findings
   and a preview of each finding – composite, individual separations, the ink coverage map and
   overprinting areas highlighted in yellow.
5. The resulting **PDF/X** and the **certificate** in the app's language are saved to the folder
   **`<file name>_certification`** next to the original. The report and previews are only available
   while you work in the app.

Detailed settings (inspection limits, colour conversion, saving, signing, Acrobat) are opened with the
**Edit…** buttons in the left panel or via **PDF certifikát › Settings…** (⌘,).

### Queue and presets by file name

The queue controls sit above the PDF list:

- **Run immediately** – on: every added PDF is processed right away with the current preset.
  Off: nothing starts on its own – a preset is preselected for each PDF by its file name and the file
  waits to be started.
- **▶ next to a file** (next to its preset) – runs only this file; if another one is running, this one comes next.
  It works for an already processed file too – change the preset and ▶ processes it again.
- **Run all** (the big ▶ button) – processes every waiting file, including cancelled ones. When everything is
  done, it processes all files again (e.g. after changing the settings or the language).
- **Pause** – suspends the file being processed and does not start further files; press again to resume.
- **Stop** – ends the file being processed and cancels the rest of the queue.

Next to each PDF name is the **preset** the file will be processed with. Click it to change it (this does not
start the file). The colour shows how well the preset name matches the file name – the share of matching
characters of the longer of both names:

| Colour | Match | Example for the preset *test* |
|---|---|---|
| 🟢 green | 95 % or more | *test.pdf* |
| 🟠 orange | 50–95 % | *test 96.pdf* (67 %) |
| 🔴 red | 30–50 % | *test 96x36.pdf* (44 %) |
| ⚪ grey | below 30 % – no match, the current preset is used | *cover.pdf* |
| 🔵 blue | chosen manually | |

Letter case, diacritics and separators (spaces, `_`, `-`) are ignored and word order does not matter. The
preset menu next to a file shows the match percentage of every preset.

**Edit preset…** (right-click the file or use the preset menu next to it) opens the preset's settings in the
left panel (the **Edit…** window then edits the same):

- **Done – these PDFs only** – the change applies only to the selected PDFs; the preset shows *modified* and
  a pencil. The preset itself stays unchanged. Choosing another preset for the file discards the change.
- **Save to “…”** – the preset is saved and changes for every PDF that uses it (PDFs with their own change
  keep it).
- **Save as new…** – a new preset is created and the selected PDFs get it.
- **Cancel** – the changes are discarded.

**Selecting and removing:** ⌘-click adds a file to the selection, ⇧-click selects a range. The trash button
in the toolbar (or ⌫) removes the selected files from the queue, with no selection the whole queue – always
after confirmation. Files on disk and results are not deleted. Drag the handle between the panels to resize
them (double-click resets the widths); hovering shows the full file name.

### Loading and exporting presets

Presets can be moved between computers as **`.pdfcpreset`** files:

- **Export** – the **⋯** menu next to the preset or **File › Export Preset…** (⇧⌘E). The file name becomes
  the preset name. All own presets can be exported at once, too.
- **Load** – **File › Load Preset…** (⇧⌘I), or **drop the file anywhere on the app window** (or on the Dock
  icon). The preset is saved with the others; an own preset with the same name is replaced.
- **Show presets** – the **⋯** menu or **File › Show Presets** (⇧⌘P) opens the folder
  `~/Library/Application Support/PDFXCert/Předvolby` in Finder. Every own preset is one `.pdfcpreset` file there
  and **the file name is the preset name**. In Finder you can **delete** presets (delete the file), **add** them
  (drop a file into the folder) and **rename** them – the app picks up the changes right away. A file with several
  presets (export all) is split into separate files once it is in the folder. Built-in presets are not in the folder.
  A preset deleted in the app goes to the Trash.
- The digital ID and signing password are never exported. Paths that don't exist on another Mac (custom ICC
  profile, output folder) are replaced with defaults on load.

### Presets from a table (also with Claude)

The **⋯ › Export reference for a preset table…** menu creates a folder with three files: `podklady.json`
(every preset setting of **this version** of the app – keys, types, ranges, allowed values, output
conditions), the `make_presets.py` script and the `NAVOD.md` guide (in Czech).

- **With Claude:** attach the table (e.g. printers with links to their PDF specifications) and these three
  files to a new conversation. Following the guide, Claude goes through the links, prepares a review table
  with sources and, once you approve it, creates the presets.
- **Without AI:** `python3 make_presets.py table.xlsx --schema podklady.json` (`--template template.xlsx`
  creates an empty template).
- Drop the resulting `_vsechny_predvolby.pdfcpreset` onto the app window – all presets are loaded.
- **After updating the app**, export the reference again – it will include new settings. Presets created
  earlier stay valid (missing settings get default values).

### Output intent and ICC profile check

The left panel has an **Output intent** card with the **ICC profile** menu:

- **Printing conditions** (FOGRA39, FOGRA51…) – the condition is checked: a PDF with any profile of the
  same condition passes (e.g. ISO Coated v2 as well as Coated FOGRA39).
- **Profiles on this Mac** – all CMYK profiles installed in ColorSync and in the Adobe folders
  (`/Library/Application Support/Adobe/Color/Profiles` and `Recommended`), or **Choose file…**. With a
  specific profile **the exact profile in the PDF is checked**: the output intent must contain the same
  profile (same ICC profile ID) or a profile with the same description. A different profile = error
  *different ICC profile* (with CMYK conversion on, the data are converted); a match is recorded as
  information. PDFs without an output intent get the chosen profile.
- A profile matching a known condition (e.g. *Coated FOGRA39*) gets its registered labels; any other profile
  is written to the PDF/X under its own description and embedded. The output name contains the profile
  description (e.g. `_PDFX4_ISOCoatedv2300ECI`).
- A preset stores the path to the profile; on another Mac a profile with the same file name is used.

### Euroscale Coated v2

The **Euroscale Coated v2** printing condition uses the Adobe profile *EuroscaleCoated.icc* (350 % total ink
coverage, bright white coated stock). The profile is not shipped with the app – it is installed with Adobe
applications (InDesign, Photoshop, Illustrator) and the app finds it on its own. If your Mac doesn't have it,
put the file in `~/Library/ColorSync/Profiles` or choose it as a custom ICC profile in the Settings. The
condition is not in the ICC registry, so the profile is always embedded in the PDF/X.

### When the output PDF is not created

With **missing or insufficient bleed** (artwork does not extend far enough beyond the trim, or the PDF
has a smaller bleed set than required) or **fonts not embedded**, the output PDF is never created – only the certificate describing the error. Other errors
block the output only when *Don't create PDF on errors* is on.

### PDF/X versions

A regular PDF is converted to the chosen standard. A file that already is PDF/X of a different version
(e.g. PDF/X-4 while PDF/X-1a is selected) is **not converted** – the app reports an error and creates only
the certificate. Choose the standard that matches the file, or export the file from your DTP application
in the required version.

### Total ink coverage (TAC) tolerance

Coverage just above the limit is not an error: within the tolerance (default **+5 %**, e.g. up to 335 %
with a 330 % limit) it is only recorded as information, even on a large area. Measuring on a raster varies
by a few percent at edges, in gradients and after colour conversion, and such a difference is negligible in
print. Above the limit + tolerance the size of the area decides, as a **percentage of the measured page area**
(setting *TAC error above … % of area*, default **0.01 %**): a larger area = error, smaller = warning. The
percentage works the same for A4 (0.01 % ≈ 6 mm²) and a 3 × 4 m billboard (≈ 1,200 mm²). Sensible range
0.00–1.00 %: 0 = error at any area, 0.01 % regular print, 0.05–0.1 % large format. Set the
tolerance next to TAC in the left panel (0 = exact limit). Limit + tolerance never exceeds 400 % (with a 398 %
limit the tolerance is at most 2 %).

When coverage reports nothing else (no error, no tolerance note), the information includes a summary, e.g.
*Max. coverage 371 % (page 1) · limit 330 % + tolerance 5 % = 335 %*; the page preview shows the limit with
tolerance too. The coverage map marks areas above limit + tolerance in magenta.

The share of the area above the limit is shown wherever coverage exceeds it: in the finding (error, warning
and the tolerance note, e.g. *Coverage up to 333 % – above the 330 % limit on 0.1465 % of the area (91.4 mm²),
but within the +5 % tolerance*), in the page list of the result (red = error, orange = warning, grey = within tolerance; the pages follow
the All / Errors / Warnings / Info filter like the findings), in the page preview header, in the report and next to the page previews in the certificate.

### Optional checks and fixes

More functions can be turned on in Settings (they are off by default):

- **Inspection:** technical inks (die cut, varnish, white…) – not counted in ink coverage and not
  converted; minimum printable dot; black check on large areas; text as outlines (live text within
  the trimmed size is an error and no PDF is created, information outside the trim is not checked); safe
  zone at the trim; white (reversed) text and lines; hidden content (invisible text, objects outside the
  page, hidden layers); blank pages, page count and orientation.
- **Conversion:** CMY greys to K only; merging spot colours with the same name (PANTONE 185 C =
  Pantone 185C); overprint fixes (white, black text and lines, colour objects); deriving a missing
  TrimBox from crop marks or from the file name; downsampling high-resolution images; **upsampling
  images below the minimum** – images below the resolution error threshold are resampled exactly to it
  (adds no detail, only meets the printer's requirement; the report and certificate say so). Photos
  bicubically; indexed, 1-bit, masks and spot colours by nearest neighbour (palette and values kept);
  inline images are turned into regular ones. Check and upsampling allow 0.5 ppi (299.6 ppi = 300 ppi).
- **Output intent:** the PDF/X output intent labels are standardised according to the ICC registry (e.g.
  “FOGRA39” instead of InDesign's “Coated FOGRA39 (ISO 12647-2:2004)”) – on by default, the profile is unchanged.

## Speed

The inspection uses all cores of the Mac: pages are rasterised and measured concurrently, the overprint
map is computed only for pages with overprint and the comparison with the original runs alongside the
coverage measurement. The inspection result, previews and certificate are the same as before – only the
speed changes. The number of concurrent pages follows the Mac's memory (large format can take several GB
per page), so a single-page billboard speeds up less than a multi-page brochure. The PDF/X conversion
itself runs on one core.

## Verification in Adobe Acrobat Pro (optional)

Turn on **Verify in Acrobat** (or use the button next to a processed file) – Acrobat Preflight checks the
file and the result is added to the certificate. On first use macOS asks whether PDF certifikát may
control Acrobat – confirm with **OK** (or System Settings › Privacy & Security › Automation).

## Digital signature (optional)

Turn on **Digitally sign** and in Settings on the **Signature** tab choose your digital ID from Acrobat
(a .p12/.pfx file), enter the password and click **Check password**. The password can be stored in the
macOS Keychain. On first use (and after an update) macOS may ask for Keychain access – confirm with
**Always Allow**. On every Mac the digital ID of the logged-in user is used.

## Uninstall

Drag **PDF certifikát** from Applications to the Trash. To remove the settings as well, delete the folder
`~/Library/Application Support/PDFXCert`.
