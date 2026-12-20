# FlintOS Dump Bridge (`flint-edb`) for Linux/macOS

_Forked from [ExistOS-Team/edb-unix](https://github.com/ExistOS-Team/edb-unix) (originally forked from [yuuki410/ExistOS-Dump-Brige](https://github.com/yuuki410/ExistOS-Dump-Brige))._

A Linux/macOS port of [edb](https://github.com/ExistOS-Team/edb) for flashing **FlintOS** (and legacy ExistOS) firmware to the HP 39GII.

## TODO

- [x] flash via USB MSC
- ~~flash via COM serial port~~ no serial for you :D

## Compiling

```bash
scons
```

The built binary is output to `build/edb`.

## Flashing Firmware

```
edb -r -s -f OSLoader.sb 1408 b -f FlintOS.sys 1984
```

## Known issues

If you use `sbtool` in conjunction with `edb`, for example loading OSLoader into calculator's RAM, there's a chance that the FlintOS/ExistOS disk cannot be mounted properly.

To circumvent this, put a battery into the compartment (if there isn't any), unplug & replug the USB cable, then try again. That should be it.
