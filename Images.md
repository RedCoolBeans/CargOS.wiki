XXXROBERT: Describe when someone should use the noinst and when someone should use the regular image. The differences are confusing and it's not clear which image one must download in order to use CargOS.

CargOS offers three images, two of which are used to install:

- regular
- cloud

To install CargOS on a regular system (physical or virtual), use the `regular` image, unless you need `cloud-init` support in which case you download the `cloud` image.
When the system is booted and it cannot find any pre-configured storage the installer will run. Otherwise the `regular` and `cloud` images will boot into CargOS as usual.

The third image (`noinst`) is identical to the `regular` image, except that it does not include the installer and bootstrap files. This makes it a very small image that is ideal to load via PXE or a USB key. It will boot straight into CargOS and use the storage that was setup earlier.