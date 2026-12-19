# Sekat – open-source components

Sekat is a virtual-machine app for Apple-silicon Macs. The app itself is proprietary software. It ships, unmodified,
a number of third-party open-source programs and libraries; this repository offers their **complete corresponding
source code**, as their licences require (for example GPL-2.0 for QEMU, LGPL for several libraries).

## Source code

All archives are the original, unmodified upstream releases, each checked against the SHA-256 published in Homebrew's
formula index. [`sources/SOURCES.txt`](sources/SOURCES.txt) lists every component with its version, licence,
download address and checksum (33 components, including QEMU 11.2.0, swtpm 0.10.2, GLib, GnuTLS, OpenSSL, libslirp,
libusb and the rest of QEMU's dependencies).

The combined archive is stored in [`sources/`](sources), split into 4 parts (GitHub limits single files to 100 MB).
Download all parts and join them:

```sh
cat Sekat-bundled-sources.tar.gz.part* > Sekat-bundled-sources.tar.gz
shasum -a 256 Sekat-bundled-sources.tar.gz
tar xzf Sekat-bundled-sources.tar.gz
```

SHA-256 of the joined file: `d6f96d8f089ddc7d6cff1b7fa8393ee4b5789514436aded0dd45fa9f182fd236`

Sekat runs QEMU as a separate process; it is not linked into the Sekat application. None of the bundled components
were modified. If a later version of Sekat bundles different versions, this repository is updated before that
version is distributed.

## Licence texts

The full licence text of every component is available inside the app: **Sekat → Open Source Licenses**.

## Written offer

If you received Sekat and want the source of a bundled component on another medium, or have questions about
licences, open an issue in this repository.
