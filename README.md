# tuxling experimental

KDE Plasma from its development branch (`master`) as Debian packages for Debian `forky`, to reproduce problems with
the current upstream state on a phone running mainline Linux and to port patches to it. Every source package is the
upstream source of a fixed commit with Debian's packaging of the same source package; the result replaces the whole
Plasma installation (Plasma master does not run mixed with packages of a Plasma release).

The build machinery is [pocket-debs](https://github.com/masterxq/pocket-debs), included as the submodule
`pocket-debs/`; this repository holds only the recipes (git recipes, see the README of pocket-debs). `./bau.sh` is
`pocket-debs/bau.sh` with the recipes of this repository:

    git submodule update --init
    ./bau.sh bau alle                 # build every recipe in build order into out/repo
    ./bau.sh pruefen                  # newer Debian packaging, newer upstream commits
    ./bau.sh anheben alle             # move every pin to the head of its branch
    PAKETE_ARCH=amd64 ./bau.sh bau alle   # native test build on an amd64 host

CI: `.github/workflows/bau.yml` runs the reusable build workflow of pocket-debs (`pakete.yml`, at the commit of the
submodule) on the GitHub arm64 runner for every push to `main`, for pull requests, twice a week and on request. Only
recipes whose input key changed are built, in the stages of the build order below (a stage takes the packages of
the earlier ones from the same run); results and compiler caches are kept in the Actions cache of this repository.
Every run uploads one artifact per package (`<source>_<version>`) and `apt-repo` with the whole APT repository
(`./bau.sh holen <source...>|alle` puts the artifacts of `main` into `out/repo`). The packages are not published to
an APT registry yet; the suite for that is `experimental` (`REG_SUITE` in `pakete.conf`).

## Packages

| Source | Upstream | Packaging base |
|---|---|---|
| bluedevil | [plasma/bluedevil](https://invent.kde.org/plasma/bluedevil) `master` 58d36d65fb (6.8.80, 20261129) | Debian 4:6.7.4-2 |
| breeze | [plasma/breeze](https://invent.kde.org/plasma/breeze) `master` 9c05e31109 (6.8.80, 20261127) | Debian 4:6.7.4-1 |
| dolphin | [system/dolphin](https://invent.kde.org/system/dolphin) `master` d7dc02ad21 (27.03.70, 20261128) | Debian 4:26.08.3-1 |
| drkonqi | [plasma/drkonqi](https://invent.kde.org/plasma/drkonqi) `master` 9846079993 (6.8.80, 20261126) | Debian 6.7.4-1 |
| kactivitymanagerd | [plasma/kactivitymanagerd](https://invent.kde.org/plasma/kactivitymanagerd) `master` 02cf52cc41 (6.8.80, 20261124) | Debian 6.7.4-1 |
| kclock | Debian's source unchanged (version 26.08.2-1+mxe1) | Debian 26.08.2-1 |
| kde-cli-tools | [plasma/kde-cli-tools](https://invent.kde.org/plasma/kde-cli-tools) `master` 570671ab28 (6.8.80, 20261129) | Debian 4:6.7.4-1 |
| kde-spectacle | [plasma/spectacle](https://invent.kde.org/plasma/spectacle) `master` 058bcfbedd (6.8.80, 20261129) | Debian 4:6.7.4-1 |
| kdecoration | [plasma/kdecoration](https://invent.kde.org/plasma/kdecoration) `master` 694d746eff (6.8.80, 20261127) | Debian 4:6.7.4-1 |
| kf6-extra-cmake-modules | [frameworks/extra-cmake-modules](https://invent.kde.org/frameworks/extra-cmake-modules) `master` 8c86399d57 (6.33.0, 20261120) | Debian 6.32.0-1 |
| kf6-kirigami | [frameworks/kirigami](https://invent.kde.org/frameworks/kirigami) `master` 39c48e6274 (6.33.0, 20261127) | Debian 6.32.0-1 |
| kglobalacceld | [plasma/kglobalacceld](https://invent.kde.org/plasma/kglobalacceld) `master` 01dc52c881 (6.8.80, 20261123) | Debian 6.7.4-1 |
| knighttime | [plasma/knighttime](https://invent.kde.org/plasma/knighttime) `master` dea9a6411a (6.8.80, 20261104) | Debian 6.7.4-1 |
| kpipewire | [plasma/kpipewire](https://invent.kde.org/plasma/kpipewire) `master` 77fad357a4 (6.8.80, 20261123) | Debian 6.7.4-1 |
| kquickimageeditor | [libraries/kquickimageeditor](https://invent.kde.org/libraries/kquickimageeditor) `master` 5b0b3acd66 (0.7.0, 20261125) | Debian 0.6.2.1-1 |
| kscreen | [plasma/kscreen](https://invent.kde.org/plasma/kscreen) `master` 8023eddfcb (6.8.80, 20261129) | Debian 4:6.7.4-1 |
| kscreenlocker | [plasma/kscreenlocker](https://invent.kde.org/plasma/kscreenlocker) `master` b7e9b65f29 (6.8.80, 20261126) | Debian 6.7.4-1 |
| kwallet-pam | [plasma/kwallet-pam](https://invent.kde.org/plasma/kwallet-pam) `master` 50c6fdbca4 (6.8.80, 20261110) | Debian 6.7.4-3 |
| kwayland | [plasma/kwayland](https://invent.kde.org/plasma/kwayland) `master` e689a8a121 (6.8.80, 20260924) | Debian 4:6.7.4-1 |
| kwin | [plasma/kwin](https://invent.kde.org/plasma/kwin) `master` ace720be3b (6.8.80, 20261129) | Debian 4:6.7.4-2 |
| layer-shell-qt | [plasma/layer-shell-qt](https://invent.kde.org/plasma/layer-shell-qt) `master` fbd460e9f0 (6.8.80, 20261109) | Debian 6.7.4-1 |
| libei | [https://gitlab.freedesktop.org/libinput/libei](https://gitlab.freedesktop.org/libinput/libei) `main` 8a46bf3d4b (1.6.0, 20260515) | Debian 1.5.0-3 |
| libkscreen | [plasma/libkscreen](https://invent.kde.org/plasma/libkscreen) `master` 4c991223a2 (6.8.80, 20261126) | Debian 4:6.7.4-1 |
| libksysguard | [plasma/libksysguard](https://invent.kde.org/plasma/libksysguard) `master` 23cb1f2c8d (6.8.80, 20261123) | Debian 4:6.7.4-2 |
| libplasma | [plasma/libplasma](https://invent.kde.org/plasma/libplasma) `master` f986615c73 (6.8.80, 20261126) | Debian 6.7.4-2 |
| milou | [plasma/milou](https://invent.kde.org/plasma/milou) `master` 4ffd67acee (6.8.80, 20261126) | Debian 4:6.7.4-1 |
| plasma-activities | [plasma/plasma-activities](https://invent.kde.org/plasma/plasma-activities) `master` 0c352dd7a9 (6.8.80, 20261109) | Debian 6.7.4-1 |
| plasma-activities-stats | [plasma/plasma-activities-stats](https://invent.kde.org/plasma/plasma-activities-stats) `master` a38633a090 (6.8.80, 20261109) | Debian 6.7.4-1 |
| plasma-dialer | [plasma-mobile/plasma-dialer](https://invent.kde.org/plasma-mobile/plasma-dialer) `master` edce791f92 (6.8.80, 20261124) | Debian 1:6.7.4-1 |
| plasma-discover | [plasma/discover](https://invent.kde.org/plasma/discover) `master` 5e1b966c4f (6.8.80, 20261129) | Debian 6.7.4-4 |
| plasma-integration | [plasma/plasma-integration](https://invent.kde.org/plasma/plasma-integration) `master` fa2bc0e851 (6.8.80, 20261115) | Debian 6.7.4-1 |
| plasma-keyboard | [plasma/plasma-keyboard](https://invent.kde.org/plasma/plasma-keyboard) `master` 2af42e6015 (6.8.80, 20261125) | Debian 6.7.4-3 |
| plasma-login-manager | [plasma/plasma-login-manager](https://invent.kde.org/plasma/plasma-login-manager) `master` 55ab16fe06 (6.8.80, 20261126) | Debian 6.7.4-3 |
| plasma-mobile | [plasma/plasma-mobile](https://invent.kde.org/plasma/plasma-mobile) `master` 27d8a5d16f (6.8.80, 20261126) | Debian 6.7.4-2 |
| plasma-nano | [plasma/plasma-nano](https://invent.kde.org/plasma/plasma-nano) `master` c5886f129d (6.8.80, 20261125) | Debian 6.7.4-1 |
| plasma-nm | [plasma/plasma-nm](https://invent.kde.org/plasma/plasma-nm) `master` 68d966a90b (6.8.80, 20261129) | Debian 4:6.7.4-2 |
| plasma-pa | [plasma/plasma-pa](https://invent.kde.org/plasma/plasma-pa) `master` 17418947cb (6.8.80, 20261129) | Debian 4:6.7.4-1 |
| plasma-union | [plasma/union](https://invent.kde.org/plasma/union) `master` 9ee2541004 (6.8.80, 20261125) | Debian 6.7.4-2 |
| plasma-version | none (native, version 6.9.0~mxe1) | Debian 6.7.1 |
| plasma-wayland-protocols | [libraries/plasma-wayland-protocols](https://invent.kde.org/libraries/plasma-wayland-protocols) `master` cd65734ccc (1.23.0, 20261119) | Debian 1.23.0-1 |
| plasma-workspace | [plasma/plasma-workspace](https://invent.kde.org/plasma/plasma-workspace) `master` 3c47ee3812 (6.8.80, 20261129) | Debian 4:6.7.4-3 |
| plasma5support | [plasma/plasma5support](https://invent.kde.org/plasma/plasma5support) `master` 00793d84b1 (6.8.80, 20261123) | Debian 4:6.7.4-1 |
| polkit-kde-agent-1 | [plasma/polkit-kde-agent-1](https://invent.kde.org/plasma/polkit-kde-agent-1) `master` c14be1b48b (6.8.80, 20261123) | Debian 4:6.7.4-1 |
| powerdevil | [plasma/powerdevil](https://invent.kde.org/plasma/powerdevil) `master` 96787cf598 (6.8.80, 20261128) | Debian 4:6.7.4-2 |
| qqc2-breeze-style | [plasma/qqc2-breeze-style](https://invent.kde.org/plasma/qqc2-breeze-style) `master` 8819e808ea (6.8.80, 20261026) | Debian 6.7.4-1 |
| spacebar | [plasma-mobile/spacebar](https://invent.kde.org/plasma-mobile/spacebar) `master` 71ebfd0ac4 (6.8.80, 20261124) | Debian 1:6.7.4-1 |
| systemsettings | [plasma/systemsettings](https://invent.kde.org/plasma/systemsettings) `master` 155bb144a0 (6.8.80, 20261128) | Debian 4:6.7.4-1 |
| xdg-desktop-portal-kde | [plasma/xdg-desktop-portal-kde](https://invent.kde.org/plasma/xdg-desktop-portal-kde) `master` 7918086670 (6.8.80, 20261129) | Debian 6.7.4-1 |

Versions are `[<epoch>:]<upstream version>.git<commit date>.<commit>-0mxe<n>` with the epoch of the Debian package,
so they sort above the Debian packages of the suite. `plasma-version` is Debian's package under the version
`6.9.0~mxe<n>`: Plasma master (6.8.80) depends on `plasma-version-base-6.9`, which it provides; Debian's Plasma
packages of the suite depend on `plasma-version-base-6.7` and cannot be installed together with these.

Each recipe folder holds `paket.conf` (pin, packaging base, `BAUT_AUF`: the recipes whose packages the build uses,
`FEHLT_ERLAUBT`: what is missing compared with Debian's packages and why) and, where the packaging needs changes for
master, `debian-patches/0001-packaging-for-master.patch` (applied to Debian's `debian/`, its header says what changes
and why). Debian patches that master already contains or that no longer apply are dropped with `DEBIAN_PATCHES_AUS`
and a reason in `paket.conf`. Mobian carries no patches for these source packages. Build order (each stage builds
on the earlier ones):

1. kf6-extra-cmake-modules, libei, plasma-version
2. drkonqi, kactivitymanagerd, kdecoration, kf6-kirigami, kglobalacceld, knighttime, kwallet-pam, layer-shell-qt, plasma-activities, plasma-wayland-protocols, polkit-kde-agent-1
3. breeze, dolphin, kde-cli-tools, kpipewire, kquickimageeditor, kwayland, libkscreen, libksysguard, libplasma, plasma-activities-stats, plasma-dialer, plasma-discover, qqc2-breeze-style, spacebar, systemsettings
4. bluedevil, kclock, kde-spectacle, kscreenlocker, milou, plasma-integration, plasma-keyboard, plasma-nano, plasma-nm, plasma-pa, plasma-union, plasma5support
5. kscreen, kwin
6. plasma-workspace
7. plasma-login-manager, plasma-mobile, powerdevil, xdg-desktop-portal-kde

Besides the Plasma packages the stack builds `kf6-kirigami` and `dolphin` from master and needs:
`kf6-extra-cmake-modules` from master (Kirigami master uses ECM features newer than the suite; every recipe builds
with it, as KDE's CI does), `kquickimageeditor` from master (Spectacle master asks for 0.7, the suite has 0.6.2),
`plasma-wayland-protocols` from master (KWin master uses protocol additions after 1.23.0; every recipe whose build
pulls it in builds with it), `plasma-union` from master (plasma-workspace master links Union; its package keeps the
development files Debian drops), `libei` 1.6.0 (xdg-desktop-portal-kde master asks for it, the suite has 1.5.0; only
that recipe builds with it, the others with Debian's 1.5.0 of the same SONAMEs) and `kclock`, Debian's package rebuilt
unchanged (its plasmoid links libPlasma, whose SONAME master raised from 7 to 8). `BAUT_AUF` of a recipe holds every
recipe of this repository that its build dependencies pull in, also through runtime dependencies (taken from Debian's
dependency graph; `libei` aside, see above), so that a build environment never mixes the stack with Debian's Plasma
packages. Plasma master moved the session file of the Plasma desktop to plasma-desktop, which is not part of the
stack; the stack brings the session of Plasma Mobile (plasma-mobile). The build of `plasma-login-manager` fetches the
Rust crates of its failure handler with cargo (pinned with checksums in upstream's Cargo.lock), so it needs network
access.

Every pin of a KDE repository is the head of `master` at the time it was set, except `plasma-keyboard` (its
`paket.conf` says why).

Translations come with the pinned commit: KDE's translation system commits the translations of these repositories
from its l10n repository into `po/` of the git tree (`poqm/` for Qt translations) regularly, as the release
tarballs carry them. The build compares every translation file with Debian's packages; one missing is an error
unless `FEHLT_ERLAUBT` of the recipe gives the reason.

## License

The recipes and the documentation are under the GNU General Public License, version 3 or (at your option) any later
version. Every patch is under the license of the files it changes (`debian/` of the respective Debian source
package).

This repository was developed with heavy AI assistance; review and release on the device are done by a human.
