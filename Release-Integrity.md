# Release Integrity

*Know what you downloaded.*

Aurelia distributes a Windows installer and a portable archive. Releases include a SHA-256 manifest.

## Release assets

The release process produces:

- `Aurelia-Setup-<version>.exe`
- `Aurelia-v<version>-win64.zip`
- `SHA256SUMS.txt`
- Release notes and local release records

## Verify hashes

From PowerShell, calculate the hash of a downloaded file:

```powershell
Get-FileHash .\Aurelia-v<version>-win64.zip -Algorithm SHA256
```

Compare the resulting hash with the matching entry in `SHA256SUMS.txt`.

Repeat for the installer if you downloaded it.

A matching SHA-256 hash confirms that the file matches the published manifest. It does not independently prove who built the file or that the source code is free of defects.

## Release pipeline

The repository documents a staged local release pipeline:

1. Preflight
2. Version
3. Build
4. Test
5. Package
6. Verify
7. Publish
8. Ship

The pipeline records asset hashes and test summaries. It checks packaged artifacts before publication.

## Local release engineering

The release process is run on the maintainer's machine. GitHub hosts source and release artifacts; it is not the build runner.

## Signing status

VPack packaging and Ed25519 signing were retired in the v2.1.0 roadmap entry. The current release model uses a portable archive, installer, and SHA-256 manifest. The roadmap also identifies code-signing certification as deferred work.

## Official sources

- [GitHub Releases](https://github.com/LeTrollologist/Aurelia/releases)
- [Release Process](https://github.com/LeTrollologist/Aurelia/blob/main/RELEASE_PROCESS.md)
- [Security Policy](https://github.com/LeTrollologist/Aurelia/blob/main/SECURITY.md)
