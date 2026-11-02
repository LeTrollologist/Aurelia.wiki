# Installation

Aurelia v2.0.0 is distributed as a portable Windows application. It does not require a conventional installer.

## System requirements

- Windows 10 or Windows 11
- 64-bit x86-64 system
- Rust 1.80+ only if building from source
- VPack Archiver only if choosing the `.vpack` distribution

The current application host is Win32 + GDI. Linux and macOS are not validated runtime targets.

## Download a release

Open the [Aurelia Releases page](https://github.com/LeTrollologist/Aurelia/releases/latest) and download one of the Windows x86-64 packages.

### Option A: ZIP package

1. Download `aurelia-v2.0.0-windows-x86_64.zip`.
2. Extract it with Windows Explorer, or run:

```powershell
Expand-Archive -Path .\aurelia-v2.0.0-windows-x86_64.zip -DestinationPath .\Aurelia
```

3. Open the extracted folder and run `aurelia.exe`.

### Option B: VPack package

1. Download `aurelia-v2.0.0-windows-x86_64.vpack` and `aurelia-publisher.pub` from the release.
2. Extract the archive:

```powershell
vpack extract aurelia-v2.0.0-windows-x86_64.vpack
```

To choose an output directory:

```powershell
vpack extract aurelia-v2.0.0-windows-x86_64.vpack -o .\Aurelia\
```

3. Optionally verify package integrity and signature:

```powershell
vpack test aurelia-v2.0.0-windows-x86_64.vpack
```

4. Run `aurelia.exe`.

## Build from source

Install the Rust toolchain, clone the repository, and build the application:

```powershell
git clone https://github.com/LeTrollologist/Aurelia.git
cd Aurelia
cargo test --workspace
cargo run --release -p aurelia-app
```

The release README recommends Rust 1.80 or newer. The v2.0.0 release was built and verified with rustc 1.98.0.

## Updating

Aurelia does not check for updates in the background. Download new versions from the official [GitHub Releases](https://github.com/LeTrollologist/Aurelia/releases) page. Review the release notes before replacing an existing copy.
