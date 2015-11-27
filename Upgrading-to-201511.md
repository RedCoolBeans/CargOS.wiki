There is no upgrade possible from CargOS 2015.10 to 2015.11 due to the switch to LVM, and moving from btrfs to xfs/ext4. Therefore a new installation is required.

To migrate images and containers use `save/load` and `export/import` respectively:
- images
  - [save](https://docs.docker.com/engine/reference/commandline/save/)
  - [load](https://docs.docker.com/engine/reference/commandline/load/)
- containers
  - [export](https://docs.docker.com/engine/reference/commandline/export/)
  - [import](https://docs.docker.com/engine/reference/commandline/import/)
