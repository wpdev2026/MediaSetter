# MediaSetter

**Organize. Tag. Find.**

MediaSetter is a portable Windows app for organizing photos and videos in a local catalog. Find media by date, place, keyword or person. Edit metadata, tag photos on a map and process batches while keeping your existing folder structure.

**[Download the Windows x64 beta](https://github.com/wpdev2026/MediaSetter/releases/download/v0.2.372-beta/MediaSetter-Portable-0.2.372-beta-x64.zip)** · [Release details](https://github.com/wpdev2026/MediaSetter/releases/tag/v0.2.372-beta) · [All releases](https://github.com/wpdev2026/MediaSetter/releases)

[English user guide (PDF)](./MediaSetter-User-Guide-EN-0.2.372-beta.pdf) · [Deutsches Handbuch (PDF)](./MediaSetter-Handbuch-DE-0.2.372-beta.pdf)

![MediaSetter library with a photo grid and the selected photo’s preview, ratings and keywords in the metadata pane](./screenshot_metadata.jpg)

## What you can do

- **Organize your library.** Browse grid, list, file and people views. Find media with search and filters. Group files in manual and rule-based collections.
- **Edit metadata.** Change titles, descriptions, keywords, ratings and color labels for one file or many. Reuse metadata templates and review pending changes before writing supported EXIF, IPTC and XMP fields to your files.
- **Find people.** Detect faces locally, review suggested groups and assign names. Restack detected faces to review them together.
- **Work with locations.** Assign GPS coordinates on a map and use reverse geocoding to retrieve place names from saved coordinates. Maps and place lookups use online services.
- **Process batches.** Rename files from a pattern, correct dates and times, or rotate, flip and resize supported images. Review completed, skipped and failed operations in **Activity History**.
- **Maintain your catalog.** Synchronize linked folders after external changes and back up your SQLite catalog.

## Quick start

1. Download and extract the portable ZIP, then run the included EXE. The portable Windows x64 build runs without an installer.
2. Choose **Catalog → New catalog** and select a writable location for the catalog.
3. Choose **Catalog → Add media folder …** and select a folder containing your photos or videos. To explore your library with read-only access to the originals, enable **Protect folder and contents from changes** in the import dialog.
4. Select a file to start tagging it. Use **Pending changes** to review catalog edits and **Write metadata to file** to save supported fields to writable originals. Press **F1** to open the built-in guide in English or German.

## How your files are handled

Import links your existing folders to the local SQLite catalog and leaves your originals where they are. Metadata edits can stay in the catalog until you write them to the files. File operations such as batch rename and resize act directly on originals. Catalog backups cover the catalog and its associated data. Back up your media folders separately.

Supported formats include **JPEG, TIFF, DNG, CR2, CR3, NEF, NRW, ARW, MP4 and MOV**. Available tools and writable fields depend on the format. The user guide’s appendix lists the supported fields and their read and write targets.

## More screenshots

### Geotagging

![MediaSetter media grid beside a map with controls to look up, reuse and assign locations](./screenshot_geodata.jpg)

### People view

![MediaSetter people view with groups for unnamed, named and ignored faces](./screenshot_people.jpg)

## Feedback

[Report a bug or suggest an improvement](https://github.com/wpdev2026/MediaSetter/issues). For bug reports, include the MediaSetter version, the Windows version, the file format and the steps to reproduce the issue. If available, include the relevant message from **Activity History**.
