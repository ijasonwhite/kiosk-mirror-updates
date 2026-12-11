# Kiosk Mirror updates

Public update feed for the Kiosk Mirror Android app, which makes a kiosk or TV an AirPlay screen-mirroring target.

`appcast.xml` is a Sparkle-format feed. Each item points at the APK attached to the matching GitHub release and
carries its SHA-256. Installed kiosks poll this file and update themselves.

## Installing

Download the newest `KioskMirror-x.y.z.apk` from [Releases](https://github.com/ijasonwhite/kiosk-mirror-updates/releases),
install it on the device and open it once. After that it runs in the background, starts at boot and keeps itself up to date.

## Source

Kiosk Mirror is free software under the GNU General Public License, version 3, because it is built on
[UxPlay](https://github.com/FDH2/UxPlay). The complete source for each build is attached to its release as
`KioskMirror-x.y.z-source.zip`, and includes the licence texts for every bundled component.

AirPlay is a trademark of Apple Inc. This project is not made, endorsed or licensed by Apple.
