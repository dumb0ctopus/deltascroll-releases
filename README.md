<div align="center">
  <img src="windows-tour/icon.png" width="84" alt="">
  <h1>DeltaScroll for Windows</h1>
  <p><strong>One library for your books, PDFs, comics and manga.</strong><br>
  Read or listen offline. Free, with no ads or account required.</p>
  <p><a href="https://github.com/dumb0ctopus/deltascroll-releases/releases/latest/download/DeltaScroll-windows-x64-setup.exe"><img src="windows-tour/download.svg" width="260" alt="Download for Windows (x64)"></a><br>
  <small>Windows 10 and 11 · 64-bit · <a href="https://github.com/dumb0ctopus/deltascroll-releases/releases/latest">Release notes</a></small></p>
  <p><a href="https://apps.microsoft.com/detail/9mz2wwznfk00">Microsoft Store</a>　 ·　 <a href="https://play.google.com/store/apps/details?id=com.deltascroll.app">Android</a>　 ·　 <a href="https://www.deltascroll.com">Web reader</a>　 ·　 <a href="#help">Help</a></p>
</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="windows-tour/05-shelves.png">
  <img src="windows-tour/01-library.png" width="100%" alt="DeltaScroll library with book covers and reading progress">
</picture>

## Take a closer look

Select any screenshot to see it at full size.

| [![Pride and Prejudice in the reader](windows-tour/02-reader.png)](windows-tour/02-reader.png) | [![Fire theme and typography controls](windows-tour/04-settings.png)](windows-tour/04-settings.png) |
| :--- | :--- |
| **Settle into a chapter**<br>Keep your place as you switch between tabs. | **Make the page yours**<br>Choose a theme, font, size and line spacing. |
| [![Favourite books in the Moonrise theme](windows-tour/03-favourites.png)](windows-tour/03-favourites.png) | [![Gothic novels on a custom shelf](windows-tour/05-shelves.png)](windows-tour/05-shelves.png) |
| **Find your next read**<br>Filter favourites by reading progress. | **Build your own shelves**<br>Group books by genre, project or mood. |

## Reading in DeltaScroll

<details open>
<summary><strong>Books, PDFs, comics and manga</strong></summary>

- **Bring your own books.** Open files from File Explorer. DeltaScroll supports EPUB, DRM-free Kindle files (MOBI, AZW and AZW3), Word documents (DOCX), FB2, RTF, ODT, plain text and Markdown. Conversion happens on your PC.
- **Read PDFs two ways.** Keep the original layout or switch to text that fits the window. PDF bookmarks become a table of contents.
- **Read comics and manga.** Open CBZ, CBR, RAR, CB7 and CBT files up to 3 GB. Fit a page to the window or its width, adjust the picture and switch to right-to-left reading.

</details>

<details>
<summary><strong>Offline narration, notes and free classics</strong></summary>

- **Listen offline.** Choose a voice and speed, then follow the highlighted text as you listen. For PDFs, switch to Text first. Read-aloud needs readable text.
- **Make reading comfortable.** Adjust the font, spacing and theme. Keep several books open in tabs and pick up where you left off.
- **Study and organise.** Search your library or a book, look up words, highlight in six colours, add notes and bookmarks, and organise books with shelves and favourites.
- **Discover free classics** from Standard Ebooks, Project Gutenberg and Wikisource.


</details>

## Setup and privacy

<details>
<summary><strong>How do I install and update DeltaScroll?</strong></summary>

Download [the Windows installer](https://github.com/dumb0ctopus/deltascroll-releases/releases/latest/download/DeltaScroll-windows-x64-setup.exe), run it and open DeltaScroll from the Start menu. The app checks for updates automatically.

This repository hosts Windows installers. The source code isn't published here.

| File | Purpose |
| --- | --- |
| `DeltaScroll-windows-x64-setup.exe` | Windows installer. This is the only file you need to download. |
| `DeltaScroll_<version>_x64-setup.exe.sig` | Signature used to verify the update |
| `latest.json` | Version and download information for the updater |

</details>

<details>
<summary><strong>Where are my books and backups stored?</strong></summary>

Your library stays on your PC.

Save a backup locally or connect Google Drive for optional backups and sync between devices. Drive backups and sync require a Google account and upload library data to Drive.

A full backup file is an **unencrypted ZIP archive** that can contain your books, notes, highlights and reading positions. Keep it somewhere private. For folder-based library backups, keep the dated backups and the accompanying books folder together.

[![Local, Google Drive and ZIP backup options](windows-tour/06-backups.png)](windows-tour/06-backups.png)

</details>

## Credits

- French voice trained on [The SIWIS French Speech Synthesis Database](https://doi.org/10.7488/ds/1705), Yamagishi, Honnet, Garner and Lazaridis, University of Edinburgh, 2017 (CC BY 4.0)
- [CMU Pronouncing Dictionary](https://github.com/cmusphinx/cmudict), Copyright (C) 1993-2015 Carnegie Mellon University (BSD 2-clause)
- [PDFium](https://pdfium.googlesource.com/pdfium/), Copyright 2014 The PDFium Authors (BSD 3-clause)
- RAR reading ported from [libarchive](https://www.libarchive.org), Copyright (c) 2003-2007 Tim Kientzle, (c) 2011 Andres Mejia, (c) 2018 Grzegorz Antoniak (BSD 2-clause)
- [Mammoth](https://github.com/mwilliamson/mammoth.js), Copyright (c) 2013 Michael Williamson (BSD 2-clause)

Full licence texts are installed with the app.

## Help

Read the [guide](https://www.deltascroll.com/guide) or email [deltascrollapp@gmail.com](mailto:deltascrollapp@gmail.com). To report a problem, choose **Help → Report a bug** in the Windows app.
