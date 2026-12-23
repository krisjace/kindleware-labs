# Kindleware Labs

Kindleware Labs is the home for Kindleware: a curated set of software packages
for a jailbroken Kindle Paperwhite 3. The packages are built for the
`kindlepw2` platform and served to the Kindle package manager (stock KPM and
the `kpm-get` variant) so you can install them straight from the device.

This repository holds the published packages. The flagship package is
**Kindleware**, a small meta-package that pulls in the default suite. Other
packages in the repository are opt-in extras you install by name.

## What you get

`kpm-get install kindleware` installs the default suite in one step:

- **pw3utils** - the device add-on layer (includes `kpm-rw` and `kpm-get`)
- **coreutils** - GNU core utilities (`ls`, `cp`, `mv`, `cat`, and the rest)
- **nano** - the nano text editor
- **mc** - Midnight Commander (file manager and editor)

The shared libraries those tools need are pulled in automatically. Everything
else stays opt-in. The Free Pascal toolchain, for example, is a separate
install:

```
kpm-get install fpc
```

## Packages

| Package | Version | What it is |
|---|---|---|
| kindleware | 0.1.0 | Meta-package for the default suite (pw3utils, coreutils, nano, mc) |
| pw3utils | 0.3.0 | Device add-on layer; ships `kpm-rw` and `kpm-get` |
| coreutils | 9.5.0 | GNU core utilities, static ARM build |
| nano | 7.2.0 | GNU nano text editor, static ARM build |
| mc | 4.8.31 | GNU Midnight Commander (mc + mcedit) |
| binutils | 2.41.0 | GNU binutils running on-device (ld, as, ar, nm, ...) |
| fpc | 3.2.4 | Free Pascal SDK meta-package (compiler + units) |
| fp-compiler | 3.2.2 | Free Pascal compiler, native ARM |
| fp-units | 3.2.2 | Free Pascal unit library (full FCL and packages) |
| fpc-source | 3.2.2 | Free Pascal RTL and package sources |
| musl | 1.2.2 | musl libc shared runtime and loader |
| ncurses | 6.4.0 | ncursesw wide-character terminal library |
| glib2 | 2.78.4 | GLib 2 core libraries |
| pcre2 | 10.44.0 | PCRE2 regular-expression library |
| libffi | 3.4.6 | libffi FFI runtime |
| zlib | 1.3.1 | zlib compression library |

Versions and download URLs are authoritative in each channel's
`manifest.v2.json`.

## Channels

The repository serves two channels, each from its own branch:

- **stable** (default): the release channel, what most people should use.
- **edge**: the test channel, where a package lands before it is promoted to
  stable.

A published version is immutable. Once a version is on a branch it never
changes; a new build always gets a new version number.

## Adding the repository

Point the package manager at a channel's manifest URL:

- stable: `https://raw.githubusercontent.com/krisjace/kindleware-labs/stable/manifest.v2.json`
- edge: `https://raw.githubusercontent.com/krisjace/kindleware-labs/edge/manifest.v2.json`

### With kpm-get

```
kpm-get add-repo https://raw.githubusercontent.com/krisjace/kindleware-labs/stable/manifest.v2.json
kpm-get update
kpm-get install kindleware
```

### With stock KPM

`kpm-get` shares the stock KPM command set, so stock KPM uses the same steps:

```
kpm add-repo https://raw.githubusercontent.com/krisjace/kindleware-labs/stable/manifest.v2.json
kpm update
kpm install kindleware
```

The exact command names on your device depend on how KPM is installed there.
If `add-repo` behaves differently in your build, the mechanism is the same: add
the manifest URL above as a repository, run `update`, then install by package
name. Confirm the command on-device if you are unsure.

## Upgrading

Upgrade a normal package by installing it again:

```
kpm-get install <package>
```

(stock `kpm install <package>` works the same way).

There is one exception: **upgrade pw3utils with stock `kpm`, not `kpm-get`**:

```
kpm install pw3utils
```

pw3utils ships `kpm-get`, and KPM upgrades a package by uninstalling it and
then installing the new version. If you upgrade pw3utils with `kpm-get`, it
deletes its own `kpm-get` binary partway through and the upgrade cannot finish.
From version 0.3.1, `kpm-get` guards against this: it refuses to upgrade
pw3utils and tells you to use stock `kpm` instead.

## Licensing

Kindleware's own code (the pw3utils scripts, the packaging, and the
meta-packages) is under the MIT license in [LICENSE](LICENSE). The bundled
third-party programs keep their own upstream licenses. See
[SOURCES.md](SOURCES.md) for the per-package license and source mapping, and
[CREDITS.md](CREDITS.md) for upstream credits.

## Contact

Kris Jacewicz: https://jacewicz.in
