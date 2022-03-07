*NOTE: This page is a work in progress.*

The SELinux checkreqprot functionality is being deprecated in the upstream Linux kernel. The checkreqprot feature was originally introduced as a compatibility mechanism for legacy userspace and the [`READ_IMPLIES_EXEC`](https://www.mankier.com/2/personality#Description-READ_IMPLIES_EXEC) personality flag. However, if checkreqprot is enabled it weakens the security of the system by allowing memory mappings to be made executable without authorization by the SELinux policy.

This checkreqprot functionality could be toggled either at runtime by writing a `0` or `1` to "/sys/fs/selinux/checkreqprot", or at kernel build time with the [`CONFIG_SECURITY_SELINUX_CHECKREQPROT_VALUE`](https://cateee.net/lkddb/web-lkddb/SECURITY_SELINUX_CHECKREQPROT_VALUE.html) kernel configuration setting. Additional information can be found in the Linux Kernel's [deprecation notice](https://github.com/SELinuxProject/selinux-kernel/blob/main/Documentation/ABI/obsolete/sysfs-selinux-checkreqprot).

For additional assistance please see the SELinux [mailing list](http://vger.kernel.org/vger-lists.html#selinux) and [public archive](https://lore.kernel.org/selinux).