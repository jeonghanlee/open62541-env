# OPEN62541 Configuration Environment

[![Debian 13](https://github.com/jeonghanlee/open62541-env/actions/workflows/debian13.yml/badge.svg?branch=1.5)](https://github.com/jeonghanlee/open62541-env/actions/workflows/debian13.yml?query=branch%3A1.5)
[![Rocky8](https://github.com/jeonghanlee/open62541-env/actions/workflows/rocky8.yml/badge.svg)](https://github.com/jeonghanlee/open62541-env/actions/workflows/rocky8.yml)

An open source implementation of OPC UA (`open62541`) Configuration Environment and its customized application.

* The source codes are located in <https://github.com/open62541/open62541>

## Required packages

* Debian and its variants

```bash
sudo apt install git build-essential gcc pkg-config cmake python3 libssl3 libssl-dev libxml2-dev

```

* Redhat and its variants

```bash
sudo dnf install git gcc pkg-config cmake python3 patch openssl3 openssl3-devel compat-openssl10 libxml2-devel

```

## About
This repository helps to build the `open62541` package and its customized application consistently on Linux.

## Commands

By default, everything will be within `/usr/local` path. It can be customized via

```bash
echo "INSTALL_LOCATION=where...." > configure/CONFIG_SITE.local
```

Additional cmake options reach every conf target (`conf`, `conf.rocky8`, `conf.rocky10` and `conf.static`) through `CMAKE_EXTRA_OPTIONS`. On this branch its default is `-DUA_ENABLE_NODESETLOADER=ON -DUA_NAMESPACE_ZERO=FULL -DUA_ENABLE_SUBSCRIPTIONS_ALARMS_CONDITIONS=ON`. A value given on the command line replaces the whole default, for example `make conf CMAKE_EXTRA_OPTIONS="-DUA_ENABLE_NODESETLOADER=ON -DUA_NAMESPACE_ZERO=FULL -DUA_ENABLE_SUBSCRIPTIONS_ALARMS_CONDITIONS=ON -DUA_ENABLE_AMALGAMATION=OFF"`, so repeat the options of the default that you keep. cmake keeps the options in `open62541-src/build/CMakeCache.txt`, so a value given once stays in effect for later `make conf` runs; give a new value to change it, or run `make distclean` and `make init` to start without it. cmake does not reject an option name it does not know: it stores the value as given, so check the name in `CMakeCache.txt`.

The branch `1.5` builds open62541 1.5.10 for [`opcua-server-sim`](https://github.com/jeonghanlee/opcua-server-sim), an OPC UA server that imitates a Siemens S7-1500 controller. The name `1.5` belongs to the branch only. No tag with this name exists or is created, because a tag of the same name would make the name ambiguous for git.

`make init` checks out `v1.5.10` and its pinned submodules, including the NodeSet loader. Run `make patch.apply` before configuring the library. The required patch, [1.5.10.p0.patch](patch/1.5.10.p0.patch), resolves one-sided hierarchy references and inherited variable types in the Thin and CPU NodeSet exports. It also loads structure member types before the structures that use them where dependencies allow, and decodes scalar XML String values declared as Boolean or DateTime.

Clients can read a structure's field definitions and fixed array dimensions through the OPC UA `DataTypeDefinition` attribute. The CPU model's `Device` structure has 1,024 Boolean fields, more than the native codec's 255-member limit. Its aggregate Value reads as `Good null`. To read a signal value, use the NodeId of the individual Boolean variable.

The shared build installs a single `libopen62541.so` without a `SONAME`. After installing the library, run the following command in the `opcua-server-sim` checkout. Set `OPEN62541_PATH` to the same absolute prefix used for `INSTALL_LOCATION` (shown here with its default). The forced rebuild also relinks an existing simulator binary.

```bash
make -B OPEN62541_PATH=/usr/local build
```

* Build

```bash
make init
make patch.apply
make conf
make build
make install
```

* Build on Rocky 8 or Red Hat Variant

Even if their compiler and linker is indeed very mordern, Red Hat made a choice to build their binutils packages to default to the order `RPATH` instead of `RUNPATH`. So we have to enable it by using the red hat specific configuration option.


```bash
make init
make patch.apply
make conf.rocky8
make build
make install
```

* Build on Rocky 10

`conf.rocky10` calls the same configuration recipe as `conf.rocky8`. Both
targets retain the Red Hat linker settings and the configured installation
prefix. Existing calls to `conf.rocky8` remain supported.

```bash
make init
make patch.apply
make conf.rocky10
make build
make install
```


* Others

```bash
make uninstall
make clean
make distclean
make exist
make exist LEVEL=3
```

`make uninstall` removes exactly the files listed in `open62541-src/build/install_manifest.txt`, which `make install` writes, and the two files of the vendor record described below. They are removed from the installation prefix that `make conf` stored in `open62541-src/build/CMakeCache.txt`; an `INSTALL_LOCATION` given to `make uninstall` is not used. Directories that become empty are removed; every other file in that prefix is kept. The target does not call `sudo`; run it with the rights that this prefix requires. Run it before `make distclean`, which removes the source directory `open62541-src` together with the manifest; without the manifest `make uninstall` prints a notice and removes nothing.

## Vendor record

On Linux, `make install` writes `<prefix>/cfg/open62541/build-record` and its digest file `<prefix>/cfg/open62541/build-record.sha256` for the shared objects it installed, in the `key=value` form that EPICS-env uses for its modules. `scripts/vendor-record.bash` writes them from the `install_manifest.txt`, so files of other packages in the same prefix are never listed. It needs `readelf` (the binutils package); macOS installations write no record.

* `build-record`: the lines `format=1`, `name=open62541`, `version` (`SRC_VERSION`), `tag` and `source` (the tag and the commit of this repository), `upstream` (`SRC_TAG` without the leading `tags/`), `patch` (one line naming the patch file when the source clone carries it; no line when the patch is not applied or does not exist, and `patch=unknown` when its state cannot be determined), and `arch` (`linux-` and the machine name), in this order. Then, for each installed shared object, `artifact=<path> <sha256>` directly followed by `buildid=<path> <hex>`, sorted by path, with the path relative to the prefix. The build-id is read by `readelf -n` from the installed file, or `none` when the file has none. Symbolic links are not listed.
* `tag` is the highest tag by version order on `HEAD`, `untagged`, or `unknown`; `source` is the full commit hash, followed by `+dirty` when a tracked file differs from `HEAD`, or `unknown` when it cannot be read from the repository root. Untracked and ignored files do not count.
* `build-record.sha256`: one line, the sha256 of `build-record`.

Both files are written through a temporary file in the same directory and renamed, with the mode the umask gives; `cfg` and `cfg/open62541` are created only when absent, the digest file is written after the record, and every install writes the record completely again. A `cfg` directory that is a symbolic link is never written through.

## Redhat variant OS

The default makefile rule installs all library files within `CMAKE_INSTALL_PREFIX/lib64`. This creates a cumbersome situation because we then have to link these libraries within the ALS-U EPICS environment.
Therefore, within this environment, we are forced to use `CMAKE_INSTALL_PREFIX/lib` instead. If you intend to use this environment with a Red Hat variant OS, please ensure that the installation location `lib` is compatible.

## `github.com/opcua` `INSTALL` option workaround

We should remove `SONAME` within `libopen62541.so` in order to use `OPEN62541_DEPLOY_MODE = INSTALL`.
Please check the Issue at https://github.com/epics-modules/opcua/issues/190

```bash
make init
make patch.apply
make conf
make build
make install
```

Run `make patch.apply` after `make init` and before `make conf`. Both `make patch.apply` and `make patch.revert` classify the patch with `patch --dry-run` before they change anything, so either can run again at any time: `make patch.apply` applies an unapplied patch and, for an applied patch, says so and changes nothing; `make patch.revert` reverses an applied patch and skips an unapplied one. A state that is neither, for example a partly applied patch, stops with an error and changes nothing; `make distclean` followed by `make init` starts from a clean source. When no patch file `patch/<SRC_VERSION>.p0.patch` exists for the version, both targets print a notice and change nothing.

`make patch.apply` and `make patch.revert` run `scripts/apply_patch.bash` and `scripts/revert_patch.bash`, copies of the apply and revert tools of the `patch` skill, which the dev-env repository (https://github.com/jeonghanlee/dev-env) holds under `shared/skills/patch`. `scripts/apply_patch.bash.source` and `scripts/revert_patch.bash.source` record the commit and the digest each copy was taken from. Do not edit a copy; a change of a tool is proposed to the owner of the dev-env repository, which holds the originals.

We can check whether we have `SONAME` or not

```
readelf -d open62541-src/build/bin/libopen62541.so
```

## Reference
* https://www.open62541.org/doc/master/building.html#main-build-options
