libqcow is a library to access the QEMU Copy-On-Write (QCOW) image format.

Project information:

* Status: alpha
* Licence: LGPLv3+

Read-only supported QCOW formats:

* version 1
* version 2
* version 3

Supported QCOW format features:

* zlib (DEFLATE) compression
* AES-CBC 128-bit encryption
* backing file (differential image)

Unsupported QCOW format features:

* LUKS encryption
* data file
* in-image snapshots

Work in progress:

* Thread-safety in file API functions

For more information see:

* [How to build from source](https://github.com/libyal/libqcow/wiki/Building)
* [Downloads](https://github.com/libyal/libqcow/releases)
* [Documentation](https://github.com/libyal/libqcow/tree/main/documentation)

