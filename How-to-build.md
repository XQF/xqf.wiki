Get the source code (see [[Downloads]]), for example using ``git``:

```sh
git clone https://github.com/XQF/xqf.git
cd xqf
```

Configure (if you are running Debian or Ubuntu, add ``--with-qstat=quakestat --prefix=/usr``):

```sh
./autogen.sh
./configure
```

Build:

```sh
make
```

Install:

```sh
make install
```

If you have ``fakeroot``and ``checkinstall`` you can also install this way:

```sh
fakeroot checkinstall --fstrans=yes
```

Run XQF:

```sh
xqf
```