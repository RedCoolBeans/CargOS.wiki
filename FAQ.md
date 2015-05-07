### _How do I change my keyboard layout?_
You can simply edit `/etc/rc.conf` and add the `kbdmap` variable. For example: `kbdmap="qwerty/hu101"`
After that, you can apply the change by simply running `/etc/rc.d/kbdmap restart`.

To find the list of available keyboard maps please browse the `/usr/share/kmap` directory.

### _Why is my question not listed here?_

Good question! Please let us know via [Twitter](https://twitter.com/cargosio) or our [Google cargos-users group](https://groups.google.com/forum/#!forum/cargos-users) and we may just include it.