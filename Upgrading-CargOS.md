# Upgrading CargOS

Since CargOS is mainly intended as an in-memory operating system, upgrading to a new version of CargOS is just
as easy as downloading the desired version and rebooting with it, however for some reason, someone might choose to install CargOS to the local disk, in which case the cargos-upgrade(1) utility can be used on the running system to automatically download the latest version of CargOS and to install it to the disk(s). The cargos-upgrade(1) utility will fail to run if CargOS was installed without support of booting from the disk.

Due to the fact that CargOS heavily relies on pkgsrc, to install 3rd party tools on the persistent storage, one also has to upgrade these packages. Upgrading these packages are just as easy as running the following commands:

> pkgin up

> pkgin fug

The two commands above will ensure that all installed packages besides the base operating system will be upgraded on the persistent storage.

XXXROBERT: Make the cargos-upgrade usage clear (perhaps typescript-like transcript)