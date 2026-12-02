# HMI Build Suite: releases

Portable packages of the HMI Build Suite. This repository holds releases only: there is no source here.

Each release has three files:

- the package, a zip. Unzip it to a folder and run `hmibuild-gui.exe`. There is no installer, and removing it is deleting the folder.
- the bill of materials: every part in the package, with its version, license, and hash.
- the SHA-256 of the zip and of every file in it. The programs are not signed, so check the zip against its hash before running it.

Releases are on the [Releases page](../../releases).
