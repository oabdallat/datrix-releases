<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/lockup-horizontal-reversed.svg">
  <img alt="Datrix" src="screenshots/lockup-horizontal.svg" height="72">
</picture>

### One fast, native window for all your databases

Browse schemas, run SQL and edit data in PostgreSQL, MySQL, SQLite, SQL Server, Oracle,<br>
Redis, Elasticsearch and more. Written in Rust. No browser engine inside.

[![Latest release](https://img.shields.io/github/v/release/oabdallat/datrix-releases?label=release&color=1b9cc6)](https://github.com/oabdallat/datrix-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/oabdallat/datrix-releases/total?color=1b9cc6)](https://github.com/oabdallat/datrix-releases/releases)
![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20Linux%20%7C%20macOS-12161c)
[![License](https://img.shields.io/badge/license-PolyForm%20Noncommercial-12161c)](LICENSE)

**[Download](#download)** · [Databases](#databases) · [Features](#features) · [Shortcuts](#keyboard-shortcuts) · [Security](#security) · [FAQ](#faq)

<img alt="Datrix showing a table in the data grid, with the schema sidebar on the left" src="screenshots/grid.png" width="100%">

</div>

## Download

Get the files from the **[latest release](https://github.com/oabdallat/datrix-releases/releases/latest)**. `<version>` is the release number, such as `0.1.0`.

| System | File | Install |
|---|---|---|
| **Windows** 10/11, x64 | `datrix-<version>-windows-x64-setup.exe` | Run it. No admin rights needed. |
| | `datrix-<version>-windows-x64.zip` | Portable: unzip and run `Datrix.exe` |
| **Debian 13+, Ubuntu 24.04+**, x64 | `datrix-<version>-linux-amd64.deb` | `sudo apt install ./datrix-<version>-linux-amd64.deb` |
| **Fedora 42+**, x64 | `datrix-<version>-linux-x86_64.rpm` | `sudo dnf install ./datrix-<version>-linux-x86_64.rpm` |
| **Other Linux** (glibc 2.39+), x64 | `datrix-<version>-linux-x86_64.AppImage` | `chmod +x` the file, then run it |
| | `datrix-<version>-linux-x64.tar.gz` | Portable: unpack and run `datrix` |
| **macOS** 11+, Apple silicon | `datrix-<version>-macos-arm64.dmg` | Drag Datrix to Applications |

> [!NOTE]
> Datrix is not code-signed yet, so your system warns you the first time.
> **Windows:** choose **More info**, then **Run anyway**.
> **macOS:** if it refuses to open, go to **System Settings > Privacy & Security** and choose **Open Anyway**.

The other files in a release (`postgres-…`, `mysql-…`, `catalog.json` and so on) are drivers. Datrix downloads them for you.

## Databases

SQLite works out of the box. For anything else, choose the database in **New connection** and Datrix offers to install its driver.

| Database | Native | JDBC | ODBC | Tested versions |
|---|:---:|:---:|:---:|---|
| SQLite | ✅ built in | | | 3 |
| PostgreSQL | ✅ | ✅ | ✅ | 11 to 18 |
| MySQL | ✅ | ✅ | ✅ | 5.7, 8.0, 8.4, 9 |
| MariaDB | ✅ | ✅ | ✅ | 10.6, 10.11, 11.4, 11.8, 12 |
| Redis / Valkey | ✅ | | | |
| Elasticsearch | ✅ | | | 7.17, 8.19, 9.5 |
| OpenSearch | ✅ | | | 1.3, 2.19, 3.10 |
| SQL Server | | ✅ | ✅ | 2017, 2019, 2022, 2025 |
| Oracle | | ✅ | ✅ | 18c, 21c, 23ai |
| ClickHouse | | ✅ | ✅ | 24.8, 25.3, 25.8, 26.3 |
| IBM Db2 | | ✅ | ✅ | 11.5, 12.1 |
| Anything else | | ✅ your jar | ✅ your driver | |

- **Native** drivers need nothing else installed.
- **JDBC** needs Java 11 or newer. If you have none, Datrix offers to download a private copy.
- **ODBC** uses the drivers installed on your system (on Linux and macOS, through unixODBC).

## Features

### Edit data without fear

Change as many cells as you like. Edits stay tinted in the grid until you **Save** or **Cancel** them together, and **Preview SQL** shows the exact statements first.

- Select blocks of cells, copy them as TSV, CSV, JSON, SQL `INSERT` or Markdown, and paste from a spreadsheet
- Filter by a cell's value, follow a foreign key to the row it points at, sort by clicking a header
- Open long values in a side panel, or see one row as a form
- Import CSV files; export results, or every row of a table, to CSV, JSON, TSV, SQL or Markdown

### Write SQL

<img alt="The SQL editor with a query and its results below" src="screenshots/sql.png" width="100%">

- Completion for your own tables and columns
- Run the statement under the cursor, the selection, or the whole script
- `EXPLAIN` in one click, and **Stop** for a query that takes too long
- Switch to manual transactions and commit or roll back yourself

### See how it fits together

<img alt="An entity-relationship diagram of a schema" src="screenshots/er.png" width="100%">

- ER diagrams drawn from your foreign keys
- A sidebar with what each database really has: views, indexes, triggers, sequences, routines, users and table sizes
- Generate `SELECT`, `INSERT`, `UPDATE`, `DELETE` and DDL from any table

### More than SQL

- **Redis and Valkey:** browse keys in folders, edit them, and use a command console that asks before it runs something like `FLUSHALL`
- **Elasticsearch and OpenSearch:** browse indices and documents, and send REST requests from a console

### Make it yours

Dark and light themes that follow your system, a choice of accent colours, three interface sizes, and folders to organise your connections.

## Keyboard shortcuts

On macOS, use <kbd>⌘</kbd> instead of <kbd>Ctrl</kbd>.

| Keys | Action |
|---|---|
| <kbd>Ctrl</kbd> + <kbd>Enter</kbd> | Run the selection, or the statement under the cursor |
| <kbd>Alt</kbd> + <kbd>X</kbd> | Run the whole script |
| <kbd>Tab</kbd> | Accept the suggested completion |
| <kbd>Ctrl</kbd> + <kbd>T</kbd> / <kbd>Ctrl</kbd> + <kbd>W</kbd> | New query / close tab |
| <kbd>F2</kbd> or <kbd>Enter</kbd> | Edit the selected cell |
| <kbd>Delete</kbd> | Set the selected cells to `NULL` (until you save, you can cancel) |
| <kbd>Shift</kbd> + arrows | Extend the selection |
| <kbd>Ctrl</kbd> + <kbd>C</kbd> / <kbd>Ctrl</kbd> + <kbd>V</kbd> | Copy / paste cells |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>C</kbd> | Copy cells with column names |
| <kbd>F7</kbd> | Show or hide the value panel |

## Security

- **Passwords go to your system keyring** (Windows Credential Manager, macOS Keychain, or the Secret Service on Linux). If no keyring is available, Datrix refuses to save the password instead of writing it to a file.
- **Drivers are verified.** The driver catalog is signed, the public key is built into the app, and every driver file must match its pinned SHA-256 before Datrix runs it.
- **Drivers are isolated.** Each one runs as its own process, so a driver crash does not take Datrix down.
- **SSH tunnels** use your own `ssh` client, with your keys, agent and config.

## FAQ

<details>
<summary><b>Is Datrix free?</b></summary>

For personal and other noncommercial use, yes. See the [license](LICENSE) for exactly what that covers.
</details>

<details>
<summary><b>Where is the source code?</b></summary>

This repository holds the downloads, not the source. The source is not public at the moment.
</details>

<details>
<summary><b>Is there a Flatpak?</b></summary>

Not yet. Use the `.deb`, `.rpm` or AppImage for now.
</details>

<details>
<summary><b>Linux: Datrix cannot save my password</b></summary>

Datrix needs a running Secret Service, such as GNOME Keyring or KWallet. GNOME and KDE include one. On a minimal desktop, install `gnome-keyring`.
</details>

<details>
<summary><b>Linux: the AppImage does not start</b></summary>

If it complains about FUSE, run it with `--appimage-extract-and-run`.
</details>

<details>
<summary><b>How do I update?</b></summary>

Download the new version and install it over the old one. Your connections and settings are kept.
</details>

## Help and feedback

Found a bug or missing something? [Open an issue](https://github.com/oabdallat/datrix-releases/issues/new). Please include your operating system, the Datrix version, and the database and version you connected to. **Never paste passwords or connection strings that contain them.**

## License

Datrix is licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE). Third-party notices ship with every download in `THIRD_PARTY.md`. Database names and logos are trademarks of their owners.
