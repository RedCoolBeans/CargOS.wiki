### _How do I change my keyboard layout?_
You can simply edit `/etc/rc.conf` and add the `kbdmap` variable. For example: `kbdmap="qwerty/hu101"`
After that, you can apply the change by simply running `/etc/rc.d/kbdmap restart`.

To find the list of available keyboard maps please browse the `/usr/share/kmap` directory.

### _Which packages are currently available?_

The primary add-on packages we offer are:

- [docker-compose](https://docs.docker.com/compose/)
- [docker-machine](https://docs.docker.com/machine/)

You can browse the full list of currently available packages here: [Packages for the 2015.7 release.](http://download.cargos.io/2015.7/x86_64/packages/All/)

### _Why is my question not listed here?_

Good question! Please let us know via [Twitter](https://twitter.com/cargosio) or our [Google cargos-users group](https://groups.google.com/forum/#!forum/cargos-users) and we may just include it.