# homebrew-public

Katalyst's public [Homebrew](https://brew.sh) tap. It holds the package definitions for Katalyst tools whose binaries are public.

## Use

Add and trust the tap once, then install packages by name:

```sh
brew tap katalystng/public
brew trust katalystng/public
brew install okf-go
```

Homebrew loads packages from a tap outside its own only after the tap is trusted. `brew upgrade` follows new releases.

The macOS binaries are unsigned for now. Each package clears the macOS quarantine attribute from its binary at install, and Homebrew checks each download against its checksum.

## Packages

| Package | What it is | Source |
| --- | --- | --- |
| `okf-go` | Checks and visualizes Open Knowledge Format (OKF) bundles kept as in-repo docs | [katalystng/okf-go](https://github.com/katalystng/okf-go) |

## How a package gets here

Each tool's own release job writes its file under `Casks/` when the tool cuts a release, so the files here are generated. A change to a package goes to the tool's repository, where its GoReleaser config sets the cask out.

A cask names a version, the download for each platform from that version's release, and a checksum for each download. Homebrew reads the head of `main`, so the tap carries no tags or releases of its own.

A tool joins the tap by adding a `homebrew_casks` entry to its GoReleaser config and holding the key of the tap's GitHub App, which is installed on this repository alone.

## License

Apache License 2.0, for the package definitions in this repository. Each tool carries its own license in its own repository.
