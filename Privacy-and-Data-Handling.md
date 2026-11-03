# Privacy and Data Handling

*Your artwork stays yours.*

Aurelia is designed as a local-first desktop application.

## No telemetry

The repository privacy policy states that Aurelia does not collect or transmit:

- Personal information
- Usage statistics
- Diagnostic reports
- Crash logs
- Analytics or tracking data

## Offline operation

Aurelia does not initiate outbound network requests during normal application use. It does not connect to remote servers or use cloud storage integrations.

Updates are obtained manually from the official GitHub Releases page.

## Local file access

The application accesses files to fulfil user-initiated actions, including:

- Opening projects or images.
- Saving project files.
- Exporting artwork.
- Loading reference images.

The privacy policy states that Aurelia does not scan or index files outside the directories selected by the user.

## Local application data

Preferences and autosave/recovery information are stored under:

```text
%LOCALAPPDATA%\Aurelia
```

Project files and exports remain at the paths selected by the user.

## Third-party services

The privacy policy states that the application does not include analytics SDKs, advertising networks, tracking pixels, or cloud storage integrations.

## Security boundary

Offline operation reduces network exposure, but it does not make every file safe. Only open files from sources you trust. Keep Windows and your system libraries updated.

## Official policy

See the repository's [PRIVACY.md](https://github.com/LeTrollologist/Aurelia/blob/main/PRIVACY.md) for the maintained policy text.
