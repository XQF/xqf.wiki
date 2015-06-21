Get the source code (see [[Downloads]]), for example using ``git``:

```sh
git clone https://github.com/XQF/xqf.git
cd xqf
```

Create a `build` directory and go inside:

```sh
mkdir build
cd build
```

Prepare the build (if you are running Debian or Ubuntu, use `cmake -DWITH_QSTAT=/usr/bin/quakestat -DCMAKE_INSTALL_PREFIX=/usr ..`):

```sh
cmake ..
```

Build:

```sh
make
```

Install:

```sh
make install
```

Run XQF:

```sh
xqf
```

---

_Notes:_

* _If you want to cross compile XQF (for example compile XQF for arm from an x86 box), you must compile `gamesxml2xc` for your x86 box first to be able to generate the `games.c` file first. When your `build/games.c` file is generated from `src/games.xml`, just use `make` `to compile xqf`._
* _If you are using `checkinstall`, it was noticed that the `--fstrans` option does not work, so you can't use `fakeroot` and you must just do something like that: `sudo checkinstall`._