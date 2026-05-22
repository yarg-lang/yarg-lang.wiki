# `yarg` - Host based tooling

`yarg`, sometimes known as hostyarg, is a command line tool that runs on your PC (Mac, Linux, Windows) and is used to build and interact with Yarg images.

It will aim to default to a connected microcontroller running Yarg, but can be used to run a host implementation of Yarg.

## REPL

```
yarg repl
```

Will connect to the first available microcontroller (currently a USB connected Raspberry Pi Pico), and provide the serial based repl for the device. If you wish to run Yarg on your PC, this must be explicitly requested:

```
yarg repl --interpreter cyarg --lib yarg/specimen
```

`cyarg` is the current implementation of the Yarg VM that runs on host, and `yarg/specimen` is a directory where the yarg library can be found.

## Image Creation

Yarg images contain a Yarg VM (currently a build of `cyarg`) and the Yarg language and library as Yarg source files. Development images will also include a writeable filesystem if there is peripheral support for that.

```
yarg format
```

Formats a read/write filesystem in the image supplied

```
yarg cp
yarg mkdir
yarg ls
```

Copy a file into the image, create a directory and list the currently included files.

```
yarg fsinfo
```

Displays information about the filesystems in the image.

### Device Management

```
yarg run
```

Runs a supplied Yarg file on the attached microcontroller.

```
yarg devices
```

Lists the available Yarg devices.


### Testing

```
yarg runtests
```

Runs a suite of language tests (`test/yarg-expect`), reporting on the results.

