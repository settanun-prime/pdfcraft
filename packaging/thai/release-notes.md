# pdfคับ

pdfคับ is an unofficial Thai edition of PdfCraft, based on PdfCraft by the ArtCraft team. It is not made or
endorsed by them.

## What is different

- Thai text shows in the interface, in file names and in search boxes, using Thai fonts already
  installed on your computer.
- Add Text and Edit Text write Thai into a PDF with Sarabun or Noto Sans Thai when one of them is
  installed (both are open fonts). PDFs that do not embed a Thai font are shown with an installed
  Thai font.
- Scan & OCR reads Thai as well as English, on your own computer. A scanned page becomes searchable
  and its text can be copied; the picture of the page stays as it was. Thai is read with the
  OpenThai 2.2 OCR recognition model.
- No community card, no Discord button and no ArtCraft logos. The app icon is our own: the word pdfคับ on a red page.

## Downloads

- Mac (Apple silicon): the `.dmg` to install, or the `-portable.zip` to run from any folder.
- Windows (x64): the `.exe`, with a text file of the licences that go with it, or the
  `-portable.zip` to run from any folder.

The portable zips hold a folder with the program and a `portable.txt`: while that file is there,
settings and the OCR models stay in a `PdfCraftData` folder beside the program, so the folder can
live on a USB drive. On a Mac, move the folder once in Finder before the first run (macOS runs a
freshly downloaded app from a read-only copy, and portable mode stays off there).

These files are not signed. The first time you open them, macOS and Windows will warn you. On a
Mac, right-click the app and choose Open. On Windows, choose More info, then Run anyway.

## Known limits

- OCR makes text searchable, not editable. It can still misread letters, and tone marks on small
  print, so check names before you rely on them.
- The Windows build is made by GitHub's servers and has not been tried by hand on a Windows PC yet.
- Writing Thai into a PDF needs Sarabun or Noto Sans Thai to be installed.

## Licence

MIT OR Apache-2.0, like PdfCraft. The source is this repository at the tag of this release.
