# Datrix releases

Downloads for **Datrix**, a cross-platform database client. This repository contains release files only; it is
not the source code.

## Download

Get the latest build from the [Releases](../../releases/latest) page.

| Platform | File |
|---|---|
| Windows (x64) | `datrix-<version>-windows-x64-setup.exe` (installer) or `datrix-<version>-windows-x64.zip` (portable) |
| macOS (Apple silicon) | `datrix-<version>-macos-arm64.dmg`, then drag Datrix to Applications |
| Linux (x64) | `datrix-<version>-linux-x86_64.AppImage` (`chmod +x`, then run) or `datrix-<version>-linux-x64.tar.gz` |

Early builds are **not code-signed**, so Windows SmartScreen and macOS Gatekeeper will warn the first time.
On macOS, right-click the app and choose **Open**.

## Drivers and plugins

Only SQLite is built in. Other databases (PostgreSQL, MySQL/MariaDB, ODBC, JDBC) are plugins that Datrix
downloads from this repository's latest release (`catalog.json`, signed with Datrix's release key). You do not
need to download them by hand: pick a database in **New connection** and Datrix offers to install the driver.

Datrix checks the catalog signature and each file's SHA-256 before it runs anything.

## Problems and requests

Open an [issue](../../issues) and include your OS, the Datrix version (shown in the window title and installer
file name), and the database you were connecting to. Never paste passwords or connection strings with
passwords.

## License

The Datrix application is distributed as binaries under its own license terms (to be published here with the
first release). Third-party components and their notices are listed in `THIRD_PARTY.md`, which ships with every
download.
