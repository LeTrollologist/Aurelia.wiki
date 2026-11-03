# Frequently Asked Questions

## What is Aurelia?

Aurelia is a local-first digital illustration and frame-animation studio built in Rust.

## Is Aurelia free and open source?

Yes. The repository identifies the project as GNU GPL-3.0. Read the included license for the exact terms.

## Which operating systems are supported?

Windows 10 / 11, x86-64 is the validated desktop target. Linux and macOS desktop support are not currently shipped.

## Does Aurelia need an internet connection?

No. Aurelia is designed to operate offline and does not perform background update checks or transmit telemetry.

## Where are my projects stored?

At the locations you choose. Aurelia's preferences and recovery data are stored under `%LOCALAPPDATA%\Aurelia`.

## What is the native project format?

`.aur`. Legacy `.hcv` v2–v5 projects are documented as readable.

## Can I export images?

The current README lists PNG, JPEG, and WebP export. Animation workflows include GIF, PNG sequence, and sprite-sheet output.

## Does Aurelia support animation?

Yes. The timeline supports multiple frames, playback, FPS adjustment, loop playback, frame management, and onion skinning.

## Can I use a drawing tablet?

Aurelia samples Windows pointer pen input, including pressure and tilt data. Actual behaviour depends on the device and the data it provides.

## Does Aurelia support PSD?

PSD import/export is listed as deferred work in the repository roadmap. Do not assume it is supported.

## Can I use Aurelia on Linux?

Not as a validated desktop application at present. The current host uses Win32 and GDI.

## Where do I report a bug?

Use the [GitHub Issues](https://github.com/LeTrollologist/Aurelia/issues) page. Include the version, platform, and steps to reproduce.
