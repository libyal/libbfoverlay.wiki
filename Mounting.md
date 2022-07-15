# Introduction
To mount basic file overlays you can use bfoverlaymount.

There is support for the following back-ends:

* Dokan library
* fuse
* OSXFuse

To build bfoverlaymount see [Building](https://github.com/libyal/libbfoverlay/wiki/Building).

# Mounting
To mount basic file overlays:
```
bfoverlaymount descriptor_file /mnt/fuse
```

This will expose a device file that provides the data defined by basic file overlays.
```
/mnt/fuse/bfoverlay1
```

If you get the error:
```
No sub system to mount BFOVERLAY.
```

That means fuse was not detected when building the bfoverlaytools, check if you have fuse-dev installed and if ./configure is able to detect it.
The last part of the ./configure output shows you this in an overview.

If your operating system supports loop devices, such as Linux, mount can be used
to mount the device file as a loop device:
```
mount -o loop,ro,offset=${OFFSET} /mnt/fuse/bfoverlay1 /mnt/file_system
```

Make sure to define ${OFFSET} to contan the byte offset, relative to the start
of the device file, of the start of the file system.

On Mac OS hdiutil can be used to mount the device file:
```
hdiutil attach -imagekey diskimage-class=CRawDiskImage -nomount /mnt/fuse/bfoverlay1
```

## Why is /mnt/fuse not accessible as root
By default fuse prevents root access to the mount point when basic file overlays is mounted.
To enable this functionality first check the fuse documentation.

Make sure the fuse configuration file:
```
/etc/fuse.conf
```

Contains:
```
user_allow_other
```

Pass "allow_root" to the fuse sub system using the bfoverlaymount -X option:
```
bfoverlaymount -X allow_root descriptor_file /mnt/fuse
```

## Windows
To mount basic file overlays on Windows:
```
bfoverlaymount descriptor_file x:
```

At the moment the bfoverlaymount keeps a hold on the console.

This will expose a device file that provides the data defined by basic file overlays.
```
X:\BFOVERLAY1
```

# Unmounting
You can unmount /mnt/fuse using umount:
```
umount /mnt/fuse
```

Or fusermount:
```
fusermount -u /mnt/fuse
```

## Windows
At the moment terminate the process running in the console.

# Troubleshooting
First of all make sure to check the output of configure.
If you're seeing something like the following output configure was unable to detect an usable fuse.
```
Building:
   ...
   FUSE support:                                    no
```

On Mac OS X:

* make sure that you only have OSXFuse installed and not another variant, like MacFuse, besides it.
* try adding the C pre processor flags that set the fuse API version, e.g.

```
CPPFLAGS=-DFUSE_USE_VERSION=26 ./configure
```

* if all else fails; file a support issue and attach config.log

On Ubuntu:
```
fusermount – failed to open /etc/fuse.conf – Permission denied
```

Make sure you're part of the group fuse:
```
sudo addgroup <username> fuse
```

If fusermount keeps complaining it cannot open fuse.conf:
```
sudo chmod o+r /etc/fuse.conf
```

