<p align="center"><img src="ArcStack.png" width="92" alt="ArcStack"></p>

<h1 align="center">ArcStack</h1>

<p align="center">A Windows archive manager built with Rust.</p>
<p align="center"><a href="https://github.com/nothoov/ArcStack/releases/latest"><strong>Download the latest release</strong></a></p>

![ArcStack browsing a RAR archive with an image preview in dark mode](Desktop.png)

## Install on Windows

Choose the **x64 setup** executable for a per-user installation with optional Explorer shortcuts. For a portable copy, extract the **Windows x64 ZIP** and open **arcstack-desktop.exe**. Both include the **arcstack.exe** command-line tool.

ArcStack runs on Windows 10 and 11 x64. The desktop app requires the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). The Windows binaries are unsigned. You can compare the downloaded file with the SHA-256 checksums on its release page.

## Working with archives

- Create ZIP, 7z, RAR, TAR, TAR.GZ, TAR.ZST, GZ and ZST archives. ZIP, 7z and RAR support AES-256 password protection.
- Create compressed RAR5 archives with a 5% recovery record. RAR creation, repair, browsing, testing and extraction are built into both editions. No separate WinRAR installation is required.
- Select files in a folder or drop them onto the app to compress them. Use the archive filters to find files, folders and encrypted entries.
- Preview text and images before extracting. Keep working while jobs run in the background.
- Choose light, dark or soft gray appearance and adjust list density in Settings.

**Ctrl+O** opens an archive. **Ctrl+L** edits the location. **Ctrl+F** searches. **Alt+A** creates an archive, **Alt+X** opens extraction options and **Alt+T** tests integrity.

## Repair a RAR file

Press **Alt+R**, choose a damaged RAR and select an output folder. You can start repair even when the archive won’t open. ArcStack verifies the recovered copy and keeps the original unchanged. Protected archives require the original password and usable recovery data.

For unencrypted archives without enough recovery data, ArcStack can rebuild a copy from verified files. Check for missing files before discarding backups. Repair supports single-volume archives. RAR creation and extraction support up to 4 GiB per file, and rebuilding without recovery data supports up to 512 MiB per file.

## Updates

ArcStack checks the latest stable release here. You can turn off startup checks in **Settings → About & updates**. Setup runs only after confirmation and verification of the download against GitHub’s release metadata.

This repository hosts Windows downloads and release information. GitHub’s automatic source archives contain only this page and its images. Choose the labeled setup executable or Windows x64 ZIP to get the app.
