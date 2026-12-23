# Source availability

Kindleware Labs distributes binaries built from free software. Several of those
programs are licensed under the GNU GPL or LGPL, which require that the
corresponding source be made available. This file maps each distributed
component to its license, its exact upstream version and source, and the
location of our build recipe and any patches.

The corresponding source for every GPL and LGPL component below is available
from the upstream URL listed, at the exact version listed. Our build recipes
and patches are in this project under `tools/crossbuild/` and
`packages/<id>/`. Anyone who wants to rebuild a package can obtain the upstream
source at the stated version and apply our recipe.

## Copyleft components (GPL / LGPL)

| Package | Version | License | Upstream source | Build recipe / patches |
|---|---|---|---|---|
| coreutils | 9.5 | GPL-3.0-or-later | https://ftp.gnu.org/gnu/coreutils/coreutils-9.5.tar.xz | `tools/crossbuild/build-coreutils.sh`, `packages/coreutils/` |
| nano | 7.2 | GPL-3.0-or-later | https://www.nano-editor.org/dist/v7/nano-7.2.tar.xz | `tools/crossbuild/build-nano.sh`, `packages/nano/` |
| mc | 4.8.31 | GPL-3.0-or-later | http://ftp.midnight-commander.org/mc-4.8.31.tar.xz | `tools/crossbuild/build-mc-stack.sh`, `packages/mc/` |
| binutils | 2.41 | GPL-3.0-or-later | https://ftp.gnu.org/gnu/binutils/binutils-2.41.tar.xz | `tools/crossbuild/build-binutils-arm.sh`, `packages/binutils/` |
| fp-compiler | 3.2.2 | GPL-2.0 (compiler); RTL/units LGPL-2.1 with the FPC static-linking exception | https://downloads.freepascal.org/fpc/dist/3.2.2/source/fpcbuild-3.2.2.tar.gz | `tools/crossbuild/build-fpc.sh`, `packages/fp-compiler/` |
| fp-units | 3.2.2 | LGPL-2.1 with the FPC static-linking exception | https://downloads.freepascal.org/fpc/dist/3.2.2/source/fpcbuild-3.2.2.tar.gz | `tools/crossbuild/build-fpc.sh`, `packages/fp-units/` |
| fpc-source | 3.2.2 | GPL-2.0 / LGPL-2.1 with the FPC static-linking exception (RTL and package sources) | https://downloads.freepascal.org/fpc/dist/3.2.2/source/fpcbuild-3.2.2.tar.gz | `tools/crossbuild/build-fpc.sh`, `packages/fpc-source/` |
| fpc | 3.2.4 | Meta-package (no binaries of its own); see fp-compiler, fp-units, binutils | same as fp-compiler | `packages/fpc/` |
| glib2 | 2.78.4 | LGPL-2.1-or-later | https://download.gnome.org/sources/glib/2.78/glib-2.78.4.tar.xz | `tools/crossbuild/build-mc-stack.sh`, `packages/glib2/` |

The `fpc` package is a meta-package: it installs no binaries of its own and
only depends on `fp-compiler`, `fp-units`, and `binutils`. The Free Pascal
compiler is GPL-2.0; the RTL and unit library are LGPL-2.1 with the Free Pascal
static-linking exception, which permits linking compiled programs without
imposing the LGPL on them.

## Permissive components

These do not carry a copyleft source-availability obligation. Source and
recipe are listed for completeness.

| Package | Version | License | Upstream source | Build recipe / patches |
|---|---|---|---|---|
| ncurses | 6.4 | MIT-style (X11/ncurses license) | https://ftp.gnu.org/gnu/ncurses/ncurses-6.4.tar.gz | `tools/crossbuild/build-mc-stack.sh`, `packages/ncurses/` |
| musl | 1.2.2 | MIT | https://musl.libc.org/releases/musl-1.2.2.tar.gz | `packages/musl/` (runtime from the koxtoolchain / musl.cc toolchain) |
| pcre2 | 10.44 | BSD-3-Clause | https://github.com/PCRE2Project/pcre2/releases/download/pcre2-10.44/pcre2-10.44.tar.gz | `tools/crossbuild/build-mc-stack.sh`, `packages/pcre2/` |
| libffi | 3.4.6 | MIT-style | https://github.com/libffi/libffi/releases/download/v3.4.6/libffi-3.4.6.tar.gz | `tools/crossbuild/build-mc-stack.sh`, `packages/libffi/` |
| zlib | 1.3.1 | Zlib | https://zlib.net/fossils/zlib-1.3.1.tar.gz | `tools/crossbuild/build-mc-stack.sh`, `packages/zlib/` |

## archive-tools (bundled upstreams)

The `archive-tools` package (0.1.1) bundles several upstream command-line
archivers as static binaries. Each keeps its own upstream license; the mapping
is below. The xz command-line tools are GPL-2.0-or-later, so their corresponding
source is available at the upstream URL and version listed.

| Component | Version | License | Upstream source |
|---|---|---|---|
| xz / liblzma (XZ Utils) | 5.4.6 | 0BSD / public-domain (liblzma core); GPL-2.0-or-later (xz, unxz, xzcat tools) | https://github.com/tukaani-project/xz/releases/download/v5.4.6/xz-5.4.6.tar.xz |
| bzip2 | 1.0.8 | bzip2 license (BSD-style) | https://sourceware.org/pub/bzip2/bzip2-1.0.8.tar.gz |
| zstd | 1.5.6 | BSD-3-Clause or GPL-2.0 (dual-licensed) | https://github.com/facebook/zstd/releases/download/v1.5.6/zstd-1.5.6.tar.gz |
| unzip (Info-ZIP) | 6.0 | Info-ZIP license (BSD-style) | https://downloads.sourceforge.net/infozip/unzip60.tar.gz |
| zip (Info-ZIP) | 3.0 | Info-ZIP license (BSD-style) | https://downloads.sourceforge.net/infozip/zip30.tar.gz |

Build recipe and packaging: `tools/crossbuild/build-archive-tools.sh`,
`packages/archive-tools/`.

## Our own code

| Package | License | Source |
|---|---|---|
| pw3utils | MIT (this repository's LICENSE) | `packages/pw3utils/` |
| kindleware (meta) | MIT (this repository's LICENSE) | `packages/kindleware/` |

`pw3utils` also ships `kpm-get`, a patched build of KPM. KPM is GPL-3.0; see
CREDITS.md for the upstream project and our patch.
