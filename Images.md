# Yarg Images

Yarg images are created to load onto storage attached to a microcontroller. I am starting with UF2 files that are loaded onto the flash on a Raspberry Pi Pico.

These are standard UF2 images that can be loaded by the standard boot loader.

Today, a Yarg UF2 image will contain an executable form of cyarg and a littlefs image containing yarg libraries and space for additional files to be created. In future, a similar pattern of usage to MicroPython, where files can be added to a running image, will be supported.

## Yarg Library Files

A Yarg Library file is a set of named yarg sources, stored together. This is intended initially to be stored on the XIP flash of a Pico, outside the littlefs image, so that read-only yarg files are stored as part of the image.

A yarg library file is a concatenation of Yarg sources, and a directory of their names.