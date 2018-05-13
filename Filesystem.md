ext2
is suitable for small partitions that are updated infrequently such as /boot.

ext3
is an upgrade to ext2 that includes a journal to help recover the partition's status in the case of an unclean shutdown. It is commonly used as a general purpose file system.

ext4
is the latest version of the ext file system family of partition types. It provides several new capabilities including nano-second timestamps, creation and use of very large files (16 TB), and speed improvements.

http://www.linuxfromscratch.org/lfs/view/stable/chapter02/creatingfilesystem.html

If we want create a new filesystem:

create an ext4 file system on LFS partition:

mkfs -v -t ext4 /dev/<xxx>


