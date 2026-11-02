# Frequently Asked Questions

## Is Aurelia a vector editor?

No. Aurelia is documented as a raster illustration and animation studio.

## Does Aurelia work offline?

Yes. The published privacy policy describes the application as fully offline, with no telemetry or outbound network requests during normal operation.

## Is Linux or macOS supported?

Not by the current desktop application host. Windows 10/11 x86-64 is the validated target. Cross-platform support is deferred.

## Can I open old Hollow Canvas projects?

Aurelia v2.0.0 can read legacy `.hcv` project versions 2 through 5. New projects use `.aur`.

## Does Aurelia support animation?

Yes. It includes a frame timeline with playback, FPS adjustment, looping, frame operations, and onion skinning. GIF and PNG-sequence workflows are documented.

## Can I export MP4 or animated WebP?

Not in the documented v2.0.0 release. Those formats are listed as deferred roadmap items.

## Does Aurelia use the GPU?

The current desktop rendering path is a software renderer presented through Win32 + GDI. The README describes zero-allocation rendering and 60+ FPS viewport interaction; it does not describe a GPU-backed rendering requirement.

## Does Aurelia send crash reports?

No. The privacy policy states that Aurelia does not transmit crash logs or diagnostic reports.

## Where can I report a bug?

Open an issue in the [Aurelia GitHub repository](https://github.com/LeTrollologist/Aurelia/issues). Include the Aurelia version, Windows version, steps to reproduce, and relevant project details. Do not attach private artwork unless you are comfortable sharing it.
