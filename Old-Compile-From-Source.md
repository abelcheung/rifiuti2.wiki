# For the impatient

```sh
$ autoreconf -f -i -v  #(only for building from git source)
$ ./configure
$ make check
$ make install  #(optional)
```

# Compile Requirements

* `glib` ≥ 2.28 (deveopment headers and libraries)
    * The requirement on MinGW is higher, needing `glib` ≥ 2.40
* `pkg-config` or `pkgconf` (on BSD)
* basic development toolchain
    * C compiler &mdash; both `gcc` and `clang` are tested
    * `make` (non-GNU make also works)
* (Solaris only) `iconv/extra` package

Building from fresh git source needs some extra packages:
* `automake` ≥ 1.11
* GNU `gettext` 0.19.x
  * plus `autopoint` subpackage on Debian / Ubuntu family
  * 0.18.x should also work; one must manually edit `configure.ac` and
    modify line with `AM_GNU_GETTEXT_VERSION([0.19])` (use 0.18 instead),
    then re-run `autoreconf` as documented below

A few extra programs are also checked (`iconv`, `xmllint`), but they are
for testsuite only and not necessary for building software.

# Procedure on non-Windows platform &amp; Cygwin

1. (*git source only*) Autotools files need to be generated if compiling
from fresh git source. This step isn't necessary for tarball.
    ```
    $ autoreconf -f -i -v
    ```

2. Everything follows the usual autotools procedure. `CC` variable should be specified for clang users:

    | Compiler | Invoke as |
    | -------- | --------- |
    | `gcc`    | `$ ./configure && make check` |
    | `clang`  | `$ ./configure CC=clang && make check` |

3. (*Optional*) install software with admin privilege. By default
   it would be installed under `/usr/local`. Use
   `configure --prefix=<PREFIX>` to override it.
    ```
    # make install
    ```

`rifiuti2` can be used even without installing, only that output messages
would not be translated; functionality would not change at all.

If compile or `make check` fails, please [report problem on Github page][3],
describing your OS and compile environment, and attach relevant testsuite
log file(s).

# Procedure on MSYS2 / MinGW-w64

This section solely covers building for 32bit and 64bit target under
[MSYS2][1], where `rifiuti2` has only been thoroughly tested on.
There are other similar distributions like [win-build][4]
(also based on mingw-w64) or [old MSYS][5] (used to be 32-bit only
but seems to support 64-bit now); your mileage may vary.

1. **MSYS2 users must build from git source instead of distributed tarball.**
MSYS2 `autoconf` has custom modification on handling newline issues between
different platforms, which is not avaialble on tarball. Test suites are
guaranteed to fail otherwise. Generate autotools files first:
    ```
    $ autoreconf -f -i -v
    ```

2. For 64-bit build target, follow devel packages below are needed,
which can be installed via `pacman`, its package manager.
For 32-bit builds, replace all instances of `x86_64` with `i686`.
    * `automake-wrapper`
    * `autoconf`
    * `mingw-w64-x86_64-gcc` and/or `mingw-w64-x86_64-clang`
    * `mingw-w64-x86_64-pkg-config`
    * `mingw-w64-x86_64-glib2`

3. (*static build only*) glib 2.60 package has bug in pkgconfig file,
   which needs to be edited manually **before** running `configure`. Search
   for this line in `/mingw64/lib/glib-2.0.pc` (or under `/mingw32` for 32-bit build):
    ```
    Libs: -lintl -L${libdir} -lglib-2.0
    ```
   Move `-lintl` to end of line, so it would be:
    ```
    Libs: -L${libdir} -lglib-2.0 -lintl
    ```
4. Follow usual autotools procedure to run `configure` script and make.
   However, `make` is available in MinGW as `mingw32-make`, so
   invocation of `configure` is a bit different:
   ```sh
   $ ./configure MAKE=mingw32-make
   #(or ./configure MAKE=mingw32-make --enable-static)
   $ mingw32-make check
   ```

# Running as standalone Windows executable

There are 2 choices allowing `rifiuti2` to run outside MSYS2 / MinGW
bash:
1. Compile program statically with `./configure --enable-static`. This
   is the chosen route for Windows binary distributed since 0.6.1.
2. Compile program dynamically (without options), and then copy all
    necessary libraries under either `/mingw64/bin` or `/mingw32/bin` to
    the same folder `rifiuti` binaries reside in. This was how it's
    done for distribution of older versions.

*Hint*: For 2<sup>nd</sup> case, use `ldd rifiuti.exe` to discover
external libraries `rifiuti2` is linked against.

**For the record**: here are versions of distributed Windows binaries
and their corresponding glib version:

| rifiuti2 version | glib version | date |
| ----- | ---- | --- |
| 0.6.1 | 2.44 | circa May 2015 |
| 0.7.0 | 2.60 | 2<sup>nd</sup> quarter 2019 |

# Compile on macOS
(*To be filled*)

[1]: https://msys2.github.io/
[2]: http://mingw-w64.yaxm.org/doku.php
[3]: https://github.com/abelcheung/rifiuti2/issues
[4]: https://mingw-w64.org/doku.php/download/win-builds
[5]: http://www.mingw.org/wiki/msys
