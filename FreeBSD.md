Qore is also available as a port on FreeBSD.  You can find the [FreeBSD port here](http://www.freshports.org/lang/qore/); the source project for the FreeBSD port is [here](https://github.com/qorelanguage/qore-freebsd-ports).

At the moment only the Qore language is available; there aren't any
ports for qore modules yet (as far as I know), but everything builds
correctly on FreeBSD.  The FreeBSD `qore`
port may be out of date, in which case it's better to compile from source.

To install `qore` with `pkg`:
```
sudo pkg update
sudo pkg install qore
```
