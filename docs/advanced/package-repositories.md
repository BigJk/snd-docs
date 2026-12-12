# Package Repositories

Besides the public lists of the Workshop, Sales & Dungeons can install templates, generators and data sources from your own repositories. They can be public or private, for example for homebrew content of your group:

- **HTTP repositories**: a JSON index and the ZIP files that S&D exports. They can be hosted on any web server, in object storage or in a package registry.
- **Git repositories**: a git repository in the same format as the [Workshop repositories](workshop.md), for example a private repository on GitHub, GitLab or Gitea.

Both are managed in **Package Sources** in the **Workshop** or the **Settings**.

## HTTP Repositories

Click **HTTP Repository** in **Package Sources**:

- **Index URL**: the URL of the `index.json` (see below). `https` is required, `http` only works for `localhost`.
- **Authentication**: leave it empty for public repositories. Otherwise choose how the token is sent:
    - **Bearer token**: `Authorization: Bearer <token>`
    - **Custom header**: `<Header Name>: <token>`, for example `PRIVATE-TOKEN` or `DEPLOY-TOKEN` for GitLab
    - **User name and password**: HTTP basic authentication
- **Token / Password**: stored in the credential store of your system, see [Credentials](#credentials).

Click **Browse** to see the packages of the repository. Each package shows one action:

| Action | Meaning |
| --- | --- |
| **Install** | The package is not installed yet. |
| **Update** | The repository has another version than the installed one. |
| **Reinstall** | The installed version is current. Installs it again, for example to undo local changes. |
| **Replace** | A template, generator or data source with the same id exists, but it was not installed from this repository. Installing replaces it. |

An update replaces the installed version: entries the new version no longer contains are removed, entries you created yourself are kept. If anything fails, the installed version stays as it is. **Update All** in the repository view updates every package with an update.

Removing a repository or a public list keeps the installed packages.

## Git Repositories

A git repository contains each template, generator or data source as its own folder, as exported by S&D, and its git tags are offered as versions (see [Publish to the Workshop](workshop.md)). Click **Git Repository** in **Package Sources**:

- **Repository URL**: the `https` clone URL, for example `https://gitlab.com/my-group/snd-content.git`. SSH URLs are not supported, `http` only works for `localhost`.
- **Authentication**: leave it empty for public repositories. Otherwise choose:
    - **User name and password**: for GitHub, GitLab and Gitea, use your user name and an access token with read access to the repository as password
    - **Bearer token**: `Authorization: Bearer <token>`
- **Password / Token**: stored in the credential store of your system, see [Credentials](#credentials).

Click **Browse** to open the repository in the Workshop view. Choose a version and click **Download**. Downloading another version updates the installed package in the same way as described above.

## Credentials

The token is never written to the S&D database, the settings or exports, and S&D never shows it again after saving. It is stored in:

| System | Credential store |
| --- | --- |
| Windows | Windows Credential Manager |
| macOS | Keychain |
| Linux | Secret Service (GNOME Keyring, KWallet, KeePassXC, ...) |
| Android | App storage, encrypted with a key from the Android Keystore and excluded from backups |

If no credential store is available, for example on a headless Linux server or in Docker, S&D does **not** fall back to storing the token in plain text. Only public repositories can be used there, and the repository dialog shows why.

The token is only sent to the scheme, host and port of the repository URL. If the server redirects to another host (for example a CDN), the token is not sent there. The token belongs to the exact repository URL and authentication settings. If you change the URL, the authentication method, the header name or the user name, the stored token is removed and has to be entered again. Renaming a repository keeps it. **Remove Credential** in the repository dialog deletes the token without removing the repository.

## Publishing an HTTP Repository

1. Export each template, generator or data source as **ZIP** from S&D.
2. Create an `index.json` next to the archives:

```json
{
  "version": "1.2.0",
  "packages": [
    {
      "id": "ds:myname+monsters",
      "type": "data source",
      "name": "Monsters",
      "description": "Monsters of my homebrew world",
      "file": "packages/monsters.zip",
      "sha256": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
      "bytes": 48213
    }
  ]
}
```

| Field | Description |
| --- | --- |
| `id` | The id of the item in the archive: `tmpl:author+slug`, `gen:author+slug` or `ds:author+slug`. The prefix has to match `type`, `author` and `slug` must not contain `+`, `/` or spaces. Each id may appear only once. S&D refuses archives that contain a different item. |
| `type` | `template`, `generator` or `data source` |
| `name` | Shown in the repository view, required |
| `description` | Optional, shown in the repository view |
| `version` | Optional. Defaults to the `version` of the index. Any string: S&D offers an update when it differs from the installed one, it does not compare versions. |
| `file` | Path of the archive relative to the index, in or below its folder. Only letters, digits, `.`, `_`, `~`, `-` and `/` are allowed, without `.` or `..` segments. |
| `sha256` | SHA-256 checksum of the archive as 64 lowercase hex digits, for example from `sha256sum` |
| `bytes` | Size of the archive in bytes, for example from `stat -c %s` |

The archives are the normal ZIP exports of S&D. Fields S&D does not know are ignored, so an index can carry additional information. S&D checks the size and checksum before installing and refuses:

- an index larger than 8 MiB,
- archives larger than 256 MiB, with more than 10,000 files or more than 1 GiB uncompressed,
- an index with an invalid entry. One invalid entry makes the whole index invalid, so check it before uploading.

3. Upload the archives and the index, then add the URL of the index in S&D.

Instead of the index, the URL can also point to a small JSON file that names the current index, for example to keep every version under its own path:

```json
{ "index": "../releases/1.2.0/index.json" }
```

The referenced index has to be on the same scheme, host and port. Only one such reference is followed.
