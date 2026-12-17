# DeltaScroll for Windows

DeltaScroll is a free, ad-free reader for books, PDFs, comics and manga. Open several books in tabs, switch between original pages and adjustable text, or listen with natural voices that run offline. Your library stays on your PC. You can read without an account.

This repository hosts the Windows installers. The source code isn't published here.

## Download

**[Get the latest Windows release](https://github.com/dumb0ctopus/deltascroll-releases/releases/latest)**

On Windows 10 or 11 (x64), download **`DeltaScroll-windows-x64-setup.exe`** from the release assets. Run it, then open DeltaScroll from the Start menu. The app checks for updates automatically.

You can also get DeltaScroll from the [Microsoft Store](https://apps.microsoft.com/detail/9mz2wwznfk00), install it on [Android](https://play.google.com/store/apps/details?id=com.deltascroll.app) or [read on the web](https://www.deltascroll.com).

## What you can do

- **Bring your own books.** Open files from File Explorer. DeltaScroll supports EPUB, DRM-free Kindle files (MOBI, AZW and AZW3), Word documents (DOCX), FB2, RTF, ODT, plain text and Markdown. Conversion happens on your PC.
- **Read PDFs two ways.** Keep the original layout or switch to text that fits the window. PDF bookmarks become a table of contents.
- **Read comics and manga.** Open CBZ, CBR, RAR, CB7 and CBT files up to 3 GB. Fit a page to the window or its width, adjust the picture and switch to right-to-left reading.
- **Listen offline.** Choose a voice and speed, then follow the highlighted text as you listen. For PDFs, switch to Text first. Read-aloud needs readable text.
- **Make reading comfortable.** Adjust the font, spacing and theme. Keep several books open in tabs and pick up where you left off.
- **Study and organise.** Search your library or a book, look up words, highlight in six colours, add notes and bookmarks, and organise books with shelves and favourites.
- **Discover free classics** from Standard Ebooks, Project Gutenberg and Wikisource.

## Backups and privacy

Save a backup locally or connect Google Drive for optional backups and sync between devices. Drive backups and sync require a Google account and upload library data to Drive.

A full backup file is an **unencrypted ZIP archive** that can contain your books, notes, highlights and reading positions. Keep it somewhere private. For folder-based library backups, keep the dated backups and the accompanying books folder together.

## Release files

| File | Purpose |
| --- | --- |
| `DeltaScroll-windows-x64-setup.exe` | Windows installer. This is the only file you need to download. |
| `DeltaScroll_<version>_x64-setup.exe.sig` | Signature used to verify the update |
| `latest.json` | Version and download information for the updater |

## Credits

- French voice trained on [The SIWIS French Speech Synthesis Database](https://doi.org/10.7488/ds/1705), Yamagishi, Honnet, Garner and Lazaridis, University of Edinburgh, 2017 (CC BY 4.0)
- [CMU Pronouncing Dictionary](https://github.com/cmusphinx/cmudict), Copyright (C) 1993-2015 Carnegie Mellon University (BSD 2-clause)
- [PDFium](https://pdfium.googlesource.com/pdfium/), Copyright 2014 The PDFium Authors (BSD 3-clause)
- RAR reading ported from [libarchive](https://www.libarchive.org), Copyright (c) 2003-2007 Tim Kientzle, (c) 2011 Andres Mejia, (c) 2018 Grzegorz Antoniak (BSD 2-clause)
- [Mammoth](https://github.com/mwilliamson/mammoth.js), Copyright (c) 2013 Michael Williamson (BSD 2-clause)

Full licence texts are installed with the app.

## Help

Read the [guide](https://www.deltascroll.com/guide) or email [deltascrollapp@gmail.com](mailto:deltascrollapp@gmail.com). To report a problem, choose **Help → Report a bug** in the Windows app.
