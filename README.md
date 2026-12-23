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

- **pw3utils** - the bootstrap layer; ships `kpm-get`, `kpm-rw` and the
  `pw3-nosleepd` daemon
- **coreutils** - GNU core utilities, including a Unicode-aware `ls`
- **nano** - a friendly terminal text editor
- **mc** - Midnight Commander, a two-pane file manager, with archive browse and
  extract
- **archive-tools** - `xz`, `bzip2`, `zstd`, `zip` and `unzip` on the command
  line

The shared libraries these tools need are pulled in automatically. Everything
else in the repository stays opt-in; see [Extras](#extras).

## Why each default package

- **pw3utils** comes first. It is the bootstrap package: it ships `kpm-get`
  (our installer, described below), `kpm-rw` (a helper that makes the read-only
  root filesystem writable for one operation and then restores it), and device
  utilities the rest of the suite relies on. Everything else is pulled in
  through `kpm-get`, so pw3utils has to be in place before anything else.
- **coreutils** gives you the GNU core utilities. The stock device ships
  BusyBox applets, which are minimal. GNU coreutils adds a Unicode-aware `ls`
  that renders CJK filenames, plus full-featured `cp`, `mv`, `du`, `sort` and
  the rest.
- **nano** is an approachable text editor. The stock firmware has no comfortable
  editor for use over SSH, and nano fills that gap.
- **mc** is Midnight Commander, a two-pane file manager and text editor you
  drive over SSH. With archive-tools present, its archive panel can browse and
  extract `.zip`, `.tar.xz`, `.tar.bz2` and more.
- **archive-tools** provides the compressors and decompressors BusyBox leaves
  out: `xz`, `bzip2`, `zstd`, and Info-ZIP's `zip` and `unzip`. They are useful
  on the command line on their own, and they are what lets mc browse and extract
  archive files.

## Packages

| Package | Version | What it is |
|---|---|---|
| kindleware | 0.1.1 | Meta-package for the default suite (pw3utils, coreutils, nano, mc, archive-tools); ships `kindleware-update` |
| pw3utils | 0.4.0 | Bootstrap layer; ships `kpm-get`, `kpm-rw` and `pw3-nosleepd` |
| coreutils | 9.5.0 | GNU core utilities, static ARM build |
| nano | 7.2.0 | GNU nano text editor, static ARM build |
| mc | 4.8.31 | GNU Midnight Commander (mc + mcedit) |
| archive-tools | 0.1.1 | Static `xz`, `bzip2`, `zstd`, `zip`, `unzip` |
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

A published version is fixed. Once a version is on a branch it never changes; a
new build always gets a new version number.

## Adding the repository

Point the package manager at a channel's manifest URL:

- stable: `https://raw.githubusercontent.com/krisjace/kindleware-labs/stable/manifest.v2.json`
- edge: `https://raw.githubusercontent.com/krisjace/kindleware-labs/edge/manifest.v2.json`

If you already run pw3utils 0.4.0 or newer, `kpm-get` ships with Kindleware Labs
pre-added, so you can skip the add-repo step and go straight to `update`.
`kpm-get` layers this repository on top of its shared list in memory, for its
own use only; it is never written into stock KPM's configuration, so
`kpm list-repo` stays as you left it. The pre-added channel is stable. Stock KPM
does not see the overlay, so the stock KPM steps below still need add-repo.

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

## kpm-get and kpm-rw

pw3utils ships two helpers that the rest of the suite uses.

**kpm-get** is our build of KPM, the Kindle package manager. It shares the
stock KPM command set and the same repository list and install database, so the
two are interchangeable and a repository added with one is visible to the other.
Use it the way you would use `kpm`: `add-repo`, `update`, `search`, `install`,
`uninstall`, `upgrade`. What it adds over stock KPM is covered in the next
section.

**kpm-rw** runs a command with the root filesystem temporarily mounted
read-write, then restores it to read-only afterwards. The device keeps its root
read-only in normal use; some operations need to write there. `kpm-rw` opens
that window for a single command and closes it again, so you do not have to
remount by hand or risk leaving the filesystem writable. `kpm-get` opens the
same window automatically for installs that need it.

## Staying awake on power (pw3-nosleepd)

pw3utils also ships `pw3-nosleepd`, a small daemon aimed at one annoyance: the
device dropping its Wi-Fi and going to sleep while you are working on it over
SSH. While the device is on USB power, or while its battery is at or above a
floor you set, the daemon holds the screensaver off and turns Wi-Fi power-save
off so the connection stays up. When the device is off power and the battery has
fallen below the floor, it stops holding and lets normal power saving resume. It
reads the power state two ways for a dependable answer: the charging flag, and
the charger's `online` flag, because a topped-up battery reports that it is not
charging while still plugged in.

The default floor is 90 percent, the top tenth of charge. Settings live in
`/etc/pw3utils.conf`, which you can edit over SSH, and the daemon re-reads them
on each poll, so a change takes effect without a restart. It keeps a fixed-size
state record rather than an ever-growing log: `pw3-nosleep status` shows the
latest hold or release and when it changed.

## Why kpm-get, and when to use stock KPM

`kpm-get` is worth using even if its changes never land in upstream KPM. It
ships these fixes and behaviours today, with more planned:

- **Diamond-dependency installs work.** Stock KPM mishandles a transitive
  dependency that two packages both request (a diamond in the dependency
  graph) and can try to install it twice. `kpm-get` installs each shared
  dependency once, so suites with overlapping dependencies install cleanly.
  We identified this and filed the fix upstream as
  [KindleModding/KPM #11](https://github.com/KindleModding/KPM/pull/11) on
  2026-12-23; `kpm-get` ships it today whether or not upstream merges it.
- **The read-write window is handled for you.** For installs that must write to
  the read-only root filesystem, `kpm-get` opens the read-write window before
  the operation and restores read-only afterwards, the same thing `kpm-rw` does
  for a single command.
- **Self-upgrades are handled safely, and the upstream gap behind them is
  being closed.** `kpm-get` is a front-end that drives stock KPM, much as `apt`
  drives `dpkg`. Stock KPM installs files non-atomically: it removes the old
  files and then recreates them, rather than writing to a temporary name and
  renaming into place the way `apt` and `dpkg` have done for years. That gap is
  harmless in ordinary installs, but it becomes dangerous when a package
  upgrades its own running installer, because the old files are gone before the
  new ones are in place. The most visible case is pw3utils, which ships the
  `kpm-get` binary: a self-upgrade driven by `kpm-get` alone would remove the
  running `kpm-get` midway. Since 0.4.0 `kpm-get` closes that case automatically
  (the first tier): when an install or upgrade would touch pw3utils, `kpm-get`
  hands that one package to stock `kpm` to carry out, the same `apt`-to-`dpkg`
  split, so `kpm-get` never deletes its own files from under itself. If stock
  `kpm` is not present, it declines that one step and leaves pw3utils as it is
  rather than risk a half-replaced installer. This does mean stock KPM is for now
  a dependency of the safe path. The step still on the roadmap is to close the
  gap at the source with an atomic temp-and-rename install in the fork, which
  would let the fork replace itself with no stock KPM involved; we intend to
  propose that atomic install upstream as well.

In practice you no longer have to remember an exception for pw3utils: run
`kpm-get install pw3utils` or `kpm-get upgrade` and `kpm-get` passes the pw3utils
step to stock `kpm` for you. You can still call stock `kpm` directly if you
prefer, and it must be installed for the delegation to work.

```
kpm-get install pw3utils   # kpm-get delegates this to stock kpm for you
kpm install pw3utils       # or call stock kpm directly
```

For everything else, `kpm-get` is the tool to use.

### Upstream track record

We find bugs and limitations in stock KPM, fix them in `kpm-get` first, and
raise them upstream where we can. The diamond-dependency fix above is filed as
[KindleModding/KPM #11](https://github.com/KindleModding/KPM/pull/11)
(2026-12-23). Two more improvements are identified and we intend to propose them
upstream: KPM's resolver pins each installed transitive dependency, so a
meta-package cannot cascade upgrades to its members (the reason
`kindleware-update` exists), and KPM replaces files by removing and recreating
them during an install, where a temp-file-and-rename swap would close the brief
mid-install gap. Any patch we file upstream will be linked here, so the origin
and the credit stay on record even if the change later lands in KPM itself.

## Keeping the suite up to date

The `kindleware` meta-package installs the default suite, but it cannot keep it
current on its own. KPM pins each installed dependency to the version it
resolved at install time and does not pass upgrades from a meta-package down to
its members. Reinstalling or bumping the `kindleware` meta alone will not move
its members to newer versions.

`kindleware-update` handles that. It ships with the `kindleware` meta-package,
refreshes the package indices, then goes through each suite member and installs
it if missing or upgrades it to the newest published version. pw3utils reaches
stock `kpm` either way (directly or through `kpm-get`'s delegation) and every
other member goes through `kpm-get`, for the reason in the section above, so you
do not have to remember the exception.

```
kindleware-update        # update the whole default suite
kindleware-update -n     # dry run: show what would change, change nothing
kindleware-update -y     # unattended: no prompts
kindleware-update -h     # help
```

To update a single package instead, install it again with `kpm-get install
<package>`. This now holds for pw3utils too: `kpm-get` passes it to stock `kpm`
for you, as described above.

## Extras

Everything beyond the five default packages is opt-in. Install any of them by
name. The main extra today is the Free Pascal toolchain.

[Free Pascal](https://www.freepascal.org/) (FPC) is a mature, native-compiling
Pascal toolchain; the build here is native ARM and runs on the device itself.
It is in the suite because Pascal is the [author](https://github.com/krisjace)'s
language of choice, and the plan is to write future
on-device tools, utilities, and native apps in it, including ones that drive
the e-ink screen. Installing `fpc` also provides [InstantFPC](https://wiki.freepascal.org/InstantFPC), which runs Free
Pascal source directly from a shebang line, so you can use Pascal as a shell
scripting language on the device.

- **fpc** - the Free Pascal SDK meta-package; `kpm-get install fpc` installs
  the whole toolchain. Its components can be installed individually for a
  smaller footprint:
  - **fp-compiler** - the Free Pascal compiler
  - **fp-units** - the unit library (full FCL and packages)
  - **fpc-source** - the RTL and package sources
- **binutils** - GNU binutils on-device (ld, as, ar, nm and friends). Free
  Pascal needs it as its linker, but it is general-purpose and useful on its
  own (for example with GCC, GDB or other toolchains), so it is its own package
  rather than part of the FPC tree.

```
kpm-get install fpc
```

The shared libraries in the package table (musl, ncurses, glib2, pcre2, libffi,
zlib) are installed automatically as dependencies of the packages that use
them. You do not normally install them directly.

## Licensing

Kindleware's own code (the pw3utils scripts, the packaging, and the
meta-packages) is under the MIT license in [LICENSE](LICENSE). The bundled
third-party programs keep their own upstream licenses. See
[SOURCES.md](SOURCES.md) for the per-package license and source mapping, and
[CREDITS.md](CREDITS.md) for upstream credits.

## Contact

Kris Jacewicz: https://jacewicz.in
