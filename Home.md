vidma - Virtual Disks Manipulator
=================================

Utility for manipulating virtual disk images.

### Supported operations

* resize

### Supported formats

* fixed-size VDI (Virtual Disk Image), used by VirtualBox

### Requirements

* little-endian machine (e.g. x86, x86-64)
* POSIX OS (e.g. Linux) or Windows

### Links

* [VirtualBox Forum topic](http://forums.virtualbox.org/viewtopic.php?f=7&t=23566) (contains example of usage)
* [Mounting partition from VDI fixed-size image](http://wiki.przemoc.net/tips/linux#mounting_partition_from_vdi_fixed-size_image) - tips:linux [Przemoc's wiki]


CAUTION!
--------

Program is in **ALPHA** stage, therefore it's considered **HARMFUL** and **UNSAFE**!

You have been warned! **USE AT YOUR OWN RISK! NO WARRANTY!**

To reduce possible damages **ALWAYS BACKUP YOUR IMAGE**!


Reporting issues
----------------

If you find any bug in vidma, then please report it [here](http://github.com/przemoc/vidma/issues). Remember to provide following information:

* What system do you have? (`uname -a`, `lsb_release -drc`)
* What gcc version are you using? (`gcc --version`)
* What have you done, i.e. what was the command-line for compiling and running vidma? (look into shell history)
* If a problem regards corrupted image (and obviously, as I advise, you did a copy of your image before using vidma), then paste VDI header parameters of the original image and the one after failed modification. (`vidma original_image`, `vidma modified_image`)