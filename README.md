# Sekat – open-source components

Sekat is a virtual-machine app for Apple-silicon Macs. The app itself is
proprietary software. It ships, unmodified, a number of third-party
open-source programs and libraries; this repository is the place where their
**complete corresponding source code** is offered, as required by their licences
(for example GPL-2.0 for QEMU, LGPL for several libraries).

## Source code

The archive is stored in the [`sources/`](sources) folder, split into 4 parts
(GitHub limits single files to 100 MB). Download all parts and join them:

```sh
cat Sekat-open-source-sources.tar.gz.part* > Sekat-open-source-sources.tar.gz
shasum -a 256 Sekat-open-source-sources.tar.gz
tar xzf Sekat-open-source-sources.tar.gz
```

It contains the original, unmodified upstream source archives of every bundled
component.

SHA-256 of the joined file: `0c07cdd666888b1a8e96e96021e32b9713647f313a894600986c98972ce13f41`

Main components inside (see the archive for the full list):

| Component | Licence |
|---|---|
| QEMU 11.1.4 | GPL-2.0-only |
| swtpm / libtpms | BSD-3-Clause |
| GLib, GnuTLS, nettle, gmp, libslirp, libusb, ... | LGPL-2.1+ / LGPL-3.0+ / MIT / BSD |

Sekat runs QEMU as a separate process; it is not linked into the Sekat
application. None of the bundled components were modified.

## Licence texts

The full licence text of every component is available inside the app:
**Sekat → Open Source Licenses**.

## Written offer

If you received Sekat and want the source of a bundled component on another
medium, or have questions about licences, open an issue in this repository.
