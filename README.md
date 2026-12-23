<p align="center"><img src="ArcStack.png" width="92" alt="ArcStack"></p>

<h1 align="center">ArcStack</h1>

<p align="center">A Windows archive manager built with Rust.</p>
<p align="center"><a href="https://github.com/nothoov/ArcStack/releases/latest"><strong>Download the latest release</strong></a></p>

![ArcStack browsing a ZIP with an image preview in dark mode](Desktop.png)

## Install on Windows

Choose the **x64 setup** executable for a per-user installation with optional Explorer shortcuts. For a portable copy, extract the **Windows x64 ZIP** and open **arcstack-desktop.exe**. Both include the **arcstack.exe** command-line tool.

ArcStack runs on Windows 10 and 11 x64. The desktop app requires the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). The Windows binaries are unsigned. You can compare the downloaded file with the SHA-256 checksums on its release page.

## Working with archives

- Create ZIP, 7z, TAR, TAR.GZ, TAR.ZST, GZ and ZST archives. Choose ZIP or 7z for AES-256 encryption.
- Open, preview, test and extract RAR archives directly in ArcStack. With [WinRAR](https://www.rarlab.com/download.htm) installed, you can also **create RAR files** with a 5% recovery record and **repair damaged RAR files**.
- Select files in a folder or drop them onto the app to compress them. Use the archive filters to find files, folders and encrypted entries.
- Preview text and images before extracting. Pause, resume or cancel a long job, or keep working while it runs in the background.
- Choose light, dark or soft gray appearance and adjust list density in Settings.

**Ctrl+O** opens an archive. **Ctrl+L** edits the location. **Ctrl+F** searches. **Alt+A** creates an archive, **Alt+X** opens extraction options and **Alt+T** tests integrity.

## Repair a RAR file

Press **Alt+R**, choose a damaged RAR and select an output folder. You can start repair even if the archive won’t open. ArcStack uses WinRAR’s Rar.exe to save a separate copy and checks the result. The original stays untouched. Recovery depends on the damage and the available recovery data. Check the recovered files before discarding any backups.

## Updates

ArcStack checks the latest stable release here. You can turn off startup checks in **Settings → About & updates**. Setup runs only after confirmation and verification of the download against GitHub’s release metadata.

This repository hosts Windows downloads and release information. GitHub’s automatic source archives contain only this page and its images. Choose the labeled setup executable or Windows x64 ZIP to get the app.
