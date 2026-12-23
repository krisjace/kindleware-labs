# Credits

Kindleware Labs builds on the work of others. Thanks to the projects and people
below.

## KindleModding

The [KindleModding](https://github.com/KindleModding) community, led by
Hackerdude, makes Kindle jailbreaking and package management possible.

- **KPM** (Kindle Package Manager) is the package manager this repository feeds.
  KPM is licensed under the GPL-3.0. Our `kpm-get` is a patched build of KPM
  that fixes a duplicate-install bug for diamond and multi-package installs. As
  a KPM derivative, `kpm-get` is also GPL-3.0. The fix is submitted upstream:
  https://github.com/KindleModding/KPM/pull/11
- **WinterBreak** is the jailbreak used to open the device before any of these
  packages can be installed.

## Upstream software

Kindleware packages are builds of established free-software projects. Each one
keeps its upstream license and authors. See SOURCES.md for the full per-package
mapping. The projects are: GNU coreutils, GNU nano, GNU Midnight Commander,
GNU binutils, Free Pascal, GLib, ncurses, musl libc, PCRE2, libffi, zlib, XZ
Utils, bzip2, Zstandard, and Info-ZIP (zip and unzip).

## This project

Kindleware, the pw3utils add-on layer, the meta-packages, and the cross-build
recipes are by Kris Jacewicz, under the MIT license (see LICENSE).
