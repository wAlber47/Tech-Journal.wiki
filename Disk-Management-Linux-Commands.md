* [lsblk](http://wiki.linuxquestions.org/wiki/Lsblk) - lists devices within the file system
* [fdisk](https://en.wikipedia.org/wiki/Fdisk) - provides disk partitioning functions
    * sudo fdisk /dev/sda - provides options on how to partition that disk
    * sudo fdisk -l - shows in-depth information about disks
* [dd](https://en.wikipedia.org/wiki/Dd_(Unix)) - will convert and copy files from a specific location
    * if= - takes a path to the input location
    * of= - takes a path to the output file
        * If no output file is given, output will be shown on the command line.
    * bs - changes block size, makes the command run quicker, but the accuracy of command also goes down.
        * Recommended not to go above 4Mb.
    * conv=noerror - does not stop the command when an error is thrown.
    * conv=noerror,sync - ignores errors but also makes sure output is synced to the input.
* [mkfs](https://en.wikipedia.org/wiki/Mkfs) - command used to format a drive or partition with a certain file sytem.
    * ext4 is recommended.
* [sha1sum](https://en.wikipedia.org/wiki/Sha1sum) - hashes a directory or drive.
    * sha1 is not the only option that can go here, (sha256sum, sha512sum, md5sum, md4sum).
    * Hashes of a drive and the copy of a drive should be identical.