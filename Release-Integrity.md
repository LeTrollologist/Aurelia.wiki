# Release Integrity

Aurelia releases are built and packaged locally. The project intentionally does not rely on GitHub Actions for its release pipeline.

## Published artifacts

The release process documents these distribution artifacts:

- Windows x86-64 ZIP archive.
- Windows x86-64 VPack archive.
- Publisher public key.
- SHA-256 checksums.
- Release notes.
- Security audit summary and VirusTotal summary.

## Verify a ZIP checksum

On Windows, use `certutil`:

```powershell
certutil -hashfile aurelia-v2.0.0-windows-x86_64.zip SHA256
```

Compare the output with the corresponding value in `SHA256SUMS.txt`.

## Verify a VPack archive

```powershell
vpack test aurelia-v2.0.0-windows-x86_64.vpack
```

The VPack verification path checks CRC-32 integrity and the Ed25519 digital signature.

## Release pipeline

The local release script is:

```powershell
python scripts/pipeline.py v2.0.0 --no-publish
```

This builds, tests, audits, packages, and signs without publishing. The full publishing pipeline is documented in [`RELEASE_PROCESS.md`](https://github.com/LeTrollologist/Aurelia/blob/main/RELEASE_PROCESS.md).

## VirusTotal

The release process supports VirusTotal scanning. An API key can be supplied through `VIRUSTOTAL_API_KEY`; without one, the pipeline generates VirusTotal GUI permalinks based on SHA-256 digests.

A VirusTotal result is an additional scan signal, not a mathematical guarantee that a binary is harmless.
