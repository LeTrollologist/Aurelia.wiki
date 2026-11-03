# Installation

*Set up the studio on your machine.*

## Supported platform

The validated desktop runtime is **Windows 10 / 11, x86-64**. The application host uses Win32 and GDI. The internal core, renderer, I/O, and UI crates are separated from that host, but this does not mean a Linux or macOS desktop build is currently available.

## Choose a distribution

### Installer

1. Open the [Aurelia Releases](https://github.com/LeTrollologist/Aurelia/releases) page.
2. Download the latest `Aurelia-Setup-<version>.exe`.
3. Run the installer. It installs per-user under `%LOCALAPPDATA%\Programs\Aurelia`.
4. Choose whether to register `.aur` and legacy `.hcv` project associations.
5. Launch Aurelia from the Start menu.

The installer is designed to run without administrator privileges or a UAC prompt.

Silent installation:

```powershell
.\Aurelia-Setup-<version>.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART
```

### Portable archive

1. Download the latest `Aurelia-v<version>-win64.zip`.
2. Extract it:

```powershell
Expand-Archive -Path .\Aurelia-v<version>-win64.zip -DestinationPath .\Aurelia
```

3. Run `Aurelia\aurelia.exe`.

The portable distribution does not require the installer. Application preferences and recovery data are still stored under `%LOCALAPPDATA%\Aurelia`.

### Build from source

Prerequisites:

- Windows 10 / 11, 64-bit
- Rust toolchain; Rust 1.80+ is the documented baseline, while the repository README records the toolchain used for its current release
- Git

```powershell
git clone https://github.com/LeTrollologist/Aurelia.git
cd Aurelia
cargo test --workspace
cargo run --release -p aurelia-app
```

For a release-grade local check, use the repository's `make check` workflow.

## Verify a release

Every release includes `SHA256SUMS.txt`. Verify the downloaded archive or installer against the published manifest before use. See [Release Integrity](Release-Integrity).

## Application data

Aurelia stores preferences and autosave/recovery data under:

```text
%LOCALAPPDATA%\Aurelia
```

Project files and exported artwork are written to locations you choose.

## Updating

Download the newer release from GitHub. Aurelia does not perform background update checks. The application is offline by design.

## Uninstalling

Use Windows' installed-apps interface to remove the installer distribution. The portable archive can be removed by deleting its extracted directory. Review any project files you created separately; they are not application cache.
