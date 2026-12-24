<p align="center"><img src="ArcStack.png" width="92" alt="ArcStack"></p>

<h1 align="center">ArcStack</h1>

<p align="center">A Windows archive manager built with Rust.</p>
<p align="center"><a href="https://github.com/nothoov/ArcStack/releases/latest"><strong>Download the latest release</strong></a></p>

![ArcStack browsing a RAR archive with an image preview in dark mode](Desktop.png)

## Install on Windows

Choose the **x64 setup** executable for a per-user installation with optional Explorer shortcuts. For a portable copy, extract the **Windows x64 ZIP** and open **arcstack-desktop.exe**. Both include the **arcstack.exe** command-line tool.

ArcStack runs on Windows 10 and 11 x64. The desktop app requires the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). The Windows binaries are unsigned. You can compare the downloaded file with the SHA-256 checksums on its release page.

## Working with archives

- Press **Ctrl+N** to create an archive. Choose **ArcStack (.arc)**, ZIP, 7z, RAR or one of the TAR and single-file compression formats.
- To protect an .arc archive, turn on encryption and enter your password twice. This protects contents, file names, folders and the archive comment. Save your password in a safe place. It cannot be reset.
- Use **ARC options** for solid compression, adaptive filters, Windows metadata and recovery settings. Default .arc files work with 0.7.0. Use ArcStack 0.10.0 for all options. You can also create a self-extracting Windows copy.
- Create RAR5 archives with optional encrypted names, solid compression, split volumes and recovery data. Both editions create, browse, test, extract and repair RAR files without a separate WinRAR installation.
- Open a single ARC, ZIP, 7z or RAR archive to add, rename or remove entries. ArcStack keeps an original backup when you edit. ARC and RAR also support keeping previous versions inside the archive.
- Press **Alt+B** for full or differential backups. Press **Alt+I** in an archive to export a report or verify checksums.
- Press **Space** to preview a file, **Ctrl+F** to filter names or **Ctrl+Shift+F** to search file contents. Select several archives to extract or test them together.

**Ctrl+O** opens an archive. **Ctrl+L** edits the location. **Alt+X** opens extraction options and **Alt+T** tests integrity.

## Repair an archive

Press **Alt+R**, choose the damaged file and select an output folder. ArcStack can repair an ARC or RAR archive even when it will not open, provided enough recovery data survives. Protected archives require the original password. ArcStack verifies the recovered copy and keeps the original files.

For a split set, select a surviving part. Keep the matching **.arv** files beside ARC parts. Each recovery volume can restore one missing or damaged part when enough data survives. Keep matching **.rev** files beside split RAR archives. If recovery data is unavailable, ArcStack can also salvage intact files from supported ZIP and RAR archives. Protected archives require the password. Check for missing files before discarding backups.

## Updates

ArcStack checks the latest stable release here. You can turn off startup checks in **Settings → About & updates**. Setup runs only after confirmation and verification of the download against GitHub’s release metadata.

This repository hosts Windows downloads and release information. GitHub’s automatic source archives contain only this page and its images. Choose the labeled setup executable or Windows x64 ZIP to get the app.
