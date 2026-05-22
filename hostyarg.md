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

`cyarg` is the current implementation of the Yarg VM that runs on host, and yarg/specimen is a directory where the yarg library can be found.
