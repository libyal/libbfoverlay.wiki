* Correcting truncated Windows live images
* [Recovering deleted VSS snapshots](https://github.com/libyal/libbfoverlay/wiki/Examples#recovering-deleted-vss-snapshots)

# Correcting truncated Windows live images

# Recovering deleted VSS snapshots

[vss_carver](https://github.com/mnrkbys/vss_carver) can recreate VSS catalog and stores of deleted VSS snapshots. However [libvshadow](https://github.com/libyal/libvshadow) has no built-in functionality to overlay the recreated VSS catalog and stores on the original image.

Making a "patched" version of the image can be space and time consuming. However bfoverlaymount (with the help of libbfoverlay) allows to create a virtual "patched" version of the image.

## Test data

Test file: ntfs_4096_with_2_vss.vhd was created with the scripts of the [vss-specimens](https://github.com/dfirlabs/vss-specimens) project.

```
# The volume offset is sector 128 x 512 bytes per sector = 65536 bytes
# The VSS catalog offset is 8208384 (0x007d4000)

# Make a copy of the VSS catalog
dd if=ntfs_4096_with_2_vss.vhd of=vss_catalog.bin skip=$(( ( ( 128 * 512 ) + 0x007d4000 ) / 512 )) bs=512 count=2

# 
dd if=/dev/zero of=ntfs_4096_with_2_vss.vhd seek=$(( ( ( 128 * 512 ) + 0x007d4000 ) / 512 )) bs=512 count=2 conv=notrunc
```

vshadowinfo will indicate it cannot find the catalog header identifier.

```
vshadowinfo -o $(( 128 * 512 )) ntfs_4096_with_2_vss.vhd

Unable to open: ntfs_4096_with_2_vss.vhd.
libvshadow_io_handle_read_catalog_header_data: invalid catalog header identifier.
libvshadow_io_handle_read_catalog: unable to read catalog block header.
libvshadow_volume_open_read: unable to read catalog.
libvshadow_volume_open_file_io_handle: unable to read from file IO handle.
info_handle_open_input: unable to open input volume.
```

## Creating a "patched" image

### Overlay descriptor file

```
# basic file overlay descriptor file
layer: offset=0 size=133103616 file="ntfs_4096_with_2_vss.vhd" file_offset=65536
layer: offset=8208384 size=1024 file="vss_catalog.bin" file_offset=0
```

* The first layer describes the partition that contains the VSS, which is 133103616 bytes in size and starts at file offset: 65536.
* The second layer describes the overlay of the VSS catalog

### Expose a virtual "patched" image

To expose a virtual "patched" image run bfoverlaymount with the overlay descriptor file

```
mkdir -p fuse && bfoverlaymount vss.overlaydescriptor fuse
bfoverlaymount 20201201

```

The virtual "patched" image is now available as `fuse/bfoverlay1`

When vshadowinfo is run on the "patched" image it now shows the information about the stores

```
vshadowinfo fuse/bfoverlay1 
vshadowinfo 20201119

Volume Shadow Snapshot information:
	Number of stores:	2

Store: 1
   ...
```

