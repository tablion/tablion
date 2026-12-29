<p align="center">
  <img src="assets/icon.svg" width="88" height="88" alt="Tablion's icon">
</p>

<h1 align="center">Tablion</h1>

<p align="center">
  <b>A native Mac app for databases and data files.</b><br>
  Postgres, MySQL, MariaDB, SQLite and DuckDB, next to Parquet, CSV, JSON and Excel files, in one window.
</p>

<p align="center">
  <a href="https://tablion.app">Website</a> ·
  <a href="https://github.com/tablion/tablion/releases/latest">Download</a> ·
  <a href="https://tablion.app/docs/">Documentation</a> ·
  <a href="https://github.com/tablion/tablion/issues/new/choose">Report a bug</a>
</p>

![Tablion showing a folder of 24 Parquet files of New York taxi trips as one table of 79 million rows](assets/tablion-files.webp)

This repository is Tablion's public home: **downloads**, **bug reports** and **suggestions**.
Tablion's code isn't here.

## What it does

- **Data files as tables.** Open Parquet, CSV, JSON and Excel files, even many gigabytes, where
  they are: nothing is copied or changed. A whole folder of Parquet files opens as one table.
  Sort, filter, and query and join files with SQL.
- **Your databases.** Postgres, MySQL, MariaDB, SQLite and DuckDB, with SSL and SSH tunnels. Edit
  cells, add and delete rows, then review the changes and save them together, in one
  transaction.
- **SQL that helps.** Autocomplete for your tables and columns, errors marked where they are, ⌘K
  to find any table, column or past query, and every query you ran in History.
- **Mistakes ask first.** A `DELETE` or `UPDATE` without a `WHERE`, a `DROP` or a `TRUNCATE`
  shows what it would do and waits. Tag a connection *Production* and every change there asks.
- **AI tools can read, never change.** Add Tablion to Claude Code, Codex, Claude Desktop or Cursor
  in one click and choose the connections they may see: Tablion is the MCP server. Window → AI
  Activity shows every query they run.
- **A real Mac app.** Native, not a web page in a window. Passwords stay in your Mac's Keychain;
  no account, no cloud, no tracking.

![A cloud Postgres table of taxi trips, with one edited tip waiting to be saved: 1 unsaved change, Preview SQL, Discard, Commit](assets/tablion-database.webp)

## Download

Get the newest version from [Releases](https://github.com/tablion/tablion/releases/latest):
download the `.dmg`, open it, and drag Tablion to Applications. It's signed and notarized by
Apple, and it updates itself when a new version is out.

**Needs:** a Mac with Apple silicon (M1 or later) and macOS 15 or later.

**Beta builds** are marked *Pre-release*. Each works until a date shown in Tablion → About
Tablion; before then, the next build arrives as an update. Tablion will be a one-time purchase
with a free trial: see [tablion.app](https://tablion.app/#pricing).

## Report a bug or suggest something

[Open an issue](https://github.com/tablion/tablion/issues/new/choose). Search the existing ones
first: a 👍 on an issue helps decide what comes first.

> [!IMPORTANT]
> **Issues are public.** Never post passwords, connection details (hosts, user names) or data you
> wouldn't show anyone. For anything private, use **Help → Send Feedback** in Tablion, or write
> to [support@tablion.app](mailto:support@tablion.app).

The most useful reports say what you did, what you expected and what happened instead, with the
version from Tablion → About Tablion → **Copy** (it copies the version, macOS and Mac model,
nothing else). Steps on the sample data (Help → Open Sample Data) are perfect.

Found a security problem? Please don't open an issue: see [SECURITY.md](SECURITY.md).

## Privacy

Tablion never collects your data. Your connections, queries and data stay on your Mac. Details:
[tablion.app/privacy](https://tablion.app/privacy).
