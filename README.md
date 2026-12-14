# DeltaScroll for Windows

DeltaScroll is a free e-book reader. It keeps your library on your own computer, reads aloud with natural voices that run offline, and needs no account. There are no ads.

This repository holds the Windows installers. The source code isn't published here.

## Download

Get **`DeltaScroll-windows-x64-setup.exe`** from the [latest release](https://github.com/dumb0ctopus/deltascroll-releases/releases/latest).

- Windows 10 or 11, 64-bit
- Run the installer, then open DeltaScroll from the Start menu
- The app updates itself when a new version comes out

DeltaScroll is also on the [Microsoft Store](https://apps.microsoft.com/detail/9mz2wwznfk00), [Google Play](https://play.google.com/store/apps/details?id=com.deltascroll.app) and [the web](https://www.deltascroll.com).

## What it does

- Opens EPUB, Kindle (MOBI, AZW3), Word, FB2, RTF, ODT and text files, converting them into books on your PC. Nothing is uploaded
- Reads PDFs as text that fits the window or as their original pages, and turns their bookmarks into contents
- Reads comics (CBZ, CBR, RAR, CB7 and CBT, up to 3 GB) page by page, with Fit page, Fit width and picture settings. Manga reads right to left
- Opens books straight from File Explorer with a double-click
- Reads aloud with natural voices, offline, highlighting each line as it's spoken
- Highlights in six colours, notes and bookmarks
- Shelves, favourites, and search across your library and inside your books
- Free classics from Standard Ebooks, Project Gutenberg and Wikisource
- Backups to a file or to Google Drive, with optional sync between your devices

## Backups

A backup file is an ordinary, unencrypted ZIP. It can hold your books, notes, highlights and reading positions, so keep it somewhere safe.

## Files in each release

| File | What it is |
| --- | --- |
| `DeltaScroll-windows-x64-setup.exe` | The installer. This is the one to download |
| `DeltaScroll_<version>_x64-setup.exe.sig` | Signature the app uses to check an update before installing it |
| `latest.json` | Tells the app which version is newest |

## Credits

These parts of DeltaScroll ask to be credited wherever it is handed out:

- French voice: trained on [The SIWIS French Speech Synthesis Database](https://doi.org/10.7488/ds/1705), Yamagishi, Honnet, Garner and Lazaridis, University of Edinburgh, 2017 (CC BY 4.0)
- [CMU Pronouncing Dictionary](https://github.com/cmusphinx/cmudict), Copyright (C) 1993-2015 Carnegie Mellon University (BSD 2-clause)
- [PDFium](https://pdfium.googlesource.com/pdfium/), Copyright 2014 The PDFium Authors (BSD 3-clause)
- RAR reading ported from [libarchive](https://www.libarchive.org), Copyright (c) 2003-2007 Tim Kientzle, (c) 2011 Andres Mejia, (c) 2018 Grzegorz Antoniak (BSD 2-clause)
- [Mammoth](https://github.com/mwilliamson/mammoth.js), Copyright (c) 2013 Michael Williamson (BSD 2-clause)

The full licence texts, for these and every other open-source part, are installed with the app.

## Help

See the [guide](https://www.deltascroll.com/guide) or email jesuloluwa.deltascroll@gmail.com.
