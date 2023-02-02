Some notes about UML

* UML does not seem to pass setxattr syscall through to the underlying host filesystem:
```
sudo /usr/local/bin/linux rootfstype=hostfs rw init=/bin/bash mem=256M
[...]
# touch test
# setfattr -n security.foo -v test test
setfattr: test: Operation not supported
```
* UML does seem to be able to set extended attributes when creating a loopback-mounted chroot filesystem; this is what the appraisal tests running under UML use
* `chroot` followed by `unshare -r` (with a user namespace) does not work; also see [here](https://serverfault.com/questions/135599/ubuntu-can-non-root-user-run-process-in-chroot-jail/648637#648637); test cases that set extended attributes on the host and spawn an IMA namespace to test sharing of files between host and namespace do not work in the UML environment because of this (e.g., appraise-2)

* TPM drivers don't work under UML since buses/MMIO is not available: the vTPM related test cases will not work

Things I haven't tried yet:
* Can user accounts like 'nobody' work under UML? (e.g., appraise-7)

Other concerns:
* When renaming a file:  The file pointer in Linux changes and with that the inode as well and also the iint (and if namespace support is compiled in also the ns_status). Therefore, flags **seem** to be reset (they are just all 0) and IMA under UML may therefore behave differently when files are renamed (e.g., host-audit+measure-1).