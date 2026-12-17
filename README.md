# aterm

AI Terminal: inspired by Ghostty, designed for AI.

aterm is made by [ALab](https://alab.systems). Its source code is not published:
this repository carries aterm's binary releases, their release notes, and its
license.

## Install

### macOS

Install the signed, notarized app with Homebrew.

```sh
brew install --cask alabsystems/tap/aterm
```

You can also use the installer, which verifies the signed release.

```sh
curl -fsSL https://alab.systems/install.sh | bash
```

For a manual install, download the `.dmg` from the
[latest release](https://github.com/alabsystems/aterm/releases/latest).
The app updates itself.

### Linux

Check the [latest release](https://github.com/alabsystems/aterm/releases/latest)
for `aterm-<version>-linux-x86_64` (x86-64) or `aterm-<version>-linux-aarch64`
(ARM64). If your file is missing, the current release has no Linux build for
your architecture.

When a signed build is available, use the [Linux installer](https://alab.systems/aterm).
It verifies the executable and starts the node service for automatic updates.
If you downloaded the executable yourself, run `aterm node on` to enable updates.

### Windows

On x86-64, run this command in PowerShell to install aterm for your account.

```powershell
irm https://alab.systems/get-aterm.ps1 | iex
```

The installer selects the newest release that carries a signed Windows build.
If the latest release has no Windows zip, the installer checks earlier releases
against the current signing keys and minimum build.

## Releases

Every release is listed under [Releases](https://github.com/alabsystems/aterm/releases),
and its notes are in `release-notes/`.

## Security

Report a security problem privately to hello@alab.systems, not in a public
issue.

## License

aterm is licensed under the PolyForm Noncommercial License 1.0.0 (`LICENSE`). It may be used
free of charge for any noncommercial purpose: research, teaching, personal
study, and use by educational institutions, public research organizations,
charities and government bodies. Commercial use needs a commercial license
from ALab: see [alab.systems](https://alab.systems).

Third-party components keep their own licenses; see `NOTICE`.
